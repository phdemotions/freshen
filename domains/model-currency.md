# D1: Model Currency

> Detects stale AI model references across the project. A hardcoded model ID that no longer exists will cause runtime failures. A model ID that's two generations old means you're paying more for less.

## What to Check

Scan all files for hardcoded AI model identifiers. Compare against the current model table in `references/current-versions.md`.

## Detection Patterns

Grep for these patterns across all text files (exclude `node_modules/`, `.git/`, `vendor/`, `build/`):

```
claude-3-opus
claude-3-sonnet
claude-3-haiku
claude-3-5-sonnet
claude-3-5-haiku
claude-instant
gpt-4-turbo
gpt-4-0613
gpt-4-1106
gpt-3.5-turbo
gpt-3.5
text-davinci
text-bison
palm-2
gemini-pro
gemini-1.0
gemini-1.5
```

Also check for model references in:
- `.claude/skills/` YAML frontmatter (`model:` field)
- `.claude/settings*.json` files
- Environment variable files (`.env`, `.env.*`)
- API client configuration files
- CI/CD workflow files

## Severity Mapping

| Condition | Severity |
|---|---|
| Model ID that no longer exists (API will reject) | **Critical** — Auto-fail |
| Model 2+ generations behind (e.g., claude-3-sonnet when claude-sonnet-4-6 exists) | **High** |
| Model 1 generation behind but still functional | **Medium** |
| Model reference in comments or documentation only | **Low** |

## Fix Patterns

**Anthropic models:**
```
BEFORE: model: "claude-3-opus-20240229"
AFTER:  model: "claude-opus-4-6"

BEFORE: model: "claude-3-5-sonnet-20241022"
AFTER:  model: "claude-sonnet-4-6"

BEFORE: model: "claude-3-haiku-20240307"
AFTER:  model: "claude-haiku-4-5-20251001"
```

**OpenAI models:**
```
BEFORE: model: "gpt-4-turbo"
AFTER:  model: "gpt-4o"       # Verify current at platform.openai.com

BEFORE: model: "gpt-3.5-turbo"
AFTER:  model: "gpt-4o-mini"  # Or consider replacing with Haiku for cost savings
```

**Google models:**
```
BEFORE: model: "gemini-pro"
AFTER:  model: "gemini-2.0-flash"  # Verify current at ai.google.dev
```

## Notes

- Model references in lock files or generated code should be flagged but not auto-fixed
- Environment variables that set model names should be checked but may be intentionally pinned
- When multiple model references exist, check if cost optimization (D4) applies — some may be intentionally using cheaper models
