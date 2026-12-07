# Importers, Exporters & Insights

History should never be trapped inside Google, Foursquare/Swarm, Life Cycle, or a previous ThymeApp server. At the same time, ThymeApp’s value comes from turning that history into personal insights and fun check-in ceremonies—even when running 100% standalone.

---

## Pluggable Import & Contextualization Pipeline

All external archives flow through **one unified, async server ingestion pipeline** designed so adding a new format (e.g., a community-requested Strava, OwnTracks, or Facebook importer) is simply adding a new typed adapter without changing upload, storage, or sync mechanics.

### Pipeline Flow
1. **Upload:** User uploads a plaintext archive (`.json`, `.csv`, `.gpx`, `.zip`) to the server via Mobile or Web.
2. **Async Parse via Adapter:** A background `ImportJob` streams/parses the file through a format-specific `ImportAdapter` that emits canonical ThymeApp records (`Place`, `Ping`, `Stay`, `Movement`, `ActivityOverlay`, `CheckIn`).
3. **Deduplicate & Retroactively Contextualize:**
   - **Same-owner idempotent deduping:** For the same user’s own archive imports, match by external source ID first, then by spatial + temporal proximity (e.g., same place/coords within ~100m and ~5 minutes) so re-uploading an archive never duplicates history. (Cross-user co-check-in backfill uses the same canonical check-in envelope but **never overwrites** the recipient’s existing shout, photos, or tags—an overlapping check-in simply links the sender as a companion.)
   - **Retroactive contextualization:** Imports don’t just fill blank gaps—they enrich existing records. For example, importing a **Strava / GPX** track whose coordinates and timestamps overlap an existing generic `Movement` retroactively attaches the high-res polyline and tags it as a `Run` / `Workout`; importing Health sleep intervals subdivides existing `Home` stays.
4. **Encrypt, Persist & Sync:** Records are encrypted at rest into Postgres under the user’s RLS scope, advancing `sync_seq` so connected devices pull the imported history cleanly on their next sync.
5. **Cleanup:** The uploaded temp file is **deleted immediately** once ingestion completes (or fails/expires).

### Target Import Adapters
- **Phase 2 (Initial Adapters):**
  - **Google Takeout / Google Maps Timeline:** Both legacy Semantic Location History JSON and newer on-device `Timeline.json`.
  - **Foursquare / Swarm GDPR Export:** Check-ins, venues, shouts, categories, and attached photos.
  - **Life Cycle Export:** CSV stays/overlays and categories.
  - **ThymeApp Canonical Archive:** Full account restore / server-to-server migration.
- **Phase 5 (Stretch Adapters):**
  - **Strava / GPX (and future live integrations):** High-res workout/travel route polylines and retroactive activity contextualization.

*Maintenance note:* Because importers map directly to canonical schemas, schema migrations that change core fields should update the canonical import contract and adapter tests together.

---

## Canonical Export & Server Migration

- **On-Demand Plaintext Export:** Users can request a full export of their data at any time. The server decrypts their records asynchronously and packages a **ThymeApp Canonical Archive (`.zip` with `manifest.json` + NDJSON files + optional media)**.
- **Auto-Cleanup:** Export archives are served via authenticated one-time/short-lived download links and **automatically deleted** after download completion or a short TTL cron.
- **Unified Envelope:** The canonical check-in NDJSON format inside exports is intentionally reused for **co-check-in historical backfill** (both within-server and federated), so there is only one ingestion/dedup contract to maintain.

---

## Insights, Streaks & Gamification

Insights are computed **locally from SQLite** so they work identically for standalone (serverless) users and self-hosted users alike. Streaks and weekly insights evaluate across **confirmed Check-Ins, labeled Stays, and Activity Overlays** (so passive Life Cycle users and Health sleep/workout streaks work without requiring a manual check-in for every visit).

### Two Insight Cadences
1. **Immediate Check-In Ceremony (Synchronous on Explicit Check-In):**
   - Triggered right after checking in:
     - *"That’s 6 weeks in a row at coffee shops!"*
     - *"First time at this Starbucks!"* (via chain matching)
     - *"Last time you were here was 4 months ago."*
     - *"18 states / 4 countries visited!"*
2. **Proactive / Periodic Insights (Local Scheduled Job & Local Notifications — Hourly/Daily/Weekly):**
   - Evaluates patterns and habits against local history and uses **on-device local notifications** (distinct from remote server push notifications, which wait until store distribution):
     - **Weekly Recaps:** Life Cycle–style summary (*"You only got 36 hrs of sleep this week"*, top places, time by category).
     - **Streak & Habit Nudges:** *"You just broke a 3-week streak at Bible Study"*, *"Got plans this weekend? Continue your 22-week streak at Asian Markets!"*, *"You’re about to go 2 days without a workout — you usually only take 1 day off."*
   - **First-Class Quiet Controls:** Users must have dead-simple controls to disable proactive notifications globally or mute specific categories/streaks.

### Stickers, Custom Emojis & Social Gamification
- **Stickers & Custom Emojis:** Unlockable category stickers (Swarm-inspired fun) plus user- and server-customizable emojis usable on check-ins, categories, and social reactions.
- **Social Superlatives (Server / Mutual Friends):** Lightweight, optional fun among mutual friends or a family server (e.g., weekly *"Coffee King"*, *"Most New Places"*, *"Most Check-Ins"*), with admin-configurable toggles.
- **Mayorships Explicitly Deferred:** Classic Swarm global Mayorships break down in small or partial federated friend graphs (contradictory mayors across non-overlapping friend circles, or 1–2 users always owning their local grocery store). Do not implement global Mayorships in self-hosted/federated v1; revisit only if a shared hosted network exists later.
