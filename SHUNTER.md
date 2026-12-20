# `Hono` CI converted to Shunter

This repository is a showcase fork of [`honojs/hono`](https://github.com/honojs/hono) demonstrating how a TypeScript/Node.js web framework's checks, cross-platform build, Vitest + JUnit test suite, and live HTTP server smoke test run identically **locally** (with breakpoints and variable inspection in [Shunter](https://getshunter.github.io/)) and **in GitHub Actions** using [`getshunter/shunter-action@v1`](https://github.com/getshunter/shunter-action).

## Before vs. After

- **Before:** [`ci.yml`](.github/workflows-upstream/ci.yml) chained `tsc -p tsconfig.spec.json && vp test --run` and relied on `rm -rf dist` in `package.json`, which fails on Windows `cmd.exe` (moved to `.github/workflows-upstream/` so only Shunter CI runs in this fork).
- **After:**
  - One cross-platform Flowbook: [`hono.flowbook`](hono.flowbook)
    - **`main`** (CI entry point): `setup` (reads `version` from `package.json` with `read-data-value` + `pnpm install --frozen-lockfile`) → `checks` (`vp check`, `tsc -p tsconfig.spec.json`, and `editorconfig-checker` with `ContinueAndFail`) → `build` (native `delete-directory` for `dist` + `vp pack` + `publint`) → `test` (Vitest with JUnit XML reporting) → `smoke-test` (`try`/`finally` launching a detached Node HTTP server using `dist/index.js`, polling `/health` with `wait-for-endpoint`, verifying JSON with `http-request` + `read-data-value`, and shutting down in `finally`).
    - **`check-dev-env`** (_Local Development_): Verifies Node.js, `pnpm`, and `package.json`.
  - One thin GitHub Actions wrapper: [`.github/workflows/shunter-ci.yml`](.github/workflows/shunter-ci.yml) running across `ubuntu-24.04` and `windows-2022`.

## Debug this CI build locally in Shunter

1. Install [Shunter](https://getshunter.github.io/download/) (Windows x64 or Linux x64), Node.js, and `pnpm` (or pass `--var Pnpm="corepack pnpm"`).
2. Clone this repository and open `hono.flowbook` in Shunter.
3. Run **Local Development → Check local dev environment** (`check-dev-env`), then press **`F10`** on `main` to step through `setup`, `checks`, `build`, `test`, and the live HTTP `smoke-test`.

Or run headlessly with `shunt`:

```sh
shunt run hono.flowbook --html-log .shunter/report.html
```
