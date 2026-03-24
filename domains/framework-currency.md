# D3: Framework Currency

> Detects outdated framework versions and patterns. This is usually the largest modernization surface — frameworks evolve fast and old patterns accumulate silently.

## What to Check

Compare detected framework versions against current stable releases. Scan for framework-specific deprecated patterns. Reference `references/current-versions.md` for the full version table.

## Detection by Stack

### Next.js

**Version check:** Read `package.json` → `dependencies.next` or `devDependencies.next`.

| Version | Status (March 2026) | Action |
|---|---|---|
| 15.x | Current stable | Check for latest minor |
| 14.x | Previous major | Plan upgrade — Server Actions stable in 15 |
| 13.x | Two behind | Upgrade priority — missing key features |
| 12.x or below | End of active support | **Critical** — upgrade urgently |

**Pattern checks:**
- Pages Router files (`pages/`) in an App Router project (`app/`) — **High**
- `getServerSideProps` / `getStaticProps` / `getStaticPaths` — **High** in App Router projects
- `next.config.js` instead of `next.config.ts` — **Medium**
- `_app.tsx` / `_document.tsx` — **High** in App Router projects
- Missing `'use client'` on components using hooks — **Medium**

### React

**Version check:** `package.json` → `dependencies.react`.

| Version | Status | Action |
|---|---|---|
| 19.x | Current | Check for `forwardRef` removal opportunities |
| 18.x | Previous | Plan upgrade — missing `use()`, React Compiler |
| 17.x or below | Old | **High** — significant features missing |

**Pattern checks:**
- `React.forwardRef` — unnecessary in React 19 — **Medium**
- `React.FC` type annotation — prefer plain functions — **Low**
- `useEffect` for data fetching — prefer Server Components or `use()` — **High**

### Tailwind CSS

**Version check:** `package.json` → `devDependencies.tailwindcss`.

| Version | Status | Action |
|---|---|---|
| 4.x | Current | Check for CSS-first config |
| 3.x | Previous major | Plan migration to CSS-first config |
| 2.x or below | Old | **High** — missing modern features |

**Pattern checks:**
- `tailwind.config.js` or `.ts` file in a v4 project — **High** (should use CSS-first `@theme`)
- `@apply` overuse (>20 instances) — **Low** (style preference, but v4 discourages)
- PostCSS config with tailwind plugin (v4 uses `@import "tailwindcss"`) — **Medium**

### Swift / SwiftUI

**Version check:** `Package.swift` → `swift-tools-version`, Xcode project settings.

| Version | Status | Action |
|---|---|---|
| 6.x | Current | Check for strict concurrency adoption |
| 5.9-5.10 | Previous | Plan upgrade — missing typed throws, @Observable improvements |
| 5.8 or below | Old | **High** — missing Observation framework entirely |

**Pattern checks:** See `references/current-versions.md` → Swift/SwiftUI deprecated patterns table.

### Python

**Version check:** `pyproject.toml` → `requires-python`, `.python-version`, `Dockerfile` base image.

| Version | Status | Action |
|---|---|---|
| 3.12+ | Current | Good |
| 3.11 | Previous | Plan upgrade — missing type parameter syntax |
| 3.10 or below | Old | **Medium** — missing match statements, modern typing |
| 3.8 or below | EOL | **Critical** — security risk |

### TypeScript

**Version check:** `package.json` → `devDependencies.typescript`.

| Version | Status | Action |
|---|---|---|
| 5.5+ | Current | Good |
| 5.0-5.4 | Recent | Minor upgrade — missing inferred type predicates |
| 4.x | Previous major | **High** — missing satisfies, decorators, module resolution improvements |

## Severity Mapping

| Condition | Severity |
|---|---|
| Framework EOL / no security patches | **Critical** — Auto-fail |
| 2+ major versions behind | **High** |
| 1 major version behind | **Medium** |
| Minor version behind | **Low** |
| Using deprecated framework patterns | **High** (breaking) or **Medium** (cosmetic) |

## Notes

- Framework upgrades often have migration guides — reference them in fix recommendations
- Don't recommend upgrading to release candidates or canary versions unless the user asks
- When multiple frameworks are detected, prioritize by impact (backend framework > styling > tooling)
