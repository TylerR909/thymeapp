# ThymeApp

<img src="docs/assets/icon.png" alt="ThymeApp icon: a map pin with a thyme sprig" width="96" height="96" />

Standalone-first, self-hosted location tracking: [Foursquare Swarm](docs/references/swarm.md)–style check-ins plus [Life Cycle](docs/references/lifecycle.md)–style recaps. See [docs/PRODUCT.md](docs/PRODUCT.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/PRIVACY_AND_FEDERATION.md](docs/PRIVACY_AND_FEDERATION.md), [docs/IMPORTS_AND_INSIGHTS.md](docs/IMPORTS_AND_INSIGHTS.md), [docs/references](docs/references/README.md), and [docs/TOOLING.md](docs/TOOLING.md).

Licensed under the [GNU Affero General Public License v3.0](LICENSE).

## Requirements

- **Bun** and **Node.js** pinned in [`mise.toml`](mise.toml) (`mise install`). CI uses the same file through `jdx/mise-action`.

## Layout

- **`packages/mobile/`** — Expo + React Native app
- **`packages/web/`** — Vite admin + history browser (scaffold)
- **`packages/server/`** — Bun + Elysia stub. Local Postgres via Compose. Release image also serves the web UI.
- **`packages/logging/`** — LogTape (`createLogger`, redacted console; unit tests intercept)
- **`packages/components/`**, **`packages/types/`** — empty until two apps share UI or Zod/DTOs

## Quick start (host)

Run this on the Mac, not inside the Dev Container.

```bash
bun install
bun db             # Postgres (thymeapp + thymeapp_tests_1)
bun start          # Compose: postgres + server + web
bun urls           # host ports Docker assigned
bun start:mobile   # Expo / Metro — then press `i` for iOS Simulator
```

Inside a package, `bun start` is still that package on the host (`packages/mobile` = Metro, `packages/server` = `bun --hot`, `packages/web` = Vite). Root `bun start` is Compose only. Details: [`docs/LOCAL-DB.md`](docs/LOCAL-DB.md). `bun precheck` is type-check + lint. `bun run test` is Jest (mobile, web, server, shared packages). `test/setupTests.ts` registers `toHaveLogged`.

## Mobile

Not Expo Go. Development build, same as Expo’s docs:

```bash
cd packages/mobile
bun run ios                 # compile + install + Metro (Simulator)
bun run ios -- --device     # same, iPhone
bun start                   # later: Metro only, then `i`
```

## Dev Container

Optional Linux box. It cannot launch Simulator.app. Prefer host `bun start:mobile` for Expo.
