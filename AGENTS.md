# Agent notes

Read [`docs/TOOLING.md`](docs/TOOLING.md) for what runs today, [`docs/PRODUCT.md`](docs/PRODUCT.md) for product vision and milestones, [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for architectural pillars (full-stack Drizzle, Elysia + Eden, Sync Engine, passive tracking, places/categories), [`docs/PRIVACY_AND_FEDERATION.md`](docs/PRIVACY_AND_FEDERATION.md) for security/RLS/roles/managed accounts/federation, and [`docs/IMPORTS_AND_INSIGHTS.md`](docs/IMPORTS_AND_INSIGHTS.md) for importers, exports, and insights. T3 Code actions are in [`t3.json`](t3.json). A new worktree runs `scripts/t3-setup.ts` (`bun install`, then copies `.worktreeinclude` files from `T3CODE_PROJECT_ROOT`). [`docs/DEPENDENCIES.md`](docs/DEPENDENCIES.md) explains deliberate version locks. [`docs/ROADMAP.md`](docs/ROADMAP.md) tracks upcoming tooling/library adoption — do not install unrequested packages unless the task calls for them. Bun workspaces, not npm/yarn.

Product language:

- **Swarm** / **Foursquare Swarm** → [`docs/references/swarm.md`](docs/references/swarm.md)
- **Lifecycle** / **Life Cycle** / **LifeCycle** → [`docs/references/lifecycle.md`](docs/references/lifecycle.md)
- How this repo combines them → [`docs/references/README.md`](docs/references/README.md)

If a task mentions Swarm, Lifecycle, check-ins, recaps, slices, stickers, mayorships, or “open after months and it still knows,” read those files first.

Root `bun start` is Docker Compose (postgres + server + web). Mobile is **host** `cd packages/mobile && bun run ios` (development build, not Expo Go). `bun start` is Metro only; `i` opens the installed client. Do not commit `ios/` or `android/` (CNG). User-facing strings go through Lingui (`<Trans>` / `t\`...\``), then `bun run i18n:extract`. Logging is `@thymeapp/logging` (`createLogger`). That package must not import other `@thymeapp/*` packages. Do not log RLS-private user data. Jest (`bun run test`) registers `toHaveLogged` via `test/setupTests.ts`. Assert with `expect().toHaveLogged('...')`; do not mock `Logger`. Do not use `bun test` (Bun's own runner). Use `Temporal`, not `Date`. Polyfill `temporal-polyfill/global` at the web and mobile entries (Hermes / browsers). Bun already has native `Temporal`; do not polyfill the server.
