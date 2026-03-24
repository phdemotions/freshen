# Freshen — Project Modernizer Skill

Claude Code skill that detects staleness across any software project: stale models, deprecated patterns, outdated frameworks, cost optimization opportunities. Enhanced for Claude Code projects.

## Architecture

```
freshen/
├── SKILL.md              # Core persona, routing logic, scoring rubric
├── domains/              # 8 domain files (D1-D8), one per modernization concern
├── prompts/              # 3 subagent prompt templates (scan, analyze, report)
├── references/
│   └── current-versions.md   # Single source of truth for all version data
└── README.md             # Public-facing install + usage docs
```

**Progressive disclosure:** SKILL.md is the entry point. It references `domains/`, `prompts/`, and `references/` on demand — Claude reads only what the detected stack requires.

## Key Design Decisions

- **`references/current-versions.md` is the only file that ages.** All version numbers and deprecated pattern lists live here. Update this one file to keep the entire skill current.
- **Model routing:** Haiku scans (cheap), Sonnet analyzes (smart), parent model decides (authoritative). This is core to the skill's identity — never collapse tiers.
- **Non-destructive by default.** `scan` and `audit` are read-only. `fix` requires per-batch user approval.

## How to Modify

| To... | Edit... |
|-------|---------|
| Update version numbers or deprecations | `references/current-versions.md` |
| Add detection patterns for a domain | `domains/[domain-name].md` |
| Change subagent prompts | `prompts/scan.md`, `prompts/analyze.md`, `prompts/report.md` |
| Add a new domain (D9+) | New file in `domains/`, add row to SKILL.md domain table |
| Change scoring weights or grades | `SKILL.md` scoring section |

## Rules

- **NEVER put version numbers in SKILL.md or domain files.** All versions go in `references/current-versions.md`.
- **Domain files must be self-contained.** Each has: what to check, detection patterns, severity, fix guidance.
- **Keep SKILL.md under 200 lines.** It's the token budget entry point — bloat here costs on every invocation.
- Prompt templates use `{{VARIABLE}}` syntax for substitution.
- The skill declares its knowledge date. If modifying, update the date in both `SKILL.md` and `references/current-versions.md`.
