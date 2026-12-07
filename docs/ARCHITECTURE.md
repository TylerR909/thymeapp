# Architecture

ThymeApp is a **standalone-first, self-hostable** location journal that combines [Foursquare Swarm](./references/swarm.md) check-ins with [Life Cycle](./references/lifecycle.md) passive tracking and recaps.

The **mobile device is the primary source of truth**—the app must work completely offline and without ever connecting to a server (relying on OS backups if standalone). Connecting to a self-hosted server adds encrypted cloud backup, multi-device sync, a unified Place lookup proxy/cache, async Import/Export, social/federated sharing, and an optional Web companion.

For security, roles, managed accounts, and federation, see [`PRIVACY_AND_FEDERATION.md`](./PRIVACY_AND_FEDERATION.md). For importers, exports, and insights, see [`IMPORTS_AND_INSIGHTS.md`](./IMPORTS_AND_INSIGHTS.md). For product scope and milestones, see [`PRODUCT.md`](./PRODUCT.md).

---

## Core Stack & Type-Safety Pipeline

- **Full-stack Drizzle:** Expo SQLite + Drizzle on mobile; **Postgres 18** + Drizzle on the server. One ORM mental model across client and server; no separate server-heavy domain ORM (e.g., Joist) because the phone is the primary author rather than a server-validated write workflow.
- **Typed API transport:** Elysia + **Eden Treaty** (`export type App = typeof app`) with shared Zod schemas/DTOs in `packages/types`. Schema or DTO changes should surface as immediate TypeScript errors across server, mobile, and web.
- **Identifiers & Time:** Client-generated **UUIDv7** primary keys on all synced entities (offline-safe and time-ordered). All timestamps use **`Temporal`** (ISO-8601 UTC strings in SQLite, `timestamptz` in Postgres; never `Date`). Calendar-facing events (`Stay`, `Movement`, `ActivityOverlay`, `CheckIn`) also store the event’s **IANA `time_zone`** (e.g., `America/Denver`, matching `Temporal.ZonedDateTime`) so daily donuts, Sun/Mon weeks, streaks, and *"Summer 2015"* searches stay anchored to the local day where the event happened even across trips or timezone changes.
- **Starter scaffold note:** The existing mobile `ping.ts`, `common.ts`, and `GeoProvider.tsx` are disposable boilerplate sandboxes—replace them cleanly in Phase 1 rather than extending integer PKs, SQLite `CURRENT_TIMESTAMP`, or foreground high-accuracy GPS polling.
- **Two-container self-host shape:** Release self-hosting remains **`postgres:18` + one `thymeapp` container** (API + built web UI). Do not introduce extra infrastructure containers (e.g., PowerSync Service) or Postgres logical-replication requirements.

---

## Pillar 1: Sync Engine (`SyncService`)

Mobile UI components and background location tasks must have **zero awareness of networking, auth, or sync**. Calling `db.insert(ping).values(...)` or `db.update(checkIn)...` writes directly to local SQLite; `SyncService` handles synchronization asynchronously in the background.

### Design Principles
- **Slim, generic, and O(1):** Sync logic is table-driven (~300–400 lines total) and must not grow linearly with each new feature or model.
- **Trigger-Outbox + Cursor-Pull:**
  - Synced mutable tables (`categories`, `places`, `contacts`, `stays`, `movements`, `activity_overlays`, `check_ins`) share standard sync columns: `id` (UUIDv7), `updated_at` (ISO-8601 UTC), and `deleted_at` (nullable soft-delete tombstone). **`pings` is strictly append-only** (no edits or soft-deletes on the server; `ON CONFLICT DO NOTHING`).
  - A single declarative `SYNC_TABLES` registry in topological FK order (`categories`, `places`, `contacts`, `stays`, `movements`, `activity_overlays`, `check_ins`, `pings`) defines what syncs.
  - On DB open (once connected to a server), `SyncService` installs SQLite `AFTER INSERT` / `AFTER UPDATE` triggers for each registered table that record `(table_name, row_id)` into `_sync_outbox`—guarded by a `_sync_meta.applying_remote` flag so pulled server rows never re-trigger uploads, and skipping rows marked `sync_excluded` (see below).
  - **Push (`POST /sync/push`):** Drains distinct `(table_name, row_id)` entries in `SYNC_TABLES` order (automatically coalescing rapid edits), projects rows through shared sync DTOs, and sends batches to Elysia/Drizzle. Raw `pings` use fast idempotent bulk insert (`ON CONFLICT DO NOTHING`).
  - **Pull (`GET /sync/pull?cursor=...`):** Uses a **per-user monotonic `sync_seq`** as the pull cursor (advancing on pushes and server-side imports alike), sets `applying_remote = 1`, upserts into SQLite in one transaction, and advances the cursor. Drizzle `useLiveQuery` automatically refreshes open UI.
  - **Conflict policy:** Data is overwhelmingly single-author and write-once; rare cross-device edits (e.g., fixing a place name on Web while offline on Mobile) use deterministic Last-Write-Wins on `updated_at` (equal timestamps keep the server row).
- **Solving the "Subset + Superset" Schema Problem:**
  - **Subset (server-only columns):** Sync DTOs in `packages/types` expose only client-safe columns; server-only metadata, auth hashes, and RLS/encryption envelopes never enter client tables.
  - **Superset (client-only concerns):** Device-only tables (`_sync_outbox`, `_sync_meta`, `local_photo_links`, drafts, local UI preferences) live outside `SYNC_TABLES` and join against synced mirror tables by UUIDv7 `id`.
- **Standalone, Eventual-Login & Logout:**
  - While logged out (standalone mode), **no outbox is maintained**—local SQLite just works normally.
  - On first-time server login / device registration, the user chooses a simple sync scope: **Sync all existing local history**, **Sync from a chosen date forward**, or **Start syncing from today**. Included rows are enqueued into `_sync_outbox`; excluded pre-login rows receive a local `sync_excluded` flag so triggers ignore them even if edited later.
  - On logout, server tokens and sync metadata are cleared, and the user chooses whether to keep local data in standalone mode or wipe the device database (preventing cross-account mixing on a shared device).
- **Multi-Device & Location Authority:**
  - An account designates **one primary tracking device** (`primary_device_id`, similar to Google Location Sharing).
  - **Non-primary devices** (e.g., an iPad) **disable passive location capture and stay/movement clustering completely**, preventing conflicting GPS trails and duplicate `Stay` UUIDs; they still sync full history and can create manual check-ins or edits.
  - Wearables (e.g., Apple Watch) act as accessories synced through the primary phone. Every `ping` still tags `device_id` so brief offline handoff overlaps remain unambiguous.
- **New-Device Restore:**
  - Logging in on a fresh device pulls **full history by default** (location/check-in history is compact enough that keeping years locally is high-value). Keep the pull cursor/window interface clean so an optional retention window (e.g., *"keep last 1 year locally"*) can be added later without architectural changes.
- **Optional UI Status:** Expose a single `useSyncStatus()` hook (`pendingCount`, `lastSyncedAt`, `isSyncing`, `isOnline`, `syncNow`) only for screens that need a sync badge or offline banner.

---

## Pillar 2: Passive Location, Stays, Movements & Activity Overlays

Reliable, **ultra-low-battery** (<1%/day) location tracking is the heart of the app. **Never** rely on continuous high-accuracy GPS polling for passive tracking.

### OS-Native Passive Capture
- **iOS:** Use Core Location’s `startMonitoringVisits()` (`CLVisit`) and `startMonitoringSignificantLocationChanges()` combined with **`CoreMotion`** (`CMMotionActivityManager`, which buffers ~7 days of walking/running/cycling/driving classifications in the motion coprocessor at near-zero power).
  - With `Always` location authorization and the `location` background mode, iOS relaunches even a terminated app into the background for a few seconds on visits and ~500m moves—surviving months of dormancy and device reboots (unless explicitly force-quit by the user).
  - On each background wakeup (including terminated-app relaunches), the **native module appends the raw OS observation (`location`, `visit` interval, or `motion` sample) directly into a lightweight raw table/buffer and exits immediately** without spinning up heavy JS processing; JS clustering processes raw events into `Stay` and `Movement` lazily on app open or a scheduled pass.
  - Because `expo-location` does not wrap `CLVisit` or `CoreMotion` out of the box—and because reliable, ultra-low-power background capture is the most critical piece of the app—implement this via a dedicated **Expo local native module** (Swift/Kotlin, CNG-compatible) and plan for a focused real-device hardware verification pass (covering reboot recovery, force-quit behavior, and battery impact) during implementation.
- **Android:** Use `FusedLocationProviderClient` (balanced/passive power) + `ActivityRecognition` transitions (`STILL`, `WALKING`, `RUNNING`, `IN_VEHICLE`, `ON_BICYCLE`) + Geofencing / WorkManager.

### Stays, Movements & Check-Ins
- **`Stay`:** Purely **factual dwell data** (`start_at`, `end_at`, `time_zone`, coordinates, resolved `place_id?`, confidence, optional `activity_tag_ids`, optional companion `contact_ids`).
  - Known **Personal Places** (*Home*, *Work*, *Friend’s House*) auto-label silently for Life Cycle recaps.
  - Users can manually edit, split, or merge stays to fix GPS drift.
- **`Movement`:** First-class travel blocks between stays (`start_at`, `end_at`, `time_zone`, `transport_mode` such as car, walking, transit/rail, rideshare/taxi, airplane, biking, running, hiking, skiing, aviation).
  - Optionally stores a high-resolution GPS route polyline (e.g., imported from Strava, Apple Health workout routes, or GPX) so users can view exact routes on the map.
- **`CheckIn`:** An explicit, intentional Swarm-style visit—or a **proposed missed visit** derived from a stay at a public/unrecognized location.
  - `CheckIn.status`: `'suggested' | 'confirmed' | 'dismissed' | 'offline_snapshot'`.
  - A single factual `Stay` (for example, an hour at a strip mall or downtown block where Significant Location Changes cannot separate adjacent shops) can link to **multiple `CheckIn` rows** via nullable `stay_id` (e.g., checking into Business A, then Business B next door).
  - `place_id` is nullable for unresolved `'offline_snapshot'` check-ins (coordinates captured off-grid, venue selected later). Backdated check-ins are standard `'confirmed'` rows whose event timestamp predates `created_at`.
  - Carries optional shout/notes, companions (`contact_ids`), custom stickers/emojis, `activity_tag_ids`, `time_zone`, and photo attachments.

### Unified `ActivityOverlay` Model (Health Now, Gaming Post-v1)
Keep **where you were** (`Stay` or `Movement`) cleanly separated from **what you were doing** (`ActivityOverlay`), represented as time intervals (`source`, `start_at`, `end_at`, `time_zone`, `activity_tag_id`, `metadata`) that carve sub-slices out of **either a `Stay` or a `Movement`** without mutating the underlying record—so Life Cycle donuts never double-count overlapping time (e.g., *Sleep* carved out of *Home*, or an Apple Health *Run* carving out / replacing generic *Travel*).

- Most non-home venues map 1-to-1 (e.g., Gym → Exercise). At **Home** (or a temporary vacation Home like a hotel), overlays subdivide the stay cleanly.
- **v1 scope (Health):** Integrate **Apple Health (HealthKit)** and **Android Health Connect** strictly for **time blocks**—primarily **Sleep** (splitting *"Sleeping"* out of *"Home"*) and **Workouts** (tagging runs/gym/cycling). ThymeApp is not a vitals/fitness dashboard.
- **Post-v1 hook (External Activity Slicers):** Because `ActivityOverlay` is a generic synced entity with a `source` field (`healthkit`, `health_connect`, `strava`, `discord`, `steam`, `battlenet`, `manual`), future integrations—such as server-side or client plugins slicing *"At Home 16h → 7h Sleep, 3h Warcraft, 2h Minecraft"*—plug in without schema changes.

---

## Pillar 3: Places, Two-Level Categories, Media & Maps

### Pluggable `PlaceProvider` Chain
Reverse geocoding alone only yields street addresses, not venues. Resolve places through a prioritized, pluggable `PlaceProvider` chain:
1. **Personal Places (local SQLite):** Always checked first (private coordinates + custom geofence radius for *Home*, *Work*, *Dave’s House*, etc.). Never leaked to public POI pools.
2. **Home Server Proxy (when connected):** Unified lookup + TOS-respectful cache shared across regionally colocated users on the same server.
   - **Admin BYOK:** Admins (not individual users) can configure API keys for providers such as **Foursquare Places**, **Google Places**, or **Apple MapKit**, alongside open datasets (**Foursquare Open Source Places**, **Overture Maps**, **OSM**).
   - Caching must respect provider TOS (e.g., cache open datasets freely; for restricted APIs like Google Places, persist only allowed place IDs and the user’s saved visit snapshot).
3. **Standalone / Offline Fallback:** On-device cache of visited/personal places + free direct lookup (e.g., Foursquare OS Places / OSM / native OS search), plus room for an optional future paid hosted Places proxy.

**Canonical Venue Identity & Chains:** `Place` records store `external_ids` (`{ fsq, osm, overture, google, ... }`), optional `chain_id` / `chain_name` (unlocking *"First time at this Starbucks!"* insights), and `(name, lat, lng)` for cross-provider and cross-server venue matching.

### Two-Level Categories + Multi-Tagging
ThymeApp deliberately separates **venue type** from **visit activity** (fixing Life Cycle’s limitation of permanently locking one activity to a venue):
- **Level 1 — Place Category:** What the place *is* (`Restaurant`, `Gym`, `Grocery`, `Church`, `Park`, `Home`, `Friend's House`, `Movie Theater`, etc.).
- **Level 2 — Activity / Context Tags:** What you *did* during **that specific visit/stay**, supporting **multiple tags per visit** (e.g., same restaurant tagged `Lunch` today and `Dinner` Friday; a theater visit tagged both `Movie` and `Hanging out with David`; Bible Study at a friend’s house and Sunday Church both grouped under `Religious Activity`).
- Places may suggest *default* activity tags without locking them. Both levels ship with built-in defaults and allow effortless user-created custom categories, colors, icons, and custom emojis.

### Photos & Media
- **Private Journal & Map Photo Clusters (No 4th Photo Backup):** When granted camera-roll access, mobile correlates on-device photo EXIF (coordinates + timestamp) directly with ThymeApp stays, timelines, and map clusters via native MediaLibrary—without duplicating or uploading the user’s whole photo library.
- **Explicit Check-In Photos:** Taking a photo during a check-in saves it to the device camera roll and links it to the check-in. **Only** photos explicitly attached to a check-in (or shared with friends) are uploaded to the self-hosted server (with resized thumbnails, optional EXIF GPS stripping on share, and admin-configurable storage quotas).

### Maps
Wrap map rendering behind a thin component abstraction so map SDKs stay decoupled from screens:
- **Mobile:** Prefer OS-native maps where practical (Apple Maps on iOS; Android native or MapLibre/OSM fallback to avoid Google Maps API-key friction for standalone/FOSS builds).
- **Web:** OpenStreetMap / MapLibre GL tiles out of the box (zero required API keys).

---

## Pillar 4: High-Level Domain Model

Implementing agents own exact Drizzle table definitions, but the core domain entities and their roles are:

| Entity | Synced? | Purpose |
| --- | --- | --- |
| `User` | Server / Auth | Account, role (`admin` \| `user` \| `managed`), auth credentials, encryption metadata |
| `Device` | Server + Local | Registered devices per user; designates `primary_device_id` for passive tracking |
| `Contact` | Synced | Unified companion/friend record (`local_only` pseudo-contact → `linked_local` \| `linked_federated`) |
| `Place` | Synced | Canonical public venue (`external_ids`, `chain_id`, `place_category_id`) or private Personal Place (`is_personal`, `geofence_radius`) |
| `Category` / `ActivityTag` | Synced | Built-in + user-custom Level 1 Place Categories and Level 2 Activity Tags (color, icon/custom emoji) |
| `Ping` | Synced (append-only) | Raw low-power location/visit/motion observation (`device_id`, coords, accuracy, motion; `ON CONFLICT DO NOTHING`) |
| `Stay` | Synced | Factual clustered dwell interval (`start_at`, `end_at`, `time_zone`, `place_id?`, confidence, optional `activity_tag_ids` / `contact_ids`, user-edited flag) |
| `Movement` | Synced | Travel segment between stays (`start_at`, `end_at`, `time_zone`, `transport_mode`, optional route polyline) |
| `ActivityOverlay` | Synced | Time-interval sub-slice (`source`, `start_at`, `end_at`, `time_zone`, `activity_tag_id`, `metadata`) carving out a `Stay` or `Movement` (Health Sleep/Workouts, future external slicers) |
| `CheckIn` | Synced | Intentional or proposed visit (`status`: `suggested` \| `confirmed` \| `dismissed` \| `offline_snapshot`, nullable `place_id`, optional many-to-one `stay_id`, `time_zone`, `visibility`, shout, sticker/emoji, `contact_ids`, `activity_tag_ids`) |
| `SharedCheckIn` | Server (relay) | Canonical shared projection + audience ACL for explicitly shared/federated check-ins, comments, and emoji reactions |
| `MediaAttachment` | Server + Local ref | Uploaded check-in photo metadata & storage key (separate from local-only camera-roll EXIF correlation) |
| `SharePolicy` | Server + Local | Extensible sharing rule per friend / future Circle (`all_non_private` \| `none` \| `selected_categories`) |
| `ImportJob` | Server | Async upload/ingestion/export job state, source adapter, progress, and temp-file cleanup tracking |
