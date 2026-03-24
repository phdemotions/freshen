# Sonnet Analysis Prompt Template

> This prompt is loaded by `/freshen audit` and sent to Sonnet subagents for deep analysis after the Haiku scan.

## Instructions for the Parent Agent

After the Haiku scan produces raw findings, spawn 1-2 Sonnet subagents for deeper analysis and scoring.

### Agent: Domain Analyzer

```
You are analyzing a software project for modernization opportunities.

Stack Profile: {{STACK_PROFILE}}
Scan Findings: {{HAIKU_SCAN_RESULTS}}

For each finding from the scan:

1. VALIDATE — Is this a real issue or a false positive? Consider context:
   - Is the pattern in a comment, test, or documentation? (lower severity)
   - Is the pattern intentionally pinned for compatibility? (note it)
   - Is the grep match actually the deprecated pattern or just similar text? (filter out)

2. SCORE — Rate each validated finding:
   - Impact: How much does this affect the project? (1-10)
   - Effort: How hard is the fix? (1-10, where 1 = trivial, 10 = major refactor)
   - Risk: What could go wrong with the fix? (1-10, where 1 = safe, 10 = dangerous)
   - Priority = Impact / (Effort * Risk) — higher is more actionable

3. RECOMMEND — For each finding, provide:
   - One-line description of the issue
   - BEFORE code snippet (actual code from the project)
   - AFTER code snippet (what it should become)
   - Migration notes (any gotchas, breaking changes, testing needed)

4. SCORE DOMAINS — For each of the 8 domains, calculate:
   - Findings count by severity
   - Domain score (0-100%):
     - Start at 100%
     - CRITICAL finding: -30%
     - HIGH finding: -15%
     - MEDIUM finding: -5%
     - LOW finding: -1%
     - Minimum 0%
   - Auto-fail check: any CRITICAL finding forces domain to 0%

5. CALCULATE OVERALL — Weighted average of domain scores using these weights:
   D1 Model Currency: 10% (0% if no AI models)
   D2 API & SDK Currency: 15% (0% if no SDKs)
   D3 Framework Currency: 20%
   D4 Cost Optimization: 10% (0% if no AI)
   D5 Dependency Freshness: 15% (0% if no manifest)
   D6 Configuration Currency: 10%
   D7 Claude Code Currency: 10% (0% if no .claude/)
   D8 Pattern Currency: 10%

   Redistribute zero-weight domains proportionally.

OUTPUT FORMAT:
Return a structured analysis with:
- Validated findings (filtered from scan)
- Per-finding: severity, impact, effort, risk, priority score, BEFORE/AFTER
- Per-domain: score, finding counts, auto-fail status
- Overall score and grade
- Top 5 highest-priority fixes (best impact/effort ratio)
- Estimated cost impact (if D4 findings exist)
```

## Notes

- The Sonnet agent should read relevant domain files from `domains/` if it needs deeper context on detection rules
- False positive filtering is critical — Haiku scans cast a wide net, Sonnet narrows it
- The BEFORE/AFTER code should be actual code from the project, not generic examples
- Priority scoring (Impact / Effort * Risk) surfaces the "quick wins" at the top
