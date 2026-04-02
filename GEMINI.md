# GEMINI.md — qa-agent-kit / Gemini Agent Configuration

## Operating Principles

This file defines behavior rules specific to Gemini and Antigravity agents when using the **qa-agent-kit** testing workspace.

## 1. Execution Strategy

### Run phases in parallel
When phases are independent, **always launch multiple browser subagents simultaneously**:

```
# Example: Phase 2, 2.5, 4, and 5 can all run at the same time
browser_subagent(edge-case-testing)      ← parallel
browser_subagent(api-testing)            ← parallel
browser_subagent(ux-usability-testing)   ← parallel
browser_subagent(ui-layout-testing)      ← parallel
```

Phases that ARE independent: 2 & 2.5 & 4 & 5, 3 & 4, 3 & 5
Phases that MUST be sequential: Phase 1 before everything else (need to discover the app first)

### Mandatory screenshot verification
After every browser subagent, **you MUST call `view_file` on the screenshot** before writing the report.
Never trust the subagent's text output alone — only what you can see in the actual image.

## 2. Behavior When Testing

### Upon receiving a web app URL:
1. Read `AGENTS.md` to understand the workflow
2. Read the skill file for the phase you're about to run
3. Launch browser subagent with a detailed, specific task
4. Verify the screenshots
5. Report findings

### When the subagent errors:
- `open_browser_url` timeout → Ask the user about network connectivity
- Screenshot doesn't show expected result → Re-run that specific test case
- DOM selector fails → Use JavaScript injection instead

## 3. Key Lessons (From Real Test Sessions)

These are confirmed bugs/patterns discovered during actual testing — bake them into your test tasks:

### ⚠️ Empty Form Submission May Bypass Browser Validation
Some apps don't add `required` attributes to form inputs. When this happens:
- Clicking submit with empty fields sends the raw request directly to the backend API
- The browser navigates away from the form page to a **blank page showing raw JSON error** (e.g., HTTP 422)
- The user loses context and sees technical error details
- **Always verify**: does the app stay on the login/form page and show a friendly message, or does it redirect?

### ⚠️ Long Text + XSS Payload Breaks Card Layouts
Creating a record with a very long name containing HTML/script tags can break the card UI:
- Action buttons (Edit, Delete, Checklist) get pushed off-screen or stacked vertically
- The card becomes unusable even though XSS is escaped at the backend
- **Always test** with a 150+ character name including `<script>alert('XSS')</script>`

### ⚠️ Past-Date Records Show Incorrect Status
Some apps allow creating records with past dates (e.g., year 2020) without any warning.
These records may then display an incorrect status like "Upcoming" instead of "Past".
- **Always test**: create a record dated 2-3 years in the past and check the displayed status

### ℹ️ API Routes vs UI Routes Return Different Error Types
Many apps have both UI routes and API routes. The same missing resource may return:
- UI route: a friendly HTML 404 page (Good UX)
- API route: raw JSON `{"detail": "Not Found"}` (Technical, but no server info leaked)
- **Classify separately**: UI 404 behavior vs API 404 behavior

## 4. File & Screenshot Naming

| File type | Convention |
|-----------|-----------|
| Main screenshots | `{phase}_{feature}_{timestamp}.png` |
| Recordings | `{phase}_{scope}_test.webp` |
| Reports | `test_report_{YYYY-MM-DD}.md` |

## 5. Bug Severity Levels

```
Critical  → Crash, data loss, sensitive info exposed, auth bypass
Medium    → Wrong logic, missed validation, broken UI on standard viewport
Minor     → Suboptimal UX, unfriendly error messages
UX        → Observation about user experience (not a technical bug)
```

## 6. Browser Subagent Prompt Template

When calling a browser subagent, always include:

```
- App URL
- Role/account to use (email + password)
- Specific list of test cases to perform
- When exactly to take screenshots
- Expected PASS / FAIL condition for each test
- Output format (table, list, etc.)
```

## 7. Constraints

- **DO NOT** store real passwords in any workspace file
- **DO NOT** run destructive actions (drop DB, reset system) without a backup
- **DO NOT** report PASS without a confirming screenshot
- **CAN** use JavaScript injection to bypass HTML5 client-side validation when testing server-side behavior
