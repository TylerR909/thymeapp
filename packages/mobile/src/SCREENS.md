# Mobile UX Notes & Capabilities

Product vocabulary: **Swarm** = [`docs/references/swarm.md`](../../../docs/references/swarm.md), **Lifecycle** = [`docs/references/lifecycle.md`](../../../docs/references/lifecycle.md), combined in [`docs/references/README.md`](../../../docs/references/README.md).
Canonical architecture & product scope: [`docs/PRODUCT.md`](../../../docs/PRODUCT.md), [`docs/ARCHITECTURE.md`](../../../docs/ARCHITECTURE.md), [`docs/PRIVACY_AND_FEDERATION.md`](../../../docs/PRIVACY_AND_FEDERATION.md), [`docs/IMPORTS_AND_INSIGHTS.md`](../../../docs/IMPORTS_AND_INSIGHTS.md).

> **Note for implementing agents:** Exact screen layouts and tab groupings are intentionally flexible during feature development—do not treat these notes as a rigid wireframe spec. Preserve the UX guardrails below.

---

## Navigation & Layout Guardrails

- **Native Tab Bar:** Use a native tab bar so iOS gets automatic system **Liquid Glass** styling and adaptive vertical rails on iPad / wide form factors.
- **Prominent `+` Check-In FAB:** Checking in should always be one tap away.
- **Unified Timeline:** Avoid Swarm’s confusing split between two separate "Personal" and "Social" timelines—unify personal stays/check-ins and suggested visits with clean filters (e.g., *Me* / *Friends*).
- **Standalone-First Onboarding:** The app must be immediately usable without logging into a server. Connecting to a self-hosted server (by URL or QR code) is optional and triggers a *"Choose what to sync"* onboarding step when first linking an account.
- **Mobile-First Admin:** Server Admins should be able to administer their server (users/invites, quotas, Place API BYOK keys, federation toggles & peer logs) directly from Mobile, not only from Web.

---

## Core Feature Capabilities

### Server Connection, Auth & Multi-Device
- Connect to a self-hosted server via URL or QR code (or continue standalone).
- Login with username/password (plus optional Passkeys); registration via Admin-created account or single-use invite link (auto-opens registration flow via deep link / QR).
- Designate whether this device is the account’s **primary passive tracking device** (secondary devices like an iPad view history and make manual check-ins without emitting competing passive GPS streams).
- Optional, unobtrusive sync status indicator (`useSyncStatus()`) where relevant (e.g., pending uploads or offline feed banner).

### Check-In Flow (`+` FAB)
- **Live check-in:** Pulls current location and resolves nearby places via the prioritized `PlaceProvider` chain (Personal Places → Home Server → Standalone fallback).
- **Offline & Backdated check-ins:** Snapshot GPS coordinates when off-grid for later place lookup, or manually pick a past time/place.
- **Rich enrichments:**
  - Two-level categories: **Place Category** + multi-taggable **Activity / Context Tags** (e.g., *Lunch* vs *Dinner*, *Movie* + *Hanging out with David*, *Religious Activity*) with effortless custom tag/category creation.
  - **Companions / Co-Check-Ins:** Tag linked friends *or* non-user pseudo-contacts by name only (created inline).
  - **Photos:** Take a photo in-app (saves to device camera roll + links to check-in) or pick from camera roll.
  - **Stickers / Custom Emojis** & short note / shout.
  - **Visibility toggle:** Shared (Friends) vs. Off-the-Grid (Private).
- **Immediate Check-In Ceremony:** Displays synchronous insights on confirmation (e.g., *"That’s 6 weeks at coffee shops!"*, *"First time at this Starbucks!"*, *"Last here 4 months ago"*).

### Timeline, Suggested Visits & Stays
- Chronological history of stays, travel movements, check-ins, and **Suggested Check-Ins** (from passive stops at unrecognized/public places) where users can confirm, label as a Personal Place, edit/split/merge stays, or dismiss.
- Locally correlated camera-roll photos (by EXIF coordinates + timestamp) appear inline without duplicating/uploading the whole photo library.
- Friends’ shared check-ins support comments and custom emoji reactions.

### Map
- Interactive map supporting:
  - Check-in pins (all-time or filtered by date range)
  - Heat map (weighted by stay duration vs. brief pop-ins)
  - Movement history / travel routes (including high-res imported workout routes in Phase 5)
  - On-device photo clusters (zoom in to browse photos taken at a location)

### Recaps, Insights & Search
- **Life Cycle Recaps:** Day / week / month / year donut charts across Place Categories and Activity Tags (with Apple Health / Android Health Connect **Sleep** and **Workouts** cleanly sliced out of *Home* / *Travel*), plus weekly recap schedule (Sun/Mon).
- **Streaks & Proactive Insights:** Local habit/streak tracking with easy global or per-category notification muting.
- **Exploration Stats:** States/countries/cities visited, top places, lifetime stats, stickers & custom emojis, optional mutual-friend superlatives.
- **Robust Search (High Priority):** Fast local search by place name, date / range (*"Summer 2015"*), city/region, Place Category, Activity Tag, companion/friend tagged, or map bounds.

### Friends, Contacts & Managed Accounts
- Unified Friends / Contacts list showing linked friends (local & federated) alongside `local_only` pseudo-contacts.
- **QR Upgrade & Backfill:** Tap Scan QR on a pseudo-contact (or Add Friend) to complete a local link or federated server handshake, with an optional one-time deduplicated push of past co-check-ins (excluding Off-the-Grid by default).
- Per-friend sharing controls (v1: share toggle + co-check-in auto-accept; backed by extensible `SharePolicy` for future category filters / Circles).
- **Managed Accounts:** Plainly badged in the child’s UI (*"Managed by [Parent]"*); guardians manage visibility and trigger Coming-of-Age Graduation (handing full historical ownership to the child).
