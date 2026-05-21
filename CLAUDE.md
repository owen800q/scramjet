# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Scramjet is an interception-based web proxy. The end product is a service worker plus injected client runtime that loads in the user's browser, intercepts every request/script/HTML/CSS of a proxied site, rewrites them, and routes traffic out through a Wisp/Bare transport. Two halves carry the load:

- **`packages/core`** — the rewriter (Rust → WASM, built with `oxc`) and the TypeScript runtime that runs inside the proxied page (intercepts DOM/BOM APIs, `fetch`, workers, postMessage, etc.).
- **`packages/controller`** — the service-worker + page-inject API that an embedder uses to set up Scramjet on their site. It talks to `core` via globals and to its own SW via `@mercuryworkshop/rpc`.

The other workspace packages (`bootstrap`, `demo`, `runway`, `rpc`, `create-proxy-app`) are tooling around those two.

## Repo layout

This is a **pnpm workspace** (`pnpm-workspace.yaml`). Use `pnpm`, not `npm`/`yarn` — there's a `preinstall: npx only-allow pnpm`. Catalog versions (`@mercuryworkshop/wisp-js`, `proxy-transports`, transports, `htmlparser2`) live in `pnpm-workspace.yaml`.

The top-level `package.json` is a thin shell; the real build is driven from the repo root via `rspack.config.ts` + `devserver.ts`, but each package has its own scripts (notably `packages/core` owns `build`, `rewriter:build`, `lint`, `test`).

```
packages/
  core/        # @mercuryworkshop/scramjet — runtime + rewriter
    rewriter/  # Rust workspace (transform, js, native, wasm)
    src/
      client/  # In-page runtime: hooks into DOM/Window/Worker/etc.
      shared/  # Code shared between client and SW — includes rewriters/
      fetch/   # Fetch interception / body / headers
    tests/ci/  # ava package-validation tests
    tools/eslint/  # custom scramjet-specific ESLint plugins
  controller/  # @mercuryworkshop/scramjet-controller — embedder API + SW
  bootstrap/   # Node bootstrap for serving Scramjet
  demo/        # Vite-served demo (packages/demo/vite.config.ts)
  runway/      # Playwright-based proxy integration test runner
  rpc/         # Tiny postMessage RPC helper used by controller
  create-proxy-app/  # Template scaffolder
devserver.ts   # `pnpm dev` entry — boots Wisp + Vite demo + rspack watch
devlib.ts      # banner + rspack watch helpers used by devserver
rspack.config.ts  # All build outputs (iife/module × bundled/unbundled wasm, etc.)
```

## Commands

### Initial setup

```sh
pnpm i
# Build the Rust→WASM rewriter (writes packages/core/dist/scramjet.wasm)
pnpm --filter @mercuryworkshop/scramjet rewriter:build
# Or from the package dir:  cd packages/core && pnpm rewriter:build
```

Rewriter requires `cargo` (nightly toolchain — see `packages/core/rewriter/rust-toolchain.toml`), `wasm-bindgen` **exactly 0.2.105**, `wasm-opt` (Binaryen), and the `r58Playz/wasm-snip` fork. `codespace-basic-setup.sh` installs them on Linux.

The build script (`packages/core/rewriter/wasm/build.sh`) hashes the rewriter sources into `out/.build-hash` and skips rebuild if unchanged. Pass `RELEASE=1` for the optimized build (used by `prepack`); the dev default builds without `wasm-opt` and with the `debug` cargo feature.

### Dev loop

```sh
pnpm dev
```

Starts: Wisp server on `:4142`, Vite demo on `:4141`, and rspack watch building all output bundles from `rspack.config.ts`. Files outside `packages/core/rewriter/` rebuild automatically; rewriter changes require re-running `rewriter:build`.

Override ports / WISP URL via `DEMO_PORT`, `WISP_PORT`, `VITE_WISP_URL`. `DEBUG=1` enables `RsdoctorRspackPlugin`.

### Build / lint / format

```sh
# Production build (run from packages/core)
pnpm build              # = rspack build --mode production at repo root
pnpm prepack            # RELEASE=1 rewriter:build + build (the npm publish path)

pnpm lint               # in packages/core: ESLint over src/
pnpm lint:fix
pnpm lint:workflows     # actionlint on .github/workflows/*.yml
pnpm lint:all           # both

# Prettier (top-level config; pre-commit hook installed by rspack.config.ts auto-runs `pnpm format`)
pnpm --filter @mercuryworkshop/scramjet format
```

### Tests

There are three independent test suites:

```sh
# 1) Package-structure validation (ava). Run after `pnpm prepack`.
cd packages/core && pnpm test:package
#    ↳ ava tests/ci/packageValidation.js

# 2) Rewriter unit tests (Rust)
cd packages/core/rewriter/native && cargo test

# 3) Runway: end-to-end proxy tests in a real browser (Playwright + Chromium)
cd packages/runway
pnpm test                          # all tests, scramjet + bare comparison
pnpm test -- <substring>           # filter by test name
pnpm test -- --parallel 4          # parallel workers (also RUNWAY_PARALLEL=4)
HEADED=1 pnpm test:headed          # open the browser
OMIT_WPT=1 pnpm test               # skip WPT tests (CI uses this)
RUNWAY_FAST=1 pnpm test            # reuse harness, skip bare-comparison
RUNWAY_UPDATE_FAILING=1 pnpm test  # rewrite packages/runway/failing_tests.json
SCRAMJET_COVERAGE=1 pnpm test:coverage
pnpm inspect                        # interactive runway inspector
```

Runway needs the **built** scramjet/controller artifacts (`packages/core/dist`, `packages/controller/dist`) to be present — CI downloads them from the `build` job; locally, run `pnpm build` first. Expected-failure list is `packages/runway/failing_tests.json`; an unexpected failure is a CI break, but a previously-failing test that now passes also breaks CI (use `RUNWAY_UPDATE_FAILING=1` to refresh).

A test is one of: `start/stop` server test (the harness drives the iframe), `playwrightFn` (controls the browser directly), or `directFn` (runs in-process, no browser). See `packages/runway/src/testcommon.ts` for the `Test` shape and `packages/runway/src/tests/sanity.ts` for a minimal example.

## Architecture you have to internalize before changing things

### Build outputs (rspack.config.ts)

A single `rspack` run produces eight configs. The combinatorics matter:

| Config | File | Loader format | WASM |
|---|---|---|---|
| `scramjet-iife` | `dist/scramjet.js` | IIFE, assigns `self.$scramjet` | external (fetched separately) |
| `scramjet-iife-bundled` | `dist/scramjet_bundled.js` | IIFE | inlined as base64 |
| `scramjet-esmodule` | `dist/scramjet.mjs` | ESM | external |
| `scramjet-esmodule-bundled` | `dist/scramjet_bundled.mjs` | ESM | inlined |
| `scramjet-bootstrap` | `packages/bootstrap/dist/bootstrap-{server,client}.js` | ESM, node target | — |
| `scramjet-bootstrap-static` | `packages/bootstrap/dist/bootstrap-static.js` | IIFE | — |
| `scramjet-controller` | `packages/controller/dist/controller.{api,inject,sw}.js` | IIFE, `$scramjetController` | — |
| `typeGenConfig` | `packages/core/dist/types/` | n/a, just runs `tsc` | — |

`REWRITERWASM` define swaps between "load wasm at runtime" and "use embedded base64". `VERSION`, `COMMITHASH`, `BUILDDATE` are also defined at build time.

Path aliases (set in both rspack and the per-package tsconfigs): `@` → `packages/core/src`, `@client` → `packages/core/src/client`, `@rewriters` → `packages/core/src/shared/rewriters`.

The `target` for core is `webworker`, not `web` — the same bundle runs in window, dedicated worker, shared worker, and service worker contexts. `src/client/entry.ts` distinguishes them with `iswindow`/`isworker`/`issw`/`isdedicated`/`isshared`.

### The two halves of `core`

1. **Rewriter (Rust → WASM, `packages/core/rewriter/`)**. A cargo workspace with four crates: `transform` (generic span-based rewrite engine), `js` (the actual JS rewrites built on `oxc`), `wasm` (wasm-bindgen entry that JS consumes), `native` (CLI + cargo-test harness — this is where rewriter tests live and where CI runs `cargo test`). The wasm is compiled with custom nightly flags (`-Z build-std`, location-detail/fmt-debug off) and shrunk via `wasm-snip` (a huge list of `oxc` TS-parser symbols that are dead code for our use). On RELEASE builds it's run through `wasm-opt -O4/-Oz` cycles.

2. **TS runtime (`packages/core/src/`)**.
   - `client/` runs **inside** the proxied page. `client.ts` (`ScramjetClient`) is the central class that hooks DOM/Window/Worker globals. `client/dom/` patches per-API surfaces (document, element, history, cookie, css, fontface, storage, …). `client/shared/` patches non-DOM shared APIs (eval, Function, postMessage, indexedDB, blob, realm, worker, antiantidebugger, …). `client/worker/` is worker-only patches.
   - `shared/` is **shared between client and the controller's SW**: `rewriters/` (JS/HTML/CSS/URL/worker/wasm — the URL-rewriting and asset-rewriting layer that the SW calls on every response), `cookie.ts` (cookie jar), `headers.ts`, `htmlRules.ts` (which HTML attributes need URL rewriting), `mime.ts`, `snapshot.ts` (see below).
   - `fetch/` is the SW-side fetch handler (parses requests, applies header rewrites, decodes responses, returns rewritten body).
   - `index.ts` re-exports everything and defines `defaultConfig` / `defaultConfigDev` (these are the **only** place the wrapfn/wrappropertyfn names, scramjet flags, etc. live).

### Critical invariant: `snapshot.ts` and the custom ESLint rules

The runtime runs inside hostile JS that may have monkey-patched `Array.prototype`, `Object.defineProperty`, etc. before we load. To stay correct:

- **All native references that the runtime uses must be captured at load time in `packages/core/src/shared/snapshot.ts`** (e.g. `String`, `Object_defineProperty`, `Reflect_apply`, `_URL`, `_RegExp`, …). Import from there, don't use the global.
- The `scramjet-core/no-globals` rule (`packages/core/tools/eslint/no-globals-plugin.mjs`) enforces this — it's an error to reference an unallowed global directly. The allowlist is in `eslint.config.mjs`: `BUILDDATE`, `COMMITHASH`, `VERSION`, `dbg`, `setTimeout`. Only `src/shared/snapshot.ts` is exempt.
- `scramjet-core/no-instanceof` is an error in `src/` — `instanceof` checks `Symbol.hasInstance` on the right side, which is attacker-reachable. Use brand checks instead.
- `scramjet-core/no-poisoned-ctx-value` (warn) on `src/client/**` — flags member access/calls on `ctx.this`/`ctx.args`/`ctx.get()` inside Proxy apply/construct handlers (those values come from untrusted code).

When you add to `src/client/` and reach for a global, ask first whether snapshot already has it, and if not, add it there.

### Flags & config

Config lives in `defaultConfig` in `packages/core/src/index.ts`:

- `globals` are the magic identifier names the rewriter emits (`$scramjet$wrap`, `$scramjet$prop`, etc.). The runtime installs functions of these names on the page.
- `flags` are build/runtime feature toggles (`destructureRewrites`, `captureErrors`, `sourcemaps`, `encapsulateWorkers`, …). `siteFlags` lets per-origin regexes override flags — `flagEnabled()` in `shared/index.ts` resolves them. New flags must be added to `ScramjetFlags` in `packages/core/src/types.ts`.
- `maskedfiles` is the list of synthetic paths the controller serves (`inject.js`, `scramjet.wasm.js`).

### Controller ↔ core integration

`packages/controller/src/`:
- `index.ts` — public API class (`ScramjetController`) that an embedder calls. Declares `$scramjet` as `ScramjetGlobal`. Owns the `Config` (prefix `/~/sj/`, paths to scramjet/inject/wasm). Manages persisted cookie state in IndexedDB (`__scramjet_controller`) and cross-tab sync via `BroadcastChannel`.
- `sw.ts` — the service worker. Imports `@mercuryworkshop/scramjet` (the entire core), holds per-client `ScramjetContext`, and uses `RpcHelper` over `MessagePort` to talk to inject.
- `inject.ts` — injected into every proxied page; bridges page-side `ScramjetClient` to the SW's transport via `RpcHelper`.
- `cache.ts` — `HttpCachePlugin`.

The `@mercuryworkshop/rpc` package (`packages/rpc/index.ts`) is the bidirectional postMessage RPC used between inject ↔ SW and SW ↔ transport.

### Devserver

`devserver.ts` is a thin orchestrator: Wisp server (HTTP upgrade), Vite (for `packages/demo`), rspack watch (everything else). `devlib.ts` has the ANSI banner + chafa image render + the rspack watch wrapper that collapses repeated "Compiled successfully" lines. `warnOnUrlEscape` is a Vite middleware that flags any request under `/~/sj/` reaching Vite — meaning the SW didn't intercept it (a regression signal).

`rspack.config.ts` installs a `.git/hooks/pre-commit` that runs `pnpm format` unless `CI=1`.

## Conventions worth knowing

- **Strings are double-quoted** (ESLint `quotes: ["error", "double"]`). Prettier handles the rest.
- **No `var`** (error), prefer `const` (warn). `@typescript-eslint/no-unused-vars` allows `_`-prefixed.
- TypeScript uses `module: "nodenext"`, `target: "ES2022"`. Imports use `.ts` extensions where needed (`allowImportingTsExtensions`). Each package has its own `tsconfig.json` plus a `tsconfig.types.json` used by `TypeScriptDeclarationsPlugin` (in `rspack.config.ts`) to emit `.d.ts`.
- Don't touch `packages/core/dist/scramjet.wasm` directly; it's regenerated by `rewriter:build`. The build script's hash check means stale `.wasm` after a Rust change is a likely cause of weird bugs — re-run `rewriter:build`.
- Commit prefixes follow `[scramjet/<package>] <message>` (see `git log`).
