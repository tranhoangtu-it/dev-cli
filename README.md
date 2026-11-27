# dev-cli

[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Commander](https://img.shields.io/badge/Commander.js-12-000000?style=flat-square)](https://github.com/tj/commander.js)
[![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

Developer productivity CLI (`dev`) built with Node.js ESM for project scaffolding (`init`), environment-aware builds (`build`), and multi-platform deployments (`deploy`).

## Features

- **`dev init [name]`** — Scaffold new `node` or `react` templates with optional `--no-git` and `--no-install` flags.
- **`dev build`** — Environment-aware build runner (`development|staging|production`) with `--minify` and `--sourcemap`.
- **`dev deploy`** — Auto-detects deployment targets (`vercel.json`, `netlify.toml`, `fly.toml`, `Dockerfile`, or `package.json` `deploy` script) with `--dry-run` and `--force`.
- **Unit & Integration Test Suite** — Vitest suite under `tests/unit/` and `tests/integration/` with 90%+ coverage thresholds configured in `package.json`.

## Architecture

```mermaid
flowchart LR
  CLI[src/index.js - Commander] --> Init[commands/init.js]
  CLI --> Build[commands/build.js]
  CLI --> Deploy[commands/deploy.js]
  Init --> Log[utils/logger.js]
  Build --> Log
  Deploy --> Log
  Deploy --> Platforms[(Vercel / Netlify / Fly.io / Docker / Custom)]
```

## Installation & Quick Start

```bash
npm install
npm start -- --help
# Or link globally:
npm link
dev --help
```

## Usage

### Initialize a Project

```bash
dev init my-app
dev init my-app --template react --no-git --no-install
```

### Build

```bash
dev build --env production --minify
dev build --env staging --sourcemap
```

### Deploy

```bash
dev deploy --dry-run
dev deploy --env staging --force
```

## Scripts & Testing

| Command | Description |
|---|---|
| `npm start` | Execute CLI entrypoint (`src/index.js`) |
| `npm test` | Run Vitest unit & integration test suites |
| `npm run test:coverage` | Run Vitest with V8 coverage thresholds (90%) |
| `npm run lint` | Run ESLint across `src/**/*.js` |

## License

See [LICENSE](./LICENSE) for details.
