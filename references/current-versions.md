# Current Versions Reference Table

> **Last updated: 2026-11-12** (Anthropic rows read from claude.dev, "Which Claude model should you build with?", 2026-11-09, and the Fable 5.2 announcement of the same day)
> This is the ONE file to update when refreshing the skill's knowledge. **Before trusting the Anthropic rows, read the live sources:** https://claude.dev/sitemap.xml (the newest post's lastmod) and the "Version history" table at https://code.claude.com/docs/en/model-config (the version at which each alias moved). A row here is stale the day either moves.

---

## AI Models

### Anthropic (Claude)

| Old Reference | Current Model ID | Pricing (Input/Output per M tokens) | Notes |
|---|---|---|---|
| `claude-3-opus-*`, `claude-opus-4-*`, `claude-opus-5` | `claude-opus-5-5` | $4 / $20 | The default: "Our daily driver for complex coding and knowledge work." Default effort `medium`. Fast mode available. |
| `claude-fable-5`, `claude-fable-5-1` | `claude-fable-5-2` | $8 / $40 | "The most ambitious, open-ended technical work." Released 2026-11-09; the `fable` alias resolves to it from Claude Code v2.1.321. |
| `claude-3-5-sonnet-*`, `claude-sonnet-4-*`, `claude-sonnet-5` | `claude-sonnet-5-5` | $2 / $10 | "Fast, capable help with well-scoped tasks." |
| `claude-3-haiku-*`, `claude-3-5-haiku`, `claude-haiku-4-5*` | `claude-haiku-5-5` | $0.10 / $0.50 up to 100K prompt tokens ($0.50 / $2.50 above) | "High-volume, cost-sensitive tasks": classification, routing, extraction, finding files, reading logs. |
| `claude-instant-1.2`, `claude-instant` | Discontinued | — | Migrate to Haiku 5.5. |

### OpenAI (GPT)

| Old Reference | Current Equivalent | Notes |
|---|---|---|
| `gpt-4-turbo`, `gpt-4-0613`, `gpt-4-1106-preview` | `gpt-4o` or `o3` series | Verify current naming at platform.openai.com |
| `gpt-3.5-turbo`, `gpt-3.5-turbo-0125` | `gpt-4o-mini` or remove | Often replaceable with Haiku for cost savings |
| `text-davinci-003`, `text-davinci-002` | Completions API deprecated | Migrate to chat completions |

### Google (Gemini)

| Old Reference | Current Equivalent | Notes |
|---|---|---|
| `gemini-pro`, `gemini-1.0-pro` | `gemini-2.0-flash` or `gemini-2.0-pro` | Verify at ai.google.dev |
| `palm-2`, `text-bison` | Discontinued | Migrate to Gemini 2.0 |

---

## Frameworks & Runtimes

| Framework | Current Stable (March 2026) | Key Modern Patterns |
|---|---|---|
| **Next.js** | 15.x | App Router default. Server Actions stable. `use client` boundaries. `next.config.ts` over `.js`. |
| **React** | 19.x | `use()` hook. React Compiler. No `forwardRef` needed. Server Components default. |
| **Tailwind CSS** | 4.x | CSS-first config (`@theme` directive). No `tailwind.config.js`. `@import "tailwindcss"`. |
| **TypeScript** | 5.5+ | Inferred type predicates. Isolated declarations. `moduleResolution: "bundler"`. |
| **Node.js** | 22 LTS / 23 Current | Native fetch. `--experimental-strip-types`. Permission model. |
| **Python** | 3.12 stable / 3.13 latest | Type parameter syntax (`type X = ...`). Per-interpreter GIL. f-strings everywhere. |
| **Swift** | 6.x | Strict concurrency. `@Observable` (Observation framework). Typed throws. `#Predicate`. |
| **SwiftUI** | iOS 18+ / macOS 15+ | `@Observable` over `ObservableObject`. `@Bindable`. New container views. |
| **Rust** | 2024 edition | `async fn` in traits. `impl Trait` in return position. |
| **Go** | 1.23+ | Range over integers. Unique package. Enhanced HTTP routing patterns. |
| **Ruby/Rails** | Rails 8.x / Ruby 3.3+ | Solid Queue, Solid Cache, Solid Cable (no Redis default). Kamal deploy. |
| **Vue** | 3.5+ | Composition API default. `<script setup>`. Vapor mode (experimental). |
| **Svelte** | 5.x | Runes (`$state`, `$derived`, `$effect`). No more stores. |

---

## Configuration Patterns

| Config | Deprecated Pattern | Current Pattern | Since |
|---|---|---|---|
| **ESLint** | `.eslintrc`, `.eslintrc.json`, `.eslintrc.js` | `eslint.config.js` (flat config) | ESLint 9 |
| **TypeScript** | `moduleResolution: "node"` | `moduleResolution: "bundler"` | TS 5.0+ |
| **Tailwind** | `tailwind.config.js` / `.ts` | CSS-first: `@theme { }` in CSS | Tailwind 4 |
| **Next.js** | `next.config.js` | `next.config.ts` (TypeScript support) | Next.js 15 |
| **Next.js** | `getServerSideProps` / `getStaticProps` | Server Components + Server Actions | Next.js 13+ (App Router) |
| **Prettier** | `.prettierrc` (JSON) | `prettier.config.js` (ESM) | Prettier 3+ |
| **Vite** | `define: { 'process.env': {} }` | `envPrefix` config | Vite 5+ |
| **Docker** | `FROM node:18` / `FROM node:20` | `FROM node:22` (LTS) | Node 22 LTS Oct 2024 |
| **Python** | `setup.py` + `setup.cfg` | `pyproject.toml` (PEP 621) | 2023+ |
| **Cargo** | `edition = "2021"` | `edition = "2024"` | Rust 1.85 |

---

## Claude Code Conventions (March 2026)

| Convention | Status | Notes |
|---|---|---|
| Skills use `SKILL.md` with YAML frontmatter | Required | `name`, `description` minimum. `allowed-tools`, `argument-hint` recommended. |
| `allowed-tools` scoped per skill | Best practice | Don't grant Write/Edit to audit-only skills. |
| `argument-hint` for discoverability | Best practice | Shows usage in skill listings. |
| `user-invocable: true` for user-facing skills | Required | Otherwise skill won't appear in `/` menu. |
| `disable-model-invocation: false` for auto-trigger | Optional | Allows model to invoke skill without explicit `/` command. |
| Subagent model routing via `model: "haiku"` | Best practice | Use cheapest model for scanning tasks. |
| Progressive disclosure | Best practice | Metadata light (~100 tokens), full instructions loaded on demand. |
| Modular skill structure | Best practice | Core SKILL.md + domain files + references for complex skills. |
| Hooks use current format | Required | PreToolUse, PostToolUse, Stop, SessionStart, UserPromptSubmit. |
| `.claude/settings.local.json` for project permissions | Best practice | Scoped allowlists, not blanket permissions. |

---

## Deprecated Coding Patterns

### React / Next.js

| Deprecated | Modern Replacement | Severity |
|---|---|---|
| Class components | Function components | High |
| `defaultProps` on function components | Default parameters | Medium |
| `forwardRef` | Direct ref prop (React 19) | Medium |
| `useEffect` for data fetching | Server Components or `use()` | High |
| `getServerSideProps` / `getStaticProps` | Server Components + Server Actions | High (in App Router projects) |
| `_app.tsx` / `_document.tsx` | `layout.tsx` / `template.tsx` | High (in App Router projects) |
| `next/router` | `next/navigation` | High (in App Router projects) |
| `React.FC` type annotation | Plain function with typed props | Low |

### Swift / SwiftUI

| Deprecated | Modern Replacement | Severity |
|---|---|---|
| `ObservableObject` + `@Published` | `@Observable` (Observation framework) | High |
| `@StateObject` | `@State` with `@Observable` | High |
| `@ObservedObject` | Direct property or `@Bindable` | High |
| `@EnvironmentObject` | `@Environment` | High |
| `.environmentObject()` | `.environment()` | High |
| `DispatchQueue.main.async` | `@MainActor` | High |
| `DispatchQueue.global().async` | `Task { }` or `TaskGroup` | High |
| `NSPredicate` | `#Predicate` | Medium |
| `NSSortDescriptor` | `SortDescriptor` | Medium |
| `NavigationView` | `NavigationStack` / `NavigationSplitView` | High |
| Untyped `throws` | `throws(SpecificError)` | Medium |
| `Combine` pipelines | `async/await` + `AsyncSequence` | Medium |

### Python

| Deprecated | Modern Replacement | Severity |
|---|---|---|
| `os.path` | `pathlib.Path` | Low |
| `%` string formatting | f-strings | Low |
| `.format()` string formatting | f-strings | Low |
| `typing.Optional[X]` | `X \| None` (PEP 604) | Low |
| `typing.List`, `typing.Dict` | `list`, `dict` (PEP 585) | Low |
| `setup.py` | `pyproject.toml` | Medium |
| `unittest` style | `pytest` | Low |

### TypeScript

| Deprecated | Modern Replacement | Severity |
|---|---|---|
| `enum` | `as const` satisfies / union types | Low |
| `namespace` | ES modules | Medium |
| `/// <reference>` | `import` | Medium |
| `any` type | `unknown` + type narrowing | Medium |
