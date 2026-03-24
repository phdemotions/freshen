# D7: Claude Code Currency

> Detects stale Claude Code conventions, skill structure issues, hook problems, and settings gaps. Only activates when `.claude/` directory is detected.

## Activation

This domain ONLY runs when the Stack Profile includes `Claude Code: Yes`. Skip entirely otherwise.

## What to Check

### 1. CLAUDE.md Quality

- [ ] Exists at project root
- [ ] Contains current, accurate project description
- [ ] References match actual codebase (file paths exist, features described are real)
- [ ] No stale model references (see D1)
- [ ] Not excessively long (>5000 lines is a smell — should link to sub-docs)
- [ ] Has clear structure (headings, tables, code blocks)
- [ ] References sub-CLAUDE.md files where they exist

**Severity:** Missing CLAUDE.md = **High**. Stale references = **Medium**. Too long = **Low**.

### 2. Skill Structure

Scan `.claude/skills/*/SKILL.md` for:

- [ ] YAML frontmatter present and valid
- [ ] `name:` is kebab-case
- [ ] `description:` is concise and action-oriented
- [ ] `user-invocable: true` for user-facing skills
- [ ] `allowed-tools:` is scoped (not blanket access)
- [ ] `argument-hint:` present for skills with subcommands
- [ ] Skill is not a monolith (>5000 tokens in single file without modular structure)
- [ ] Modular skills use `domains/`, `references/`, or `prompts/` subdirectories

**Severity:** Missing frontmatter = **High**. Over-broad `allowed-tools` = **Medium**. Missing `argument-hint` = **Low**.

### 3. Model Routing in Skills

- [ ] Skills that spawn subagents specify `model:` parameter
- [ ] Scanning/grep tasks use `model: "haiku"`
- [ ] Analysis tasks use `model: "sonnet"` or higher
- [ ] No skills default expensive models for cheap tasks

**Severity:** Opus for scanning = **High** (cost waste). No model specified = **Medium**.

### 4. Hook Configuration

Check `.claude/settings.local.json` and `.claude/settings.json` for:

- [ ] Hooks use current format (PreToolUse, PostToolUse, Stop, SessionStart, UserPromptSubmit)
- [ ] No references to deprecated hook types
- [ ] Hook commands are valid and executable
- [ ] No overly broad hook patterns (e.g., matching all tool calls unnecessarily)

**Severity:** Deprecated hook format = **High**. Overly broad hooks = **Medium**.

### 5. Settings Optimization

Check `.claude/settings.local.json`:

- [ ] `allowed-tools` uses specific patterns (not blanket `Bash(*)`)
- [ ] Permission allowlists match actual usage patterns
- [ ] No hardcoded paths that would break on other machines
- [ ] Model preferences are current (no old model names)

**Severity:** Blanket permissions = **Medium**. Hardcoded paths = **Low**.

### 6. Progressive Disclosure

- [ ] Skill metadata (frontmatter) is under 100 tokens
- [ ] Full skill instructions are under 5K tokens (or modularized)
- [ ] Domain knowledge is in separate reference files, not inline
- [ ] Prompt templates are in separate files for subagent delegation

**Severity:** Monolithic skill >5K tokens = **Medium**. No modularization = **Low**.

### 7. Subagent Configuration

If `.claude/agents/` or agent configurations exist:

- [ ] Agent descriptions are clear and specific
- [ ] Agent types match their purpose
- [ ] Model overrides are appropriate for the task
- [ ] No stale agent configurations referencing removed tools

**Severity:** Stale agent config = **Medium**. Wrong model tier = **Medium**.

## Fix Patterns

```
BEFORE (skill frontmatter):
---
name: my-skill
description: Does stuff
---

AFTER:
---
name: my-skill
description: "Analyzes codebase for X patterns and recommends Y improvements"
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Glob, Grep, TodoWrite
argument-hint: "[full|quick|domain-name]"
---
```

```
BEFORE (agent spawning):
Agent(prompt="Scan all files for X patterns")

AFTER:
Agent(prompt="Scan all files for X patterns", model="haiku")
```

```
BEFORE (settings):
"allowedTools": ["Bash(*)"]

AFTER:
"allowedTools": ["Bash(npm run build)", "Bash(npm test)", "Bash(git *)"]
```

## Notes

- Claude Code conventions evolve fast — use WebSearch to verify current best practices if knowledge date is >3 months old
- Some projects intentionally use broad permissions during active development — note but don't force
- Skill auditing tools exist (e.g., `/audit-skill` from taches-cc-resources) — recommend them for deep skill review
