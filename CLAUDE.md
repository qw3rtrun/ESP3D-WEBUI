# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

ESP3D-WEBUI is the web UI for ESP3D-based firmware (ESP3D, ESP3DLib, grblHAL, ESP3D-TFT). It is a **Preact** SPA built with webpack into a single self-contained `index.html.gz`/`.br` per machine type + firmware combination, meant to be served from the device itself (flash or SD card), so bundle size is a first-class constraint.

Read `docs/README.md` first — it indexes real, actively maintained documentation (`docs/architecture/`, `docs/api/`, `docs/features/`, `docs/guides/`). Treat those files as more authoritative than this one for details; update them together with the code when you change the things they describe.

There is a sibling sub-project, **`embedded/`**, with its own `package.json`, webpack configs and dev/test server — it builds the small embedded firmware-update page (served when the full WebUI isn't present). Same target/subtarget conventions as the root project, but entirely separate tooling; `cd embedded` before running its scripts.

## Commands

Requires Node matching `.nvmrc` (currently `24`, tested with v24.14.0). Run `npm install` once at the repo root.

Dev (starts the webpack dev server on :8088 + a mock firmware server on :8080/:8089 together):
```
npm run dev-printer-marlin
npm run dev-printer-repetier
npm run dev-printer-smoothieware
npm run dev-printer-marlin-embedded
npm run dev-cnc-grbl
npm run dev-cnc-grblhal
npm run dev-sand-grbl
npm run dev                 # defaults to Printer3D/Marlin
npm run menu                # interactive menu for build/dev, remembers last choice
```
Dev scripts forward extra flags, combinable in any order, e.g. `npm run dev-cnc-grblhal secure auth root=www axes=5`: `secure` (HTTPS via Caddy), `auth` (mock login admin/admin), `root=<subdir>` (override HostPath), `noflash`, `nosd`, `axes=<3..6>` (CNC), `rotary=<all|none|letters>` (grblHAL only). Full details: `config/README.md` and `docs/architecture/WEBPACK_AND_SERVER.md`.

Production build (writes `dist/<Target>/<Subtarget>/index.html.gz` + `.br`):
```
npm run printer-marlin
npm run printer-repetier
npm run printer-smoothieware
npm run printer-marlin-embedded
npm run cnc-grbl
npm run cnc-grblhal
npm run sand-grbl
npm run buildprinter   # all printer subtargets
npm run buildcnc       # all cnc subtargets
npm run buildsand
npm run buildall       # everything — this is what CI runs
npm run build          # single build using current TARGET_ENV/SUBTARGET_ENV (defaults Printer3D/Marlin)
npm run analyze        # bundle treemap (ANALYZE=1, no inlining/compression) for Printer3D/Marlin
```

Tests — one offline logic test (preferences import/export round-trip), no browser/e2e suite:
```
npm test                 # alias for test:roundtrip
npm run test:roundtrip   # webpack-bundles test/roundtrip.js then runs it with node
```
There is no lint script and no ESLint config in this repo; `.prettierrc` defines formatting (4-space indent, no semicolons, double quotes) but isn't wired into a script — run `npx prettier --write <files>` by hand if asked to format.

CI (`.github/workflows/build-ci.yml`) on push/PR to `3.X` just runs `npm install` then `npm run buildall` — it does not run tests or any linter. Treat "the build passes" and "tests pass" as separate concerns.

Other scripts: `npm run package` (minify+gzip a single HTML, e.g. an extension — `target=<path>`), `npm run template` (build template files), `npm run buildlangpack` / `buildlangpack:all` (build language packs into `languages/`), `npm run list-languages`, `npm run fill-missing-keys` / `fill-missing-root`, `npm run report-untranslated` / `translate-from-report`, `npm run check` (compare a language pack to its reference template).

## Architecture

### Target/subtarget selection drives the whole build

Everything is parameterized by two env vars, `TARGET_ENV` (machine family: `Printer3D`, `CNC`, `SandTable`) and `SUBTARGET_ENV` (firmware: `Marlin`, `Marlin-embedded`, `Repetier`, `Smoothieware`, `GRBL`, `grblHAL`), set by the npm scripts via `cross-env`. Webpack resolves two aliases from them:
- `TargetDir` → `src/targets/<TARGET_ENV>`
- `SubTargetDir` → `src/targets/<TARGET_ENV>/<SUBTARGET_ENV>`

`src/index.js` is the single entry point for every build and imports from `TargetDir`/`SubTargetDir`, so only the selected machine/firmware code ends up in the bundle — there's no runtime target switch. When adding target-specific UI, controls, styles or translations, they live under `src/targets/<Target>/` or `src/targets/<Target>/<Subtarget>/` (each has its own `Controls/`, `style/`, `translations/`, and a `preferences.json`).

**Project rule: no lazy loading / no code splitting** (extensions are the one exception, loaded separately at runtime). Everything else stays in the single main bundle — see `docs/architecture/FEATURES_AND_BUNDLE.md` before introducing a dynamic import or a new chunk.

### Preact context tree

Documented and kept in sync in `docs/architecture/DATA_STRUCTURE.md`. The provider nesting in `src/components/App/index.js` is: `Datas > Target > Router > Ui > HttpQueue > Settings > Ws`, with `ContainerHelper` (modals + toasts) and `ElementsCache` inside. Translations are **not** a context — they come from `src/components/Translations` (`T()`, `currentLanguage`, `setCurrentLanguage`). When you touch context shape, update that doc in the same change.

### Preferences

User preferences round-trip to a `preferences.json` saved on the device (flash or SD). In the bundle, `preferences.json` under `src/targets/**` goes through `config/shrink-preferences-loader.js`, which shortens keys (e.g. `id`→`i`) to save bytes; `src/components/Helpers/preferencesKeys.js` expands them back at runtime. The import/export logic (`src/tabs/interface/importHelper.js`, `exportHelper.js`) is what `test/roundtrip.js` exercises — if you change preferences shape, run `npm run test:roundtrip` and update the test's stubs (`test/stub-targets.js`) if needed. Format reference: `docs/api/preferences.md`.

### Build pipeline (dev vs prod)

- **Dev** (`config/webpack.dev.js`): webpack-dev-server on :8088, proxies everything to the mock firmware server on :8080 (and WS on :8089), source maps, no minification.
- **Prod** (`config/webpack.prod.js`): minifies, runs PurgeCSS, inlines JS+CSS into one `index.html` (no separate chunks), then compresses twice — Zopfli gzip (`.gz`) and Brotli (`.br`) — into `dist/<Target>/<Subtarget>/`.

Full flow diagrams: `docs/architecture/WEBPACK_AND_SERVER.md`.

### Test server (firmware simulator)

`config/server.js` (Express, port 8080 + WS port 8089) simulates an ESP3D-backed firmware's HTTP/WS API so the UI can be developed without real hardware. It loads `config/targets/<Target>/<Subtarget>/index.js`, which implements `commandsQuery`, `configURI`, etc. for that firmware's command set, and serves files from `server/<Target>/<Subtarget>/{Flash,SD}`. Each firmware's mock behavior (and its `webRoot`, e.g. grblHAL's `/www`) lives in its own `config/targets/.../index.js` — when adding support for a new firmware command in dev, that's the file to edit, not the UI.

### HostPath / `/files` vs `/sdfiles` conventions

Non-obvious and easy to get wrong: whether file operations (Files panel, theme/language/extension scanning, preferences upload) target `/files` or `/sdfiles`, and how paths get the `/sd` prefix, depends on `FlashFileSystem` and where `HostPath` points. This is fully specified, with worked examples per configuration, in `docs/architecture/hostpath_files_api.md` — read it before changing anything in `src/targets/*/FLASH-source.js`, `*/*/DIRECTSD-source.js`, or the pack scanners (`src/components/Controls/ScanPacksList.js`, `ScanExtensions.js`).

### Extensions

Third-party panels are discovered by scanning `<HostPath>extensions` (fallback `<HostPath>`) for files/dirs named `esp3dext-*`, reading an embedded-or-sidecar JSON manifest, and filtering by `supportedVersion` (against `webUIVersion` in `src/targets/index.js`) and `targetSystem`. Implementation notes: `docs/architecture/EXTENSIONS_MANIFEST.md`; manifest format and samples: `extensions_samples/`.

### Translations / language packs

Translation keys are referenced by id (e.g. `S237`) through `T()`. Packs are built/maintained with the `buildlangpack*`, `list-languages`, `fill-missing-*`, `report-untranslated`, `translate-from-report` and `check` scripts (`config/*.js`), output under `languages/`. Format reference: `docs/api/languagepack.md`.
