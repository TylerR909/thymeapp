# Privacy, Roles, Managed Accounts & Federation

Location history is deeply sensitive. ThymeApp is designed so users and families own their data with **honest, practical self-hosted security**—strong defense against leaked database dumps, cross-user bugs, and casual admin snooping, without breaking normal UX (standard logins, password resets, async server-side imports/exports, and social sharing).

---

## Security & Encryption Model

- **Postgres Row-Level Security (RLS):** Every user-owned table enforces Postgres RLS via a scoped session variable (`SET LOCAL app.current_user_id = ...` inside the request transaction) on a **non-superuser app DB role** (`DB_USER`, distinct from Postgres superuser `POSTGRES_USER` / `dbadmin`). Every user table must enable **`FORCE ROW LEVEL SECURITY`** (or be owned by a separate migration role) so table owners and superusers never silently bypass policies. A missing `WHERE user_id = ...` bug in API code cannot leak another user’s rows.
- **Application-Layer Encryption at Rest:** Sensitive location/visit payloads (`pings`, `stays`, `movements`, `activity_overlays`, private `places`, `check_ins`) are encrypted before being persisted in Postgres using keys supplied **outside the database** (env secret / Docker secret / KMS).
  - **What this protects against:** Stolen `pg_dump` backups, exposed Postgres ports, or SQL injection exfiltration yield uncrackable data.
  - **Honest trust boundary:** Because the server holds the key needed for standard password resets, async Import/Export, and server-side queries, a hoster with root OS access to both the host secrets and Postgres is trusted (the Immich trust model). Users who do not trust a server operator should self-host their own instance.
- **Zero Sensitive Data in Logs:** Never log coordinates, addresses, check-ins, or other per-user RLS-protected fields via `@thymeapp/logging`.
- **Authentication & Password Reset:** Standard username/password (Argon2id hashes + revocable sessions: bearer on mobile, cookie on web) with optional Passkeys (WebAuthn). For password resets without adding a 3rd mail container, support **Admin-generated single-use reset links** out of the box (ideal for family servers) plus **optional SMTP env vars** (`SMTP_URL`) inside the app container for self-serve email resets.

---

## User Roles & Admin Scope

| Role | Capabilities |
| --- | --- |
| **Admin** | A normal user who also has **Server Config** access—manageable from **both Mobile and Web**. |
| **Standard User** | Full control over their own data, devices, sharing rules, imports/exports, and friends. |
| **Managed Account** | Typically a child’s account linked to one or more Guardians (see below). |

### What Admins Administer (and Cannot See)
- **Strict Admin Blindness in the App:** The Admin UI and Admin APIs have **zero endpoints** to browse, search, or decrypt other users’ private location histories or check-ins.
- **Admin controls:**
  - First-run server setup wizard (creates initial Admin).
  - User creation & single-use invite links (no open public signup by default; optional config flag for future hosted/multi-tenant deployments).
  - Local social default (e.g., admin-configurable *"auto-friend users on this server"* for a family server vs. off for a multi-tenant server).
  - Storage & photo upload caps, import limits.
  - Server-level **Place API BYOK** keys and provider preferences.
  - Global gamification defaults.
  - **Federation governance:** Global federation on/off toggle, remote domain allowlist/blocklist, and an **outbound/inbound peer connection log** (showing which external servers this instance talks to, request counts, and health—without exposing user check-in payloads).

---

## Managed (Child) Accounts & Coming-of-Age Graduation

Family self-hosting often includes children whose location parents need to see while they are minors, without turning the app into covert spyware or trapping the child’s data forever.

- **Multiple Guardians:** A Managed Account can be linked to one or more Guardians (e.g., both parents).
- **Mandatory Transparency:** The child’s UI must **plainly and permanently indicate** that their account is managed and visible to named Guardian(s) (guarding against abusive or covert tracking).
- **Non-Revocable Visibility While Managed (Online RLS Read, Never Mirrored):** Guardians view a managed child’s private vault (`pings`, `stays`, `movements`, `activity_overlays`, private `check_ins`) via **online RLS-scoped read queries** (`EXISTS` check on a `guardianships` table)—never copied into the guardian’s `SyncService` SQLite tables. While managed, the child cannot block or hide their data from their Guardian(s).
- **Coming-of-Age Graduation (Handoff):**
  - **Any single Guardian** on the account can graduate a Managed Account into an independent **Standard User**.
  - **The child’s data is 100% theirs:** Graduation removes the `guardianships` rows—immediately and **retroactively revoking** Guardian read access to the child’s entire private vault (`pings`, `stays`, `movements`, `activity_overlays`, private `check_ins`), and guardian clients clear any cached query views.
  - Former guardians automatically transition into normal Friends with a default `SharePolicy: 'none'`, letting the newly independent user explicitly choose what to share going forward.

---

## Unified Contacts, Pseudo-Friends & Co-Check-Ins

Every person a user hangs out with lives in one unified `Contact` list:

1. **Pseudo-Contact (`local_only`):** Created inline with just a name (*"David"*, *"Wife"*)—even if they never install ThymeApp. Immediately usable for tagging check-ins, stays, and personal memories (*"First time with David in 3 months"*).
2. **Co-Check-Ins ("Check in with / for others"):**
   - Tagging a linked friend lets a single check-in count for both people (history, memories, streaks).
   - Trusted contacts (e.g., a spouse with *"auto-accept co-check-ins"* enabled) receive tagged check-ins directly; other friends get a quick confirm prompt so nobody can inject unwanted visits into their timeline.
   - Co-check-ins respect private intent: a friend cannot expose your private group check-in or broadcast your tag to strangers outside your consent. Shared friend feeds must **never leak `local_only` pseudo-contact names** or unconsented third-party tags.
   - When a co-check-in references a **Personal Place** (*"Dave’s House"*) or a custom category (*"Bible Study"*), the payload carries a lightweight label/coordinate snapshot so the recipient can accept or map it into their own taxonomy without polluting theirs.
   - **Cross-user deduplication safety:** If the recipient *already* has their own check-in for the same place/time (e.g., both people checked in at dinner), co-check-in delivery/backfill links the sender as a companion on the recipient’s existing check-in **without overwriting** the recipient’s shout, photos, or tags.
3. **Effortless Upgrade + One-Time Historical Backfill:**
   - When a pseudo-contact eventually joins (either on **your server** or their **own federated server**), you open their row in your Friends list and tap **Scan QR**.
   - Scanning links the contact (`local_only` → `linked_local` or `linked_federated`) and prompts: *"Send your past co-check-ins with [Name]?"* (excluding Off-the-Grid check-ins by default, with review/confirm).
   - Both local and federated backfill run through the **exact same canonical ingestion & deduplication pipeline** (the same envelope used by Import/Export), displaying *"Synced from [Friend]"* for the recipient to accept or dismiss.

---

## Sharing Policies (Simple v1 UI, Power-User Ready Schema)

- **Raw telemetry (`pings`, `stays`, `movements`, `activity_overlays`)** is **always private**—never shared with friends or federated (only visible to Guardians on a Managed Account).
- **Only Check-Ins share:**
  - **v1 UI:** Simple **Shared (Friends)** vs. **Private (Off the Grid)** toggle per check-in, plus per-friend sharing toggle and local-server auto-friend default.
  - **Canonical shared record:** Explicitly shared check-ins publish one canonical `SharedCheckIn` projection + audience ACL (avoiding N-way row duplication on your server, so edits and un-shares propagate cleanly).
  - **Extensible `SharePolicy` engine underneath:** Policies are structured as rules (`mode: 'all_non_private' | 'none' | 'selected_categories'`, optional `category_ids`, optional `precision: 'exact' | 'city'`) attached per friend (and later optionally per Circle). This lets v1 stay dead-simple while enabling future power-user rules—such as *"only share Restaurants with Dave"*, *"only Sports & Rec with my Disc Golf friend"*, or *"Family sees Vacation & Medical"*—with zero schema rewrites.
- **Strict User-to-User Federation Isolation:** Person A on Server A sharing with Person B on Server B **never** exposes Person A’s data to other users on Server B.

---

## Federation Protocol

ThymeApp federation is intentionally thin and self-contained—**no full ActivityPub / Mastodon protocol complexity**.

### Handshake (QR-Driven)
1. Each federated server exposes its instance host public key at `/.well-known/thymeapp` (for domain-level identity and SSRF/domain checks).
2. User B displays a QR code / invite link containing their server base URL, user handle, single-use invite token, and User B’s Ed25519 public key.
3. User A scans it (standalone or from an existing pseudo-contact row).
4. Server A checks its Admin federation allow/blocklist, then dispatches a `friend.request` to Server B carrying **User B’s single-use invite token** (first-contact credential) and **User A’s Ed25519 public key** (signed by Server A’s host key / User A’s key).
5. User B confirms/rejects the request; upon confirmation, both servers store the mutual Ed25519 peer public keys and link the friendship.

### Transport (`POST /federation/inbox`)
A single signed HTTP/JSON endpoint handles all server-to-server events, verifying Ed25519 HTTP signatures (and sender event IDs for idempotency) and immediately rejecting unknown, revoked, private/link-local SSRF targets, or admin-blocked domains:
- `friend.request` / `friend.accept` / `friend.remove` (on `friend.remove`, sends a retraction instructing the peer server to drop cached `SharedCheckIn` cards; accepted co-check-ins that became the recipient’s own `CheckIn` remain in their personal history)
- `checkin.upsert` / `checkin.delete` (propagates shared check-in cards, edits, and un-share tombstones; the receiving server stores the received card encrypted under its own storage model)
- `checkin.co_checkin` / `checkin.backfill` (reuses the canonical check-in archive envelope for deduplicated ingestion)
- `checkin.reaction` / `checkin.comment` (emoji reactions—including custom emojis—and comments on shared check-ins)
