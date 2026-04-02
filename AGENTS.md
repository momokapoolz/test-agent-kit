# AGENTS.md — qa-agent-kit

## Purpose

**qa-agent-kit** is a reusable web & API testing toolkit for AI agents (Antigravity/Gemini).
Whenever you receive a request to test a web app, you MUST read and follow the documents in this workspace.

## Workspace Structure

```
.
├── AGENTS.md                              ← This file — overall workflow orientation
├── GEMINI.md                              ← Gemini/Antigravity-specific rules
├── docs/
│   ├── test-requirements.md               ← Scoring rubric & acceptance criteria
│   └── test-report-template.md            ← Standardized report template
└── .agents/
    └── skills/
        ├── web-smoke-testing/SKILL.md     ← Phase 1: Full feature smoke test
        ├── edge-case-testing/SKILL.md     ← Phase 2: Boundary values & failure flows
        ├── api-testing/SKILL.md           ← Phase 2.5: REST API direct testing
        ├── auth-security-testing/SKILL.md ← Phase 3: Auth, RBAC, XSS, SQLi
        ├── ux-usability-testing/SKILL.md  ← Phase 4: UX, broken links, empty states
        ├── ui-layout-testing/SKILL.md     ← Phase 5: UI layout & responsiveness
        ├── performance-testing/SKILL.md   ← Phase 6: Response time benchmarks
        └── scoring-evaluation/SKILL.md    ← Phase 7: Rubric-based scoring
```

## Standard Testing Workflow

When given a web app URL to test, follow this order:

### Phase 1 — Smoke Test
> Read skill: `.agents/skills/web-smoke-testing/SKILL.md`

- Navigate through all pages
- Identify core features and available API routes (check `/docs`, `/redoc`, `/openapi.json`)
- Login/logout with every available role
- Screenshot every main page

### Phase 2 — Edge Cases & Fail Cases
> Read skill: `.agents/skills/edge-case-testing/SKILL.md`

- Test boundary values on all forms
- Test empty input, wrong format, out-of-range values
- Test invalid URL navigation
- **Check if forms have `required` attribute** — if not, empty submit goes straight to the server API

### Phase 2.5 — API Testing (run in parallel with Phase 2)
> Read skill: `.agents/skills/api-testing/SKILL.md`

- Send requests directly to API endpoints via `fetch()` in browser console
- Verify correct HTTP status codes (200, 201, 400, 401, 403, 404, 422)
- Validate response schema — no sensitive fields leaked
- Test auth headers, CORS, and rate limiting
- Test business logic via API (OWASP API Security Top 10)

### Phase 3 — Security & Auth
> Read skill: `.agents/skills/auth-security-testing/SKILL.md`

- Test RBAC between all roles
- Test SQL Injection and XSS payloads
- Test direct URL access without authentication
- Check HTTP security response headers

### Phase 4 — UX & Usability
> Read skill: `.agents/skills/ux-usability-testing/SKILL.md`

- Check all links and buttons — no broken links or dead ends
- Verify form labels, required field indicators, and input hints
- Test empty states — every list must show a helpful message when empty
- Evaluate error message quality (A–D scale)
- Run 2–3 vibe test scenarios: simulate a real user journey end-to-end

### Phase 5 — UI & Layout
> Read skill: `.agents/skills/ui-layout-testing/SKILL.md`

- Test on viewports: 1920×1080, 1366×768, 375×812 (mobile)
- Verify no broken layout, no overflow
- **Always test with very long content** (100+ char names with XSS payload)

### Phase 6 — Performance
> Read skill: `.agents/skills/performance-testing/SKILL.md`

- Measure response time for each key operation
- Confirm < 3 seconds for all standard actions

### Phase 7 — Scoring (if rubric provided)
> Read skill: `.agents/skills/scoring-evaluation/SKILL.md`
> Read rubric: `docs/test-requirements.md`

- Evaluate each criterion with screenshot evidence
- Compile final score

## Mandatory Rules

1. **Always screenshot** every test case — never report a result without visual proof.
2. **Classify bugs clearly**: Critical / Medium / Minor / UX.
3. **Never guess** — if you can't confirm the result in a screenshot, re-run the test.
4. **Run independent phases in parallel** to save time (e.g., Phase 2 + Phase 2.5 + Phase 4 + Phase 5 simultaneously).
5. **Compile the report** using the template at `docs/test-report-template.md`.

## Status Conventions

| Symbol | Meaning |
|--------|---------|
| `✅ PASS` | System behaves as expected |
| `❌ FAIL` | Bug confirmed — system behaves incorrectly |
| `⚠️ PARTIAL` | Partially correct — needs improvement |
| `ℹ️ INFO` | Observation only, not a bug |
