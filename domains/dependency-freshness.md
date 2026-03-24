# D5: Dependency Freshness

> Detects outdated packages, EOL versions, and known deprecations. Does NOT run package managers — uses embedded knowledge and WebSearch for verification.

## What to Check

Read package manifests and compare dependency versions against known current versions and deprecation notices.

## Manifest Files

| Ecosystem | File | Version Location |
|---|---|---|
| Node.js | `package.json` | `dependencies`, `devDependencies` |
| Python | `pyproject.toml`, `requirements.txt` | `[project.dependencies]`, pinned versions |
| Swift | `Package.swift`, `Package.resolved` | `.package(url:, from:)` |
| Rust | `Cargo.toml` | `[dependencies]` |
| Go | `go.mod` | `require` block |
| Ruby | `Gemfile`, `Gemfile.lock` | `gem 'name', '~> X.Y'` |
| Java | `build.gradle`, `pom.xml` | dependency declarations |

## Detection Strategy

1. **Read the manifest file** — extract all dependencies with versions
2. **Flag known-stale packages** — compare against embedded knowledge of major releases
3. **Flag pinned-to-old versions** — exact pins (`=`, no range) on versions >1 year old
4. **Flag deprecated packages** — known deprecations (e.g., `request` npm package, `moment.js`)
5. **If WebSearch available** — verify current versions for top 10 most-outdated deps

## Known Deprecated / Replaced Packages

### Node.js / npm

| Deprecated | Replacement | Since |
|---|---|---|
| `request` | `undici`, `node-fetch`, native `fetch` | 2020 |
| `moment` | `date-fns`, `dayjs`, `Temporal` (stage 3) | 2020 |
| `left-pad` | Built-in `String.padStart` | 2018 |
| `uuid` v3 or below | `uuid` v9+ or `crypto.randomUUID()` | 2023 |
| `node-sass` | `sass` (Dart Sass) | 2022 |
| `@types/react` v17 | `@types/react` v19 | 2024 |
| `express` v4 | `express` v5 (or Hono, Fastify) | 2024 |
| `webpack` (for new projects) | `vite`, `turbopack` | 2023+ |
| `create-react-app` | `vite`, `next`, `remix` | 2023 (deprecated by React team) |

### Python

| Deprecated | Replacement | Since |
|---|---|---|
| `setuptools` + `setup.py` | `pyproject.toml` (PEP 621) | 2023 |
| `pipenv` | `uv`, `poetry`, `pdm` | 2024+ (community shift) |
| `flask` <3.0 | `flask` 3.x or `fastapi` | 2023 |
| `django` <4.2 | `django` 5.x | 2024 (4.2 LTS until April 2026) |

### Swift

| Deprecated | Replacement | Since |
|---|---|---|
| `Alamofire` (for simple requests) | `URLSession` async/await | Swift 5.5+ |
| `SwiftyJSON` | `Codable` | Swift 4+ |
| `SnapKit` (in SwiftUI) | Native SwiftUI layout | SwiftUI 1+ |

## Severity Mapping

| Condition | Severity |
|---|---|
| Dependency with known CVE | **Critical** — Auto-fail |
| Package officially deprecated / archived | **High** |
| 2+ major versions behind current | **High** |
| 1 major version behind | **Medium** |
| Minor/patch versions behind | **Low** |
| Using a package where a built-in alternative exists | **Medium** |

## Notes

- Do NOT run `npm outdated`, `pip list --outdated`, etc. — this skill reads manifests only
- Lock files (`package-lock.json`, `Gemfile.lock`) show resolved versions but don't indicate intent
- Some version pins are intentional (compatibility constraints) — flag but note this possibility
- When WebSearch is available, verify the top 5 most concerning dependencies before reporting
