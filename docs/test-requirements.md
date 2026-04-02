# Test Requirements & Scoring Rubric

## How to Use This File

This file holds the scoring criteria for each test session. When the user provides a specific rubric (e.g., from a competition or client), update this file with those exact criteria.

The scoring evaluation skill reads this file: `.agents/skills/scoring-evaluation/SKILL.md`

---

## Default Rubric — Feature Completeness (25 points)

> Replace this section with the user-provided rubric when available.

**Pass Threshold**: ≥ 17 points

| # | Criterion | Points | Pass Condition | How to Verify |
|---|-----------|--------|---------------|---------------|
| 1 | All core features in the spec work without errors | +8 | Every listed feature functions correctly — no critical bugs | Live demo of each feature |
| 2 | UI renders correctly without broken layout on a 1080p display | +4 | No overflow, hidden elements, or broken layout at 1920×1080 | Visual inspection at that viewport |
| 3 | Handles empty / wrong-format input without crashing | +4 | Form validation works, error messages shown, app does not crash | Test bad input on all main forms |
| 4 | Has at least 1 advanced feature beyond core spec | +4 | Non-trivial feature beyond CRUD is working correctly | Demo the advanced feature |
| 5 | Response time < 3 seconds for standard operations | +3 | Login, page load, form submit — all under 3 seconds | Measure during demo |
| 6 | Friendly error messages — no stack trace or debug info exposed | +2 | No Python traceback, SQL error, or server file paths visible to users | Deliberately trigger errors |

---

## How to Add a New Rubric

When the user provides a different set of scoring criteria, add a new section below:

```markdown
## Rubric: [Competition / Project Name] — [Date]

**Total points**: X
**Pass threshold**: ≥ Y points

| # | Criterion | Points | Pass Condition | How to Verify |
|---|-----------|--------|---------------|---------------|
| 1 | ... | | | |
```

---

## Notes for Reviewers

> Scores in the AI agent's report are **technically-derived proposals** based on observed behavior and screenshots.
> Human reviewers retain the right to adjust any score after a live demo or further investigation.
> Screenshots and recordings are provided as technical evidence to support each proposed score.
