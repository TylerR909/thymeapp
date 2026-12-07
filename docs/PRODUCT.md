# Product Overview & Milestones

ThymeApp blends [Foursquare Swarm](./references/swarm.md) (explicit check-ins, memories, streaks, social sharing) with [Life Cycle](./references/lifecycle.md) (always-on passive tracking, time slices, weekly recaps, "open after months and it still knows") in a **standalone-first, Immich-style self-hosted** package.

For architectural pillars, see [`ARCHITECTURE.md`](./ARCHITECTURE.md). For privacy, roles, managed accounts, and federation, see [`PRIVACY_AND_FEDERATION.md`](./PRIVACY_AND_FEDERATION.md). For importers, exports, and insights, see [`IMPORTS_AND_INSIGHTS.md`](./IMPORTS_AND_INSIGHTS.md).

---

## Core User Stories

1. **Standalone Zero-Server Use:** A user downloads the mobile app, grants location permissions, and uses it indefinitely without ever spinning up a server—passive stays, check-ins, categories, local photo correlation, search, donuts, and streaks all work locally (backed up via OS backups).
2. **Passive Magic + Intentional Check-In:** Passive background tracking sips battery and silently logs stays and travel time even if the app isn’t opened for months. Known personal places (*Home*, *Work*, *Bible Study*) auto-label; public stops surface as Suggested Check-Ins to confirm, edit, or dismiss.
3. **Fast, Rich Check-Ins:** Tap the `+` action to check in (live, offline GPS snapshot, or backdated), attach a photo (saved to camera roll + linked), tag Level 2 activity tags (*Lunch* vs *Dinner*, *Movie* + *Hanging out with David*), tag friends or non-user pseudo-contacts, toggle Shared vs. Off-the-Grid, and get an immediate insight/streak ceremony.
4. **Holistic Time Slices:** Apple Health / Android Health Connect splits *Sleep* and *Workouts* out of *Home* and *Travel* blocks—using the same `ActivityOverlay` architecture that post-v1 external slicers (e.g., Discord/Steam/Battle.net gaming time) will plug into later.
5. **Effortless Self-Hosted Server Connection:** A user stands up the 2-container Docker Compose stack (`postgres:18` + `thymeapp`), points the mobile app at their server URL (or QR code), logs in, chooses what existing local data to sync, and gets encrypted backup, multi-device access, and server Place API lookup.
6. **Family Hosting & Managed Accounts:** A parent hosts one server for their family, creates transparent Managed Accounts for children (non-revocable guardian visibility), and later graduates them into independent accounts where all historical data becomes strictly the child’s own.
7. **QR Friend Upgrade & Historical Backfill:** After tagging pseudo-contact *"David"* on check-ins for a year, David sets up his own server (or joins yours). Scanning David’s QR code on his Friends row handshakes the servers and offers a one-time deduplicated push of past co-check-ins.
8. **Search & History Ownership:** Users can find *"that place in Summer 2015"* effortlessly by date, place, category, activity tag, companion, or map area—and can import decades of Google Takeout / Swarm / Life Cycle history or export everything cleanly to migrate servers.

---

## Platform UX Principles (Without Over-Prescribing Screens)

Exact screen layouts and navigation structure belong to feature implementation rather than rigid upfront specs, with a few strong guardrails:

- **Mobile (`packages/mobile`) is First-Class:**
  - All daily capture, check-in, recap, search, friend management, **and Server Admin configuration** should be doable from Mobile (standalone users never use a Web app at all).
  - Use a **Native Tab Bar** so iOS benefits automatically from system **Liquid Glass** styling and adaptive vertical tab rails on iPad / wide form factors.
  - Include a prominent **`+` Check-In FAB** for rapid check-ins.
  - Keep Swarm’s personal vs. social views unified rather than splitting them into two confusing timelines.
  - See [`packages/mobile/src/SCREENS.md`](../packages/mobile/src/SCREENS.md) for feature-level mobile UX notes.
- **Web (`packages/web`) is an Immich-Style Companion Portal:**
  - Only exists as a portal into a self-hosted server (second-class to Mobile for data capture).
  - Focused on big-screen exploration and analysis: deep search, full-screen interactive maps & heatmaps, Life Cycle donuts/trends, streak exploration, bulk place/stay cleanup, Import/Export job management, and an alternate Server Admin console.

---

## High-Level Milestones

Phases express dependency order at a high level; implementing agents are free to order and parallelize work within each phase.

### Phase 1 — Core Mobile (Standalone-First)
- Local Drizzle SQLite schema (UUIDv7, `Temporal` ISO-8601 UTC) for Places, Two-Level Categories/Tags, Pings, Stays, Movements, Activity Overlays, Check-Ins, and Pseudo-Contacts.
- Low-power passive tracking (Expo local native module for iOS `CLVisit` / Significant Location Changes / `CoreMotion`, Android `FusedLocation` / `ActivityRecognition`) + lazy stay/movement clustering.
- Place lookup abstraction (Personal Places + standalone fallback) & map abstraction.
- Native Tab Bar + `+` Check-In flow (live, offline snapshot, backdated, multi-tag activities, pseudo-contacts, camera photo capture).
- Timeline (with Suggested Check-Ins), Map (pins/heatmap/paths), Life Cycle Recaps/Donuts, robust Search.
- Apple Health / Android Health Connect integration (Sleep & Workouts overlays) and local camera-roll EXIF photo correlation.
- Local Insights & Streaks engine (check-in ceremonies + periodic nudges with easy mute/opt-out).

### Phase 2 — Server Registration, Backup & Import/Export
- Full-stack Drizzle schema + migrations on **Postgres 18**, Auth (Argon2id + sessions/JWT + optional Passkeys), Postgres RLS, and application-layer encryption at rest.
- Generic `SyncService` (first-time *"Choose what to sync"* backfill, Trigger-Outbox + Cursor-Pull, single `primary_device_id` authority, full-history new-device restore, `useSyncStatus()`).
- Server Place Lookup proxy/cache with Admin BYOK configuration.
- Async Import/Export pipeline (Google Takeout, Swarm, Life Cycle, Canonical `.zip` export & migration, auto-cleanup).
- Mobile Server Admin screens (first-run setup, users/invites, quotas, Place API keys, federation toggles).

### Phase 3 — Within-Server Friends & Family
- Local friending (admin-configurable auto-friend default + user restrictions/blocks).
- Canonical `SharedCheckIn` + extensible `SharePolicy` engine (v1 UI: Shared vs. Off-the-Grid).
- Check-in photo uploads (with storage caps & EXIF sanitization), comments, stickers, and custom emoji reactions.
- Co-check-ins (auto-accept for trusted contacts, confirm prompt for others) + local pseudo-contact upgrade & historical backfill.
- Managed (Child) Accounts (transparent UI, multi-guardian visibility) + Coming-of-Age Graduation (full data handoff & retroactive private-vault revocation).
- Optional mutual-friend/server superlatives (*"Coffee King"*, *"Most New Places"*).

### Phase 4 — Federation
- QR-based Contact Upgrade & server-to-server Ed25519 key handshake.
- Admin federation governance (global toggle, domain allow/blocklist, outbound/inbound peer connection logs).
- `POST /federation/inbox` supporting `friend.*`, `checkin.upsert/delete`, `checkin.co_checkin/backfill`, and `checkin.reaction/comment`, enforcing strict user-to-user isolation.

### Phase 5 — Web Companion & Post-v1 Stretch
- **Web App (`packages/web`):** Big-screen history explorer, deep search, heatmaps, Life Cycle charts/streaks, Import/Export manager, and alternate Admin UI.
- **Post-v1 / Stretch:**
  - Power-user Friend Circles & category-based auto-sharing rules (*"only Restaurants with Dave"*, *"only Sports & Rec with Disc Golf buddy"*).
  - External `ActivityOverlay` slicers (Discord, Steam, Battle.net gaming blocks at Home).
  - Live Strava / fitness route syncing & GPX track imports.
  - Multi-tenant hosted service (`$5/yr`), optional paid high-accuracy Places proxy, and global Mayorships (only if a shared hosted network exists).
