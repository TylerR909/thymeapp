# Development Tooling

Canonical stack and commands live in [`docs/TOOLING.md`](../../docs/TOOLING.md) and [`AGENTS.md`](../../AGENTS.md). Exact versions live in `mise.toml` and `package.json`; deliberate upgrade locks live in [`docs/DEPENDENCIES.md`](../../docs/DEPENDENCIES.md).

From the repo root:

```bash
bun install
bun start          # Compose: postgres + server + web
bun start:mobile   # host Expo / Metro
bun db             # Postgres 18 up --wait
bun precheck       # type-check + lint + mobile i18n check
bun run test       # Jest across all packages (never `bun test`)
```

- **Bun** workspaces — never npm/yarn
- **TypeScript**, **ESLint** + Prettier, **Lefthook** (staged lint + type-check + Jest)
- **Jest** (`bun run test`) for every package; `test/setupTests.ts` registers `toHaveLogged` — do not use `bun test`
- **Expo development builds** (not Expo Go). `cd packages/mobile && bun run ios`, then `bun start` + `i`. No committed `ios/` or `android/` (CNG)
- **Lingui** on mobile (`<Trans>` / `t\`...\``; run `bun run i18n:extract`)
- **LogTape** via `@thymeapp/logging` (`createLogger`; leaf package — no `@thymeapp/*` imports)
- **`Temporal`** everywhere (not `Date`); polyfill at web/mobile entries, native on server
- **Vite** for web. Prefer **host** Bun for mobile; the Dev Container cannot launch Simulator.app
