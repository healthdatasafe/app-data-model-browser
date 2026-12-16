# Changelog

## [Unreleased]

### Added

- **Third-party notices and security.txt** (2026-11-27, plan 132 P3): the build writes `THIRD-PARTY-NOTICES.txt`
  (every bundled package with its licence texts; pryv's, which its npm packages do not ship, from `licenses/`), linked
  from the header as "Open-source software in this app"; `public/.well-known/security.txt` as on www.healthdatasafe.org.
- **CI** (2026-10-08): GitHub Actions workflow `.github/workflows/ci.yml` runs `npm ci`, lint, typecheck, test and build on Node 24.x for every pull request and every push to `main`. All five were run on a clean clone with no credentials first; no gate is left out.

### Changed

- **Dependabot highs** (2026-12-16): ws 8.21.3 -> 8.23.3 (GHSA-37g9-w4hg-h9qr, via engine.io-client 6.6.9) and vite 5.4.21 -> 6.4.6 (dev, GHSA-587h-7wmj-h5pm); no source change.
- **hds-forms-js 0.76.0 and hds-lib 2.98.0** (2026-12-01, B-2026-11-30-22): were `#0.33.1` and `#2.53.0`. hds-forms-js
  takes hds-lib (≥ 2.92.0), hds-feminine-cycle-ui (≥ 0.18.0) and pdfjs-dist (^6.4.299) as peers since 0.42.0, so the
  app pins them itself (`#0.21.1`, `6.4.299`), as hds-webapp does. No source change: `ItemSearchPicker` and
  `repeatableLabel` keep their API.
- Lint toolchain: eslint 10 and neostandard 0.14.1, with eslint-plugin-react-hooks 7, eslint-plugin-react-refresh 0.5
  and typescript-eslint 8.74 (dev only, no code change).
- **hds-style 0.5.1** (from 0.2.5, 2026-11-15, plan 121): the app's copy of the `@theme` colour map is replaced by
  `hds-style/css/tailwind-map.css`, which also brings the shared radii (`rounded` 1rem, `rounded-md` 0.75rem,
  `rounded-lg` 1rem; was 0.75rem / Tailwind defaults). Text in Inter (`font-sans` is Inter now), titles stay Inter
  Tight; the body's own Inter rule is dropped (the theme default). Dark primary is lighter, with dark text on it
  (0.5.0, AA).
- **hds-forms-js and hds-lib pinned** (2026-11-15, B-2026-11-15-12, 0.2.2): `#0.33.1` and `#2.53.0` (were unpinned,
  locked at 0.20.0 and 2.8.0; pryv 3.19.0, one copy of each).

### Fixed

- **Contrast, a label and the phone layout** (2026-11-15, B-2026-11-15-2, 0.2.2): the item picker's count badges are
  readable with hds-forms-js 0.33.1 (8.3:1 light, 6.9:1 dark; were 3.9 and 2.9). The app's own `primary-*` overrides
  (22% primary under primary text, 3.6:1 on the selected row) are dropped: hds-style's palette-aware shades give
  9.5:1 light and 11.5:1 dark. The item's language `<select>` has an accessible name and room for its chevron. Below
  the `md` breakpoint the split panes stack (list above detail, no resize handle), so a 390 px phone no longer scrolls
  sideways.

- **A deploy waits until the site serves it** (2026-11-08, B-2026-11-06-12): `scripts/deploy.sh` used to report success once
  the Pages branch was pushed, even when GitHub's own Pages deploy then failed and the previous build kept serving.
  It now runs `scripts/verify-pages.sh` (same helper as hds-webapp), which waits until the site's `version.json`
  names the commit just built, re-runs a failed `pages-build-deployment` run once, and fails (non-zero, with the
  run link) otherwise. `VERIFY_PAGES_TIMEOUT` (default 900 s).
- **Tests and builds no longer fetch a backloop.dev certificate** (2026-10-08, B-2026-10-08-10): the vite plugin is
  loaded only for the dev server (`command === 'serve'`, not under vitest, not `raw`), so CI does not depend on
  reaching backloop.dev.

- **"Show deprecated (N)" counts deprecated items only.** It was `getAll() - getAllActive()`, which
  would have counted the new `type: system` items (hds-lib 2.7.0, data-model 3.13.0) as deprecated.
- **The Items tab renders again** (2026-10-02): the change above dropped `activeCount` / `totalCount`, which
  the item count still used, so the tab threw `activeCount is not defined` once deployed.
- **`npm run typecheck` checks the code.** It ran `tsc --noEmit` on the root `tsconfig.json`, which holds only
  project references and no files, so it checked nothing (how the error above shipped). It now checks
  `tsconfig.app.json` and `tsconfig.node.json`; `src/vite-env.d.ts` adds the Vite client types it needed.

### Changed

- hds-lib 2.8.0 (pryv 3.14.2: API error messages no longer carry the call's params; redirect sign-in hand-off and `auto#` on mobile fixed); hds-forms-js 0.20.0.
- **`backloop.dev` now installs from GitHub instead of npm** (2026-09-07). The service stopped
  being public on 2026-09-04: a certificate authority must revoke any certificate whose private
  key is published, and both did. The two packages also moved into repositories of their own, so
  both are now pinned by tag.

  ```
  backloop.dev             git+https://github.com/perki/backloop.dev-node.git#v5.1.0
  vite-plugin-backloop.dev git+https://github.com/perki/backloop.dev-vite.git#v2.2.0
  ```

  5.1.0 rather than 5.0.0 is deliberate. 5.0.0 fails to start when no secret is configured;
  5.1.0 falls back to a shared self-signed certificate, so local development still works without
  one. That certificate installs once per machine from <https://backloop.dev/public/>, and
  Firefox will not accept it because it ignores the system trust store. To use your own
  certificate instead, point `BACKLOOP_DEV_CERT` and `BACKLOOP_DEV_KEY` at the PEM files.

  **One-time step in every existing checkout.** npm does not replace a package that moved from
  the registry to a git URL: it leaves the old directory on disk while `npm ls` and
  `package-lock.json` both report the new version, so the old code keeps loading.

  ```sh
  rm -rf node_modules/backloop.dev node_modules/vite-plugin-backloop.dev && npm install
  ```


- Removed the browser-monitoring agent. Third-party code running in a patient's
  browser cannot be allow-listed, so it is removed rather than configured
  (HDS plan 88). Detection is now external (synthetic and certificate checks)
  plus the backend signals behind this app; real-user JS error visibility is
  deliberately given up.

## [0.2.1] - 2026-06-10

### Added
- New Relic Browser instrumentation: entity `hds-static-app-data-model-browser`, build-time snippet injection via `newrelicBrowser()` vite plugin. (BUGS B-2026-05-29-2)

## [0.2.0] - 2026-04-28

### Added — deprecated-itemDef awareness (Plan 50 Phase 4)
- **Items tab default listing now hides deprecated items.** A "Show deprecated (N)" checkbox appears below the picker when at least one deprecated item exists; toggling it switches the picker to the full list via the new `ItemSearchPicker.includeDeprecated` prop (introduced in `hds-forms-js` 0.8.1).
- **Item detail pane** shows a `deprecated` badge next to the item key when the selected item has `isDeprecated === true`.
- **Header summary count** uses `getAllActive().length` so the visible count matches the default listing.

Requires `hds-lib` ≥ 0.7.2 and `hds-forms-js` ≥ 0.8.1. Contract documented in `data-model/AGENTS.md § "deprecated: true on items"`.

## [0.1.0] - 2026-04-07

### Added
- Initial React + Vite + Tailwind 4 webapp scaffold (mirrors `hds-webapp` structure).
- `HDSModel` loader at `src/services/hdsLibService.ts` — fetches `model.datasafe.dev/pack.json` via `initHDSModel()`, with `VITE_MODEL_URL` / `VITE_SERVICE_INFO_URL` overrides for local dev.
- **Items tab** — searchable grouped list (via imported `ItemSearchPicker` from `hds-forms-js`) + full item detail pane with language picker, eventTypes, type, repeatable, reminder, devNotes, options, variations, and raw JSON.
- **Streams tab** — collapsible stream tree + items-in-stream listing + cross-tab navigation to open an item from a stream and vice versa.
- `scripts/setup.sh` and `scripts/deploy.sh` (mirrors `hds-lib-js` deploy pattern with main-branch + clean-tree safety checks).
- Vitest setup with first smoke tests for `StreamTree`.
