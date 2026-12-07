# Tooling and layout

Product overview & milestones: [`PRODUCT.md`](./PRODUCT.md). Architecture & sync: [`ARCHITECTURE.md`](./ARCHITECTURE.md). Privacy & federation: [`PRIVACY_AND_FEDERATION.md`](./PRIVACY_AND_FEDERATION.md). Imports & insights: [`IMPORTS_AND_INSIGHTS.md`](./IMPORTS_AND_INSIGHTS.md). Product vocabulary (Swarm / Lifecycle): [`references/`](./references/README.md). Tooling roadmap: [`ROADMAP.md`](./ROADMAP.md). Deliberate version locks live in [`DEPENDENCIES.md`](./DEPENDENCIES.md); exact installed versions live in `mise.toml` and `package.json`.

## Stack

| Layer | Choice | Why |
| --- | --- | --- |
| Package manager | **Bun** (`mise.toml`) | Workspaces + Elysia runtime. Pin via [mise](https://mise.jdx.dev); CI uses `jdx/mise-action`. |
| Linker | hoisted (`bunfig.toml`) | Isolated is Bun’s modern default, but Expo Doctor still flags same-version native duplicates. |
| Node | **Node.js** (`mise.toml`) | Active LTS pinned locally and in CI via `mise.toml`. |
| Language | **TypeScript** | Strict shared config. See [`DEPENDENCIES.md`](./DEPENDENCIES.md) for upgrade locks. |
| Mobile | **Expo + Expo Router** | React Native development builds (`expo-dev-client`), not Expo Go. React Compiler on (`experiments.reactCompiler`). RN Strict TypeScript API is default. |
| Mobile i18n | **Lingui** | Catalogs in `packages/mobile/src/locales`. Web Lingui is still later. |
| Device builds | **Local Xcode (7-day) + EAS project** | EAS project `43103bb3-73ff-45dc-942c-da48c97d1c56`. Cloud iOS device builds need a paid Apple Developer Program membership. |
| Mobile data | **SQLite + Drizzle** | Bundled migrations via `drizzle-kit`. See [`DEPENDENCIES.md`](./DEPENDENCIES.md) for upgrade locks. |
| Web | **Vite + React** | Admin + history browser. Scaffold only. React Compiler via `reactCompilerPreset()`. |
| Server | **Bun + Elysia** | `/health` liveness, `/ready` Postgres `SELECT 1`, `@logtape/elysia` request logs. Local run is Compose (`bun start`). |
| Postgres | **Postgres 18** (Compose) | One instance, `thymeapp` + `thymeapp_tests_*`. Host ports are ephemeral (`bun urls`). See [`LOCAL-DB.md`](./LOCAL-DB.md). |
| Tests | **Jest** (`jest-expo` on mobile) | One runner for mobile, web, server, and shared packages. Bun cannot load React Native, so we do not use `bun test`. |
| Lint | **ESLint** | `@eslint/compat` shims React / React Native plugins while they still call removed context methods. |
| Hooks | **Lefthook** | Staged ESLint + type-check + Jest. |
| Logging | **LogTape** via `@thymeapp/logging` | `createLogger({ name })` — redacted console. Unit tests intercept in memory (`toHaveLogged`). |
| License | **AGPL-3.0-only** | Self-hosted network app. |

## Commands

Same names in every package: `start`, `lint`, `lint:fix`, `type-check`, `precheck`. Runnables also have `smoke`.

From the repo root:

```bash
bun start          # Compose: postgres + server (bun --hot) + web (Vite)
bun urls           # host ports Docker assigned
bun start:mobile   # host Expo / Metro
bun db             # postgres up --wait
bun precheck       # type-check + lint
bun run test       # Jest: core, logging, server, web, mobile
```

Root `start` is Docker Compose. It is not `expo run:ios`. Mobile is still host-only. Full story: [`LOCAL-DB.md`](./LOCAL-DB.md).

## T3 Code

[`t3.json`](../t3.json) replaces Conductor. New threads start in a worktree. Import the actions once from the project's Actions menu (**From t3.json**):

| Action | Command | When |
| --- | --- | --- |
| Setup | `bun scripts/t3-setup.ts` | New worktree. `bun install`, then copy files matched by [`.worktreeinclude`](../.worktreeinclude) from the main checkout. The agent waits until it exits. |
| Stack | `bun start` | Compose: postgres + server + web. Stops when the thread settles. |
| Mobile | `bun scripts/t3-mobile.ts` | Host Metro. Port is `8081` plus a stable offset of the worktree path, so two threads can both run it. Stops when the thread settles. |
| Precheck | `bun run precheck` | Type-check, lint, mobile catalog check. |
| Test | `bun run test` | Jest. |

## How to run mobile

Host only. App Store Expo Go lags the SDK; this app uses a **development build** (`expo-dev-client`). Same two commands as Expo’s own docs:

```bash
cd packages/mobile
bun run ios              # first time / native changes: compile, install, Metro
bun start                # JS only; `i` opens the app already on the Simulator
bun run ios -- --device  # same, plugged-in iPhone (dev client, needs Metro)
bun run ios:release      # plugged-in iPhone, embedded JS, no Metro
```

`i` never compiles. If you see “No development build is installed,” run `bun run ios` (or `-- --device`) once.

Xcode is optional: Product → Run is Debug (Metro); Product → Profile / `bun run ios:release` is Release (no Metro). Team `R5DTQ834DF` is Personal Team (7-day). `ios.buildReactNativeFromSource` is on so `expo run:ios` can link `expo-dev-launcher` against RN’s prebuilt Core (Xcode GUI often succeeds without that; CLI `xcodebuild` does not). Prebuild also emits an iOS **SceneDelegate** for the UIScene life cycle.

`REACT_NATIVE_PACKAGER_HOSTNAME` belongs in `packages/mobile/.env.local`, not `.env`. Expo treats it as a per-machine key and throws if it is in a committed-style env file.

Do not edit files under `ios/` by hand. Change `app.json` / config plugins and re-run `bunx expo prebuild --clean`.

### EAS (cloud)

The project is already linked (`extra.eas.projectId` in `packages/mobile/app.json`). From that package:

```bash
bunx eas-cli login
bunx eas-cli whoami
bunx eas-cli build --profile development --platform ios
```

`eas.json` has `development` (dev client, internal), `development-simulator`, `preview` (internal, store-like), and `production`. iOS cloud builds that install on a physical device require the paid Apple program. Android preview APKs do not.

### Public repo vs signing data

`appleTeamId`, `bundleIdentifier`, `owner`, and the EAS `projectId` are **identifiers, not secrets**. They already show up in App Store listings, provisioning profiles, and Expo URLs. Fine in a public `app.json`.

Do **not** commit: `.p8`, `.p12`, `.mobileprovision`, `.jks`, `.key`, `EXPO_TOKEN`, App Store Connect API keys. Those are already gitignored. EAS stores certs on Expo's side after you log in.

### Lingui

```bash
cd packages/mobile
bun run i18n:extract    # rewrite src/locales from <Trans> / t`...` macros
bun run i18n:check      # extract + fail if catalogs are stale (also in precheck)
```

Source locale is `en`. `pseudo-en` is a padded/accented QA locale (toggle on the home screen). Metro compiles `.po` files via `@lingui/metro-transformer`; do not commit compiled `messages.js`. After changing `lingui.config.ts`, restart Metro with `-c`.

## Layout

```
packages/mobile      Expo app (host; not in Compose)
packages/web         Vite admin + history (scaffold; Compose bind-mount)
packages/server      Elysia stub (Compose bind-mount)
packages/logging     LogTape configure helper. No `@thymeapp/*` imports.
packages/components  Empty until a primitive is actually RN and web.
packages/types       Empty until a Zod/DTO is imported by two apps.
docker-compose.yaml             Local postgres + server + web (Compose finds this by name)
docker-compose.example.yml      Self-host copy-paste (Postgres + one app image)
Dockerfile               Release: API + web UI
docs/PRODUCT.md          Product vision, user stories, high-level milestones
docs/ARCHITECTURE.md     Core stack, Sync Engine, passive tracking, places/categories
docs/PRIVACY_AND_FEDERATION.md  Security/RLS, roles, managed accounts, sharing, federation
docs/IMPORTS_AND_INSIGHTS.md    Pluggable importers, canonical export, insights/streaks
docs/LOCAL-DB.md         Compose / Postgres 18 / local DB workflow
docs/DEPENDENCIES.md     Deliberate dependency upgrade locks
docs/references          Swarm / Lifecycle recaps
```

Shared `tsconfig.json` and ESLint style live at the repo root. Mobile adds `react-native` conditions; web adds DOM; server adds `types: ["bun"]`. React hook rules apply to mobile/web only.

### Logging

`@thymeapp/logging` is a leaf: ESLint forbids it from importing other `@thymeapp/*` packages. Apps call `createLogger({ name, lowestLevel, consoleStyle })` **once per process** (later calls only `getLogger` for that name). Extra sinks go in the first `createLogger({ sinks })`.

**Unit tests:** do not mock `Logger`. Root `jest.config.cjs` runs every package. `test/setupTests.ts` registers `toHaveLogged` and clears intercepted records after each test — you do not `expect.extend` in test files. Jest sets `JEST_WORKER_ID` (and `NODE_ENV=test`); `createLogger` then skips the real console and extra file/HTTP sinks and keeps records in memory. Assert with `expect().toHaveLogged('...')` (the value passed to `expect` is optional and ignored). `enableLogging()` prints intercepted records for that test or suite when you are debugging a failure. If those worker flags are also set in a production-like process (`NODE_ENV=production` or React Native `__DEV__ === false`), `createLogger` throws — swallowing production logs would hide outages.

- **Mobile:** `__DEV__` → debug. Metro / Xcode console.
- **Web:** `import.meta.env.DEV` → debug. Devtools console.
- **Server:** `LOG_LEVEL`; JSON when `NODE_ENV=production` or `LOG_FORMAT=json`. ANSI pretty otherwise.
- **Mobile:** ANSI in Metro (not Chrome `%c` — RN prints CSS as text).

Do not put location, check-ins, or other per-user RLS data in log fields.

## Decisions that are *not* needed yet

- Paid Apple Developer Program / TestFlight / Play Store submission
- Disk / remote log transports and backend log ingest
- Hosted multi-tenant service infrastructure / billing
- External Post-v1 Activity Overlay providers (Discord, Steam, Battle.net)
