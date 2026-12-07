# App Features & Architecture Pointers

## Primary References

- **`docs/PRODUCT.md`** — product vision, core user stories, UX guardrails, and high-level milestones
- **`docs/ARCHITECTURE.md`** — full-stack Drizzle, Elysia + Eden, Sync Engine, passive tracking, Activity Overlays, Places/Categories, Media & Maps
- **`docs/PRIVACY_AND_FEDERATION.md`** — Postgres RLS + encryption at rest, roles & Mobile/Web admin, Managed Accounts & graduation, unified Contacts/Co-Check-Ins, sharing policies, and `POST /federation/inbox`
- **`docs/IMPORTS_AND_INSIGHTS.md`** — pluggable async importers/contextualizers, canonical `.zip` export, and local insights/streaks/gamification
- **`docs/TOOLING.md`** — active stack, commands, and layout
- **`packages/mobile/src/SCREENS.md`** — mobile UX notes and feature capabilities
- **`docs/references/README.md`**, **`docs/references/swarm.md`**, **`docs/references/lifecycle.md`** — Swarm + Life Cycle product vocabulary

## Core Concept (Summary)

ThymeApp is a **standalone-first, Immich-style self-hosted** location journal blending Foursquare Swarm check-ins with Life Cycle passive tracking and recaps.

- **Mobile (`packages/mobile`) is first-class and the primary source of truth:** Works offline and completely serverless (OS backups), uses low-power OS-native passive tracking (`CLVisit` / Significant Location Changes / `CoreMotion` on iOS; `FusedLocation` / `ActivityRecognition` on Android), stores data in Drizzle SQLite, and syncs silently via a slim generic `SyncService` if connected to a server. Includes Mobile Server Admin screens.
- **Server (`packages/server`)** is a 2-container Docker Compose deployment (`postgres:18` + `thymeapp`) providing RLS + encryption at rest, sync backup/relay, unified Place API lookup/BYOK cache, async Import/Export, local/family sharing & Managed Accounts, and thin Ed25519-signed user-to-user federation.
- **Web (`packages/web`)** is an optional big-screen companion portal into a self-hosted server (deep search, maps/heatmaps, Life Cycle dashboards, Import/Export, and alternate Admin UI).
