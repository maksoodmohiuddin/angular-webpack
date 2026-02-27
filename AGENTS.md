# AGENTS.md

## Cursor Cloud specific instructions

### Overview
Angular 4 SPA built with Webpack 2, TypeScript 2.x, and SCSS. Single `package.json` at root, no backend services. Dev server on port 8080.

### Node version
This project requires **Node 14** (`nvm use 14`) due to `node-sass` 4.x native binary compatibility. Node 16+ will fail to install `node-sass`.

### Commands
- **Dev server**: `npm start` (webpack-dev-server on http://localhost:8080)
- **Lint**: `npm run lint` (TSLint)
- **Unit tests**: `CHROME_BIN=$(which google-chrome) npm_lifecycle_event=test npx karma start --browsers ChromeHeadless --single-run` (Karma + Jasmine, 4 specs)
- **Production build**: `npm run build` — **known to fail** due to `--bail` flag combined with `@types/lodash` type errors (transitive dep too new for TS 2.x). Not an environment issue.

### Gotchas
- The `postinstall` script runs `webdriver-manager update` (Selenium/ChromeDriver downloads). If offline, `npm install` may stall or fail on this step.
- Karma tests must run with `npm_lifecycle_event=test` so webpack selects the correct config (no `CommonsChunkPlugin`, no entry points). Running `npx karma start` directly causes "webpackJsonp is not defined" errors.
- TypeScript type-check errors from `@types/lodash` and `@types/jasmine` in `node_modules/` are expected (newer type defs incompatible with TS 2.x). They do not affect runtime compilation in dev mode.
- Use `ChromeHeadless` browser for Karma tests in headless environments; set `CHROME_BIN` env var to the Chrome binary path.
