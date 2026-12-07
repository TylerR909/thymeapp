# Tooling Roadmap

Target library/tooling selections as ThymeApp grows from scaffold to full product. Current, actually-running tooling lives in [`TOOLING.md`](./TOOLING.md). Architectural pillars (full-stack Drizzle, Sync Engine, passive tracking, places/categories) live in [`ARCHITECTURE.md`](./ARCHITECTURE.md). Product milestones live in [`PRODUCT.md`](./PRODUCT.md).

One sentence: **Expo Router + Drizzle SQLite + Generic Sync Engine + TanStack Query on mobile · TanStack Router + TanStack Query on web · Drizzle (Postgres 18) + Elysia + Eden Treaty on backend · Bun workspaces · shared Zod/DTOs · Lingui · React Hook Form wrappers.**

## Principles

- **TypeScript everywhere.** A schema or DTO change should produce static type errors across backend, mobile, and web on the next type-check—with minimal codegen friction.
- **Mobile UI reads local SQLite.** The phone is the primary source of truth; the app works completely standalone, and `SyncService` keeps an optional self-hosted server in sync in the background.
- **Full-stack Drizzle.** Unified Drizzle ORM mental model on mobile (Expo SQLite) and backend (Postgres 18).
- **Bun workspaces** for the monorepo. Turborepo only if CI / task graphs get painful.
- **Two-container self-host Docker shape from day one.** Official `postgres:18` + one `thymeapp` image (API + built web UI). No extra sync infrastructure containers.

## Package Roles

| Path | Target Role |
| --- | --- |
| `packages/mobile` | Primary app. Expo Router + Native Tab Bar, Expo SQLite + Drizzle, generic `SyncService`, TanStack Query (for online social/POI queries), Expo local native module for OS-native passive tracking & Health. |
| `packages/web` | Companion portal for self-hosted servers (big-screen history explorer, search, heatmaps, Import/Export, alternate Admin UI). Target: TanStack Router + Query + Tailwind + Lingui, Eden Treaty client. |
| `packages/server` | Elysia API + Drizzle (Postgres 18) with RLS & encryption at rest, Sync push/pull, Place API proxy/BYOK, async Import/Export, Federation inbox. |
| `packages/types` | Shared Zod schemas and Sync/API DTOs imported across server, mobile, and web. |
| `packages/components` | Shared tokens and universal primitives once truly shared across RN and web. |

## Layer Selections

### Mobile
- **Framework & Routing:** Expo (development builds, CNG) + Expo Router + Native Tab Bar (iOS Liquid Glass / adaptive rail).
- **Local DB & Sync:** Expo SQLite + Drizzle (`useLiveQuery`, bundled migrations, UUIDv7 IDs, `Temporal` ISO-8601 UTC) + generic Trigger-Outbox / Cursor-Pull `SyncService` (see [`ARCHITECTURE.md`](./ARCHITECTURE.md)).
- **Remote / Cache:** Eden Treaty + TanStack Query for online-only views (friends’ feeds, nearby POI lookup, server admin).
- **Styling:** NativeWind / Uniwind (or Unistyles) aligned with web Tailwind.
- **Forms & i18n:** React Hook Form + shared Zod schemas; Lingui (already installed).

### Web
- **Routing & Data:** TanStack Router + TanStack Query + Eden Treaty (`import type { App }`).
- **Styling, Forms & i18n:** Tailwind CSS, React Hook Form, Lingui.

### Backend
- **Database & ORM:** **Postgres 18** + **Drizzle ORM** + Drizzle migrations + Postgres RLS (`DB_USER` non-superuser role) + application-layer encryption at rest.
- **HTTP & Client Types:** Elysia + Eden Treaty (`export type App = typeof app`) + OpenAPI.
- **Auth:** Argon2id password hashes + sessions/JWT + optional Passkeys (WebAuthn). Admin-created / invite-link onboarding by default (optional open-signup toggle for hosted deployments).
- **Logging:** `@thymeapp/logging` (LogTape) → stdout JSON/pretty. Self-hosters ship logs wherever they want.

## Docker Shape (Already Shipped Baseline)

See [`LOCAL-DB.md`](./LOCAL-DB.md):
- **Local (`docker-compose.yaml`):** `postgres` (Postgres 18, dev + test DBs), `server` (`bun --hot`), `web` (Vite HMR). Ephemeral host ports (`bun urls`) for worktree isolation.
- **Self-host (`docker-compose.example.yml`):** Official `postgres:18` + one `ghcr.io/tylerr909/thymeapp` image (API serves built web UI).
- **Still later:** Drizzle migration runner + dump-before-migrate, test DB flush helper, GHCR image publish.

## Deliberately Rejected / Deferred

- **Joist & GraphQL:** Not a fit—ThymeApp’s phone is the source of truth rather than a server-authoritative domain-rules workflow. Full-stack Drizzle + Eden Treaty is simpler and unified.
- **PowerSync:** Adds a 3rd Docker container, `wal_level=logical` replication slot ops, and separate YAML sync rules; unnecessary for single-author, mostly write-once location history.
- **Push notifications:** After real App Store / Play distribution.
- **Observability beyond stdout:** `@thymeapp/logging` is in; disk rotation / remote ingest wait.
- **Module federation / microfrontends:** No—workspace packages + imports.
- **Turborepo:** Only if Bun workspace scripts + CI become slow.

## Adoption Rule

Do not install upcoming packages (TanStack, NativeWind, Eden, Drizzle on server, etc.) preemptively until a task actually implements that layer.
