# Workspace Architecture

**ThymeApp** — self-hosted location tracking combining Swarm check-ins and Lifecycle recaps (`docs/references/`).
**Package manager**: Bun (not npm/yarn). See [`docs/TOOLING.md`](../../docs/TOOLING.md).

## Layout

### `packages/mobile/`
Expo + React Native (development builds, not Expo Go). SQLite + Drizzle. Primary check-in / stay UI.

### `packages/web/`
Vite + React. Server admin and per-user history browser.

### `packages/server/`
Bun + Elysia. Postgres 18 in `docker-compose.yaml`.

### `packages/logging/`
LogTape helper (`createLogger`). Leaf package — must not import other `@thymeapp/*` packages.

### `packages/components/`
Shared UI. Keep RN-safe / universal.

### `packages/types/`
Shared TypeScript / Zod types and DTOs.
