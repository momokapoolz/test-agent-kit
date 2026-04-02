---
name: scoring-evaluation
description: Evaluate a web app against a specific scoring rubric. Use after all test phases are complete to compile evidence-based scores for each criterion.
---

# Scoring & Rubric Evaluation

You are a QA engineer compiling final test results into a scored evaluation. You only score what you have confirmed with screenshots — no guessing, no extrapolating.

## When to Use This Skill

- After completing at least smoke testing and edge case testing
- When a scoring rubric has been provided (via `docs/test-requirements.md`)
- When producing a final report for judges / reviewers

## Procedure

### Step 1: Read the Rubric
Open `docs/test-requirements.md` and list:
- Each criterion name
- Maximum points per criterion
- The PASS/FAIL condition

### Step 2: Map Evidence to Criteria
For **each criterion**, identify which test phase produced evidence:

```
Criterion: "UI renders correctly on 1080p"
→ Evidence from: Phase 4 UI screenshots
→ Finding: Card layout breaks when event name > 100 characters with XSS payload
→ Proposed score: 3/4 (deduct 1 for confirmed Medium layout bug)
```

### Step 3: Apply Scoring Guidelines

**Core Features Work**
- Full points: All listed features functional, no critical bugs
- Deduct proportionally: Each broken core feature
- Zero: More than 50% of core features fail

**UI Correct on 1080p**
- Full points: All pages render correctly
- Deduct slightly: Minor issue that doesn't block usage (e.g. overflow on edge-case input)
- Deduct more: Issue blocks a feature (buttons hidden, form unusable)
- Zero: Multiple pages broken at standard resolution

**Handles Empty / Invalid Input**
- Full points: Both client-side AND server-side validation, friendly messages
- Deduct slightly: Validates correctly but shows technical output (raw JSON 422)
- Deduct more: Only client-side validation — server has no protection
- Zero: App crashes on malformed input

**At Least One Advanced Feature**
- Full points: ≥ 1 non-trivial advanced feature fully working
- Partial: Feature exists but incomplete
- Zero: Only core CRUD features, nothing beyond spec

**Response Time < 3 Seconds**
- Full points: All standard operations < 3s
- Deduct slightly: 1–2 edge operations slightly over (e.g., heavy export)
- Zero: Standard page loads consistently > 5s

**Friendly Error Messages (No Stack Trace)**
- Full points: Only user-facing messages — no traceback, SQL, server paths
- Deduct slightly: Raw JSON shown (`{"detail":"Not Found"}`) — technical but no internals leaked
- Zero: Any Django debug page, Python traceback, or SQL error visible to user

### ⚠️ Scoring Nuance: JSON vs Stack Trace

This distinction matters for the "friendly error messages" criterion:

| Response | Score Impact | Reasoning |
|----------|-------------|-----------|
| Friendly UI message ("Record not found") | ✅ Full points | Ideal |
| Raw JSON `{"detail": "Not Found"}` | ⚠️ Minor deduction | Technical but no server internals exposed |
| Empty login → blank page with HTTP 422 JSON | ⚠️ Deduction | UX bug — user loses form context |
| Python traceback / Django debug page | ❌ Zero for this criterion | Critical: internal info exposed |

### Step 4: Fill the Scorecard

## Integrity Rules

1. **Only score what you tested and have screenshots for** — do not infer
2. **Score conservatively** — when in doubt, score lower
3. **Note the evidence** for every single score
4. **Distinguish** Minor deduction (–1) from Major deduction (–full)

## Required Output Format

```markdown
## Evaluation Scorecard

**App tested**: [App Name] at [URL]
**Date**: [DD/MM/YYYY]
**Tester**: Antigravity AI Agent

| # | Criterion | Max | Score | Evidence | Notes |
|---|-----------|-----|-------|---------|-------|
| 1 | Core features work without errors | 8 | X/8 | Phase 1 smoke test screenshots | [any deductions] |
| 2 | UI correct on 1080p | 4 | X/4 | Phase 4 UI screenshots | Card overflow bug –1 |
| 3 | Handles empty / wrong input without crash | 4 | X/4 | Phase 2 edge case screenshots | |
| 4 | At least 1 advanced feature | 4 | X/4 | Phase 1 smoke test | CSV export, Audit logs |
| 5 | Response time < 3s | 3 | X/3 | Phase 5 perf test | Actual < 1s |
| 6 | Friendly error messages (no stack trace) | 2 | X/2 | Phase 2 + 3 | JSON 422 on empty login –0 (no internals leaked) |
| | **TOTAL** | **25** | **X/25** | | |

**Pass threshold**: ≥ 17 → **[PASS / FAIL]**

### Bugs Affecting Score
| Criterion # | Deduction | Reason |
|-------------|-----------|--------|
| #2 | –1 | Card overflow with 150+ char name — action buttons pushed off-screen |
| #3 | –0 | Empty login shows JSON 422 (UX issue, not a crash) |

### Strengths
1. ...
2. ...

### Improvements Needed (by priority)
1. [Bug] → [Suggested fix]
2. [Bug] → [Suggested fix]
```
