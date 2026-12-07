---
applyTo: "packages/server/**/*"
---

# Backend Development

Canonical specs: [`docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md), [`docs/PRIVACY_AND_FEDERATION.md`](../../docs/PRIVACY_AND_FEDERATION.md), [`docs/IMPORTS_AND_INSIGHTS.md`](../../docs/IMPORTS_AND_INSIGHTS.md), and [`docs/TOOLING.md`](../../docs/TOOLING.md).

## Overview
Self-hosted **Bun + Elysia** API server backing ThymeApp’s standalone-first mobile app and optional web companion:
- Typed API via **Elysia + Eden Treaty** (`export type App = typeof app`) with shared Zod DTOs in `packages/types`
- **Postgres 18** + **Drizzle ORM** with **Row-Level Security (`FORCE ROW LEVEL SECURITY`)** on a non-superuser runtime role (`DB_USER`) and application-layer encryption at rest
- Generic `POST /sync/push` + `GET /sync/pull` endpoints, unified Place API proxy/BYOK cache, async Import/Export jobs, and thin Ed25519-signed `POST /federation/inbox`

## Tech Stack
- **Runtime**: Bun + Elysia, Docker Compose (`docs/TOOLING.md`)
- **Database**: Postgres 18 + Drizzle (`docs/LOCAL-DB.md`)
- **Logging**: `@thymeapp/logging` (LogTape) — never log RLS-private user data
- **Time**: Native `Temporal` (do not polyfill the server; do not use `Date`)
- **Auth**: Invite-only / Admin-provisioned Argon2id sessions/JWT (+ optional Passkeys); Admin reset links + optional SMTP

## Development Guidelines
- Enforce RLS via `SET LOCAL app.current_user_id` inside request transactions on a non-superuser, RLS-enforced role; Admin endpoints must never query user location vaults.
- Respect Managed Account guardianship policies (`EXISTS` on `guardianships` for online reads; retroactive revocation on graduation).
- Validate all inputs with Zod / Elysia schemas and enforce SSRF + Admin allow/blocklist checks on outbound federation requests.
