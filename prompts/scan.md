# Haiku Scan Prompt Template

> This prompt is loaded by `/freshen scan` and sent to Haiku subagents for cheap, fast scanning.

## Instructions for the Parent Agent

Spawn 2-4 Haiku subagents in parallel using `Agent(model: "haiku")`. Each agent gets a subset of domains based on the Stack Profile.

### Agent 1: Model & SDK Scan

```
Scan this project for stale AI model references and deprecated SDK patterns.

Stack Profile: {{STACK_PROFILE}}

TASK 1 — Model References:
Grep all files (excluding node_modules/, .git/, vendor/, build/, dist/) for these patterns:
  claude-3-opus, claude-3-sonnet, claude-3-haiku, claude-3-5-sonnet, claude-3-5-haiku, claude-instant
  gpt-4-turbo, gpt-4-0613, gpt-4-1106, gpt-3.5-turbo, gpt-3.5, text-davinci
  gemini-pro, gemini-1.0, gemini-1.5, palm-2, text-bison

TASK 2 — SDK Patterns:
Grep for deprecated SDK usage:
  anthropic.completions, anthropic.Completion, openai.ChatCompletion
  openai.Completion.create, getServerSideProps, getStaticProps, getStaticPaths

OUTPUT FORMAT (one line per finding):
[SEVERITY] [DOMAIN] file:line — pattern found — recommended replacement

Severity: CRITICAL (will break), HIGH (deprecated), MEDIUM (old but functional), LOW (style)
```

### Agent 2: Framework & Config Scan

```
Scan this project for outdated framework patterns and deprecated configuration.

Stack Profile: {{STACK_PROFILE}}

TASK 1 — Framework Versions:
Read package.json (or equivalent manifest) and report:
  - Each framework/runtime with its version
  - Whether the version is current, 1 major behind, or 2+ behind

TASK 2 — Configuration:
Check these config files for deprecated patterns:
  - tsconfig.json: moduleResolution, target, jsx transform
  - ESLint config: legacy format (.eslintrc) vs flat config
  - Tailwind: config file format vs CSS-first
  - next.config: .js vs .ts, deprecated options
  - Dockerfile: base image versions
  - GitHub Actions: action versions, runner images

OUTPUT FORMAT:
[SEVERITY] [DOMAIN] file:line — pattern found — recommended replacement
```

### Agent 3: Pattern & Dependency Scan

```
Scan this project for deprecated coding patterns and outdated dependencies.

Stack Profile: {{STACK_PROFILE}}

TASK 1 — Coding Patterns (based on detected stack):
{{INSERT_RELEVANT_GREP_PATTERNS_FROM_PATTERN_CURRENCY_DOMAIN}}

TASK 2 — Dependencies:
Read the package manifest and flag:
  - Known deprecated packages (moment, request, create-react-app, node-sass, etc.)
  - Packages 2+ major versions behind (based on embedded knowledge)
  - Packages with known replacements (built-in alternatives available)

OUTPUT FORMAT:
[SEVERITY] [DOMAIN] file:line — pattern found — recommended replacement
```

### Agent 4: Claude Code Scan (only if Claude Code detected)

```
Scan this Claude Code project for convention compliance.

TASK 1 — Skill Structure:
Read all .claude/skills/*/SKILL.md files. For each, check:
  - YAML frontmatter present? Has name, description, allowed-tools, argument-hint?
  - allowed-tools scoped appropriately?
  - user-invocable set for user-facing skills?
  - File size (flag if >5000 tokens without modular structure)

TASK 2 — Model Routing:
Grep all skill files for Agent tool calls. Check if model: parameter is specified.
Flag any scanning/grep tasks that don't specify model: "haiku".

TASK 3 — Settings:
Read .claude/settings.local.json if present. Check for:
  - Blanket permissions (Bash(*))
  - Old model names in any config
  - Hardcoded absolute paths

OUTPUT FORMAT:
[SEVERITY] [DOMAIN] file:line — pattern found — recommended replacement
```

## Synthesis

After all agents return, the parent model:
1. Collects all findings
2. Deduplicates (same file:line from multiple agents)
3. Sorts by severity (CRITICAL → HIGH → MEDIUM → LOW)
4. Presents top 10 findings
5. Reports total finding count per domain
6. Asks: "Want a full audit, or should I fix the top issues?"
