# D4: Cost Optimization

> Detects model usage that could be right-sized for cost savings. Using Opus for file scanning is like hiring a surgeon to take your temperature.

## What to Check

Scan for AI model specifications in code, configuration, and Claude Code skills. Identify where cheaper models would produce equivalent results.

## The Model Tier Principle

| Tier | Model | Cost (Input/Output) | Right For |
|---|---|---|---|
| **Scanner** | Haiku (`claude-haiku-4-5-20251001`) | $1 / $5 per M | File reading, pattern matching, classification, routing, summarization |
| **Worker** | Sonnet (`claude-sonnet-4-6`) | $3 / $15 per M | Code generation, analysis, recommendations, moderate reasoning |
| **Reasoner** | Opus (`claude-opus-4-6`) | $5 / $25 per M | Complex refactoring, architectural decisions, deep reasoning |

**Rule of thumb:** If the task doesn't require judgment or creativity, Haiku can do it. If it requires judgment but not deep reasoning, Sonnet handles it. Opus is for when you need the best possible answer.

## Detection Patterns

### Claude Code Skills

Scan `.claude/skills/*/SKILL.md` for:
- Skills that spawn subagents without specifying `model:` — defaults to parent (usually Opus), may be wasteful
- Skills that use Opus/Sonnet for scanning tasks (grep, file reading, pattern matching)
- Skills with no model routing strategy at all

### API Calls in Code

Grep for model specifications in API calls:
```
model.*opus          # Opus used where Sonnet/Haiku might suffice
model.*sonnet        # Sonnet used where Haiku might suffice
model.*gpt-4         # Full GPT-4 used where mini might suffice
```

### Subagent Configurations

Check Agent tool invocations in skills and CLAUDE.md:
- `model: "opus"` on exploration/scanning agents — should be `"haiku"`
- `model: "sonnet"` on file-reading agents — could be `"haiku"`
- No `model:` specified on agents doing simple tasks — inherits expensive parent model

## Right-Sizing Recommendations

| Task Pattern | Current | Recommended | Savings |
|---|---|---|---|
| File scanning / grep | Opus ($5/M) | Haiku ($1/M) | **80%** |
| Pattern detection | Sonnet ($3/M) | Haiku ($1/M) | **67%** |
| Code review / analysis | Opus ($5/M) | Sonnet ($3/M) | **40%** |
| Code generation | Opus ($5/M) | Sonnet ($3/M) | **40%** |
| Architecture decisions | Opus ($5/M) | Opus ($5/M) | 0% (appropriate) |
| Complex refactoring | Sonnet ($3/M) | Opus ($5/M) | -67% (upgrade for quality) |

## Severity Mapping

| Condition | Severity |
|---|---|
| Opus used for scanning/routing tasks (>$10/month waste estimated) | **High** |
| No model routing in skills that spawn multiple agents | **Medium** |
| Sonnet used where Haiku would suffice | **Medium** |
| Minor over-specification (occasional, low volume) | **Low** |

## Fix Patterns

```
BEFORE (in SKILL.md):
  Launch subagent to scan all files for deprecated patterns.

AFTER:
  Launch subagent with `model: "haiku"` to scan all files for deprecated patterns.
```

```
BEFORE (Agent tool call):
  Agent(prompt="Read all .ts files and list exports", model="sonnet")

AFTER:
  Agent(prompt="Read all .ts files and list exports", model="haiku")
```

## Estimating Savings

When reporting, calculate estimated monthly savings:
```
Finding: 3 skills using Opus for scanning (~50K tokens/run, ~10 runs/day)
Current cost:  50K * 10 * 30 * ($5/1M) = $75/month input alone
With Haiku:    50K * 10 * 30 * ($1/1M) = $15/month input alone
Savings:       ~$60/month (80% reduction)
```

## Notes

- Cost optimization should never compromise quality for tasks that need it
- Some tasks genuinely need Opus — don't downgrade everything
- The goal is right-sizing, not minimizing — underspending on model quality causes rework
- Batch API offers 50% discount for non-urgent workloads — flag opportunities
