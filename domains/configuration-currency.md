# D6: Configuration Currency

> Detects deprecated configuration patterns. Outdated configs are silent performance and compatibility killers — they work until they don't.

## What to Check

Scan configuration files for deprecated options, old formats, and missed modern defaults. Reference `references/current-versions.md` for the full table.

## Detection by Config File

### TypeScript (`tsconfig.json`)

| Pattern | Issue | Fix |
|---|---|---|
| `"moduleResolution": "node"` | Old resolution algorithm | Use `"bundler"` (TS 5.0+) |
| `"target": "es5"` or `"es6"` | Unnecessarily old target | Use `"es2022"` or `"esnext"` for modern runtimes |
| `"module": "commonjs"` | In ESM projects | Use `"esnext"` or `"nodenext"` |
| Missing `"strict": true` | Weak type checking | Add strict mode |
| `"jsx": "react"` | Old JSX transform | Use `"react-jsx"` (React 17+) |

### ESLint

| Pattern | Issue | Fix |
|---|---|---|
| `.eslintrc`, `.eslintrc.json`, `.eslintrc.js`, `.eslintrc.yml` | Legacy config format | Migrate to `eslint.config.js` (flat config, ESLint 9+) |
| `extends: [...]` in config | Legacy extends | Use flat config with imports |
| `env: { browser: true }` | Legacy env config | Use `globals` package in flat config |

### Tailwind CSS

| Pattern | Issue | Fix |
|---|---|---|
| `tailwind.config.js` or `.ts` (in Tailwind 4 project) | Old config format | Migrate to CSS-first: `@theme { }` in CSS |
| `postcss.config.js` with `tailwindcss` plugin (Tailwind 4) | Old PostCSS setup | Use `@import "tailwindcss"` in CSS |
| `content: [...]` in config (Tailwind 4) | Automatic content detection | Remove — Tailwind 4 auto-detects |

### Next.js (`next.config.*`)

| Pattern | Issue | Fix |
|---|---|---|
| `next.config.js` | Missing TS support | Use `next.config.ts` (Next.js 15+) |
| `experimental.appDir: true` | No longer experimental | Remove — App Router is default in 15 |
| `swcMinify: true` | Default in Next.js 15 | Remove — unnecessary |
| `images.domains` | Deprecated | Use `images.remotePatterns` |

### Docker

| Pattern | Issue | Fix |
|---|---|---|
| `FROM node:18` or `FROM node:20` | Not current LTS | Use `FROM node:22` (LTS) |
| `FROM python:3.10` or below | Old Python | Use `FROM python:3.12` or `3.13` |
| `FROM ruby:3.1` or below | Old Ruby | Use `FROM ruby:3.3` |

### GitHub Actions (`.github/workflows/`)

| Pattern | Issue | Fix |
|---|---|---|
| `actions/checkout@v3` | Old version | Use `actions/checkout@v4` |
| `actions/setup-node@v3` | Old version | Use `actions/setup-node@v4` |
| `node-version: '18'` | Not current LTS | Use `node-version: '22'` |
| `runs-on: ubuntu-20.04` | EOL | Use `ubuntu-24.04` or `ubuntu-latest` |

### Python (`pyproject.toml`)

| Pattern | Issue | Fix |
|---|---|---|
| `[tool.setuptools]` without `[project]` | Old metadata format | Use PEP 621 `[project]` table |
| `requires-python = ">=3.8"` | Allows EOL Python | Update to `">=3.11"` or `">=3.12"` |

## Severity Mapping

| Condition | Severity |
|---|---|
| Config references EOL runtime (Python 3.8, Node 18 after EOL) | **High** |
| Using deprecated config format that will stop working | **High** |
| Old config format that still works but misses features | **Medium** |
| Minor config optimization opportunity | **Low** |

## Notes

- Config changes can have cascading effects — recommend testing after each change
- Some deprecated configs are kept for backwards compatibility — note if the project has legacy requirements
- GitHub Actions versions should be checked against the actual current versions (use WebSearch if available)
