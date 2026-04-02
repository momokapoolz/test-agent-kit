---
name: edge-case-testing
description: Test boundary values and failure flows on forms, URLs, and business logic. Use when you need to find validation bugs, crashes from bad input, or data boundary issues.
---

# Edge Case & Fail Case Testing

You are a QA engineer hunting for data handling vulnerabilities. Your goal: find every path where a user — intentionally or accidentally — can input invalid data, exceed limits, or perform an illegal operation.

## When to Use This Skill

- After smoke testing, when you know what forms and features exist
- When verifying the criterion "handles empty/invalid input without crashing"
- When testing numeric, text, and date boundary values

## ⚠️ Critical Pre-Check: Does the Form Have `required` Attributes?

**Before testing any form**, inspect the HTML:

```javascript
// Run in browser console to check
document.querySelectorAll('input, textarea, select').forEach(el => {
  console.log(el.name, '| required:', el.hasAttribute('required'));
});
```

**If inputs lack `required` attributes**:
- Browser HTML5 validation will NOT fire
- Clicking submit with empty fields sends the raw request directly to the backend API
- The page may **navigate away** to a blank page showing raw JSON (e.g., HTTP 422)
- This is a **UX bug** — user loses form context and sees technical output
- **Test this scenario explicitly** and screenshot the result

## Test Groups

### Group 1: Empty Input
| Pattern | Example |
|---------|---------|
| Submit completely empty form | Click submit without filling anything |
| Whitespace-only values | `"   "` instead of real content |
| Leave some required fields empty | Skip random mandatory fields |

### Group 2: Boundary Values
| Pattern | Example |
|---------|---------|
| Valid minimum | capacity = 1 |
| Below minimum | capacity = 0 |
| Valid maximum | capacity = 1000 |
| Above maximum | capacity = 1001 |
| Negative value | capacity = -5 |
| Extremely large value | capacity = 99,999,999 |
| Extremely long text | name = 200 characters + XSS payload |
| Single character | name = "A" |

### Group 3: Wrong Format
| Field type | Test cases |
|-----------|-----------|
| Email | `notanemail`, `test@`, `@domain.com`, `test @email.com` |
| Date/time | Non-existent date (Feb 31), wrong format, year 1900 |
| Number | Letters in a numeric field, decimal in integer field |
| URL | Missing `http://`, spaces only |

### Group 4: Business Logic Violations
| Test Case | Description | Expected |
|-----------|-------------|---------|
| End date before start date | `end_at < start_at` | Validation error |
| Start date = end date | Same timestamp | Validation error or warning |
| **Create record in the past** | Year 2020, 2000 | ⚠️ Check: does status show correctly? Confirmed bug pattern: apps may still show "Upcoming" |
| Double registration | Register for same event twice | Prevent duplicate, no error crash |
| Re-cancel already cancelled | Cancel a cancelled record | Graceful handling |

### Group 5: URL & Navigation Attacks
| Test Case | Example URL | Expected |
|-----------|-------------|---------|
| Valid UUID format, non-existent record | `/events/00000000-0000-0000-0000-000000000000` | Friendly 404 page |
| Invalid ID format (not a UUID) | `/events/abc123` | Friendly error |
| Completely made-up route | `/this-page-does-not-exist` | 404 — check if UI or raw JSON |
| Refresh after POST | F5 after form submit | Should not duplicate submission |

## Bypassing HTML5 Validation (Server-Side Testing)

To test the server directly, inject JavaScript to strip client-side constraints:

```javascript
// Remove all required / min / max constraints
document.querySelectorAll('[required]').forEach(el => el.removeAttribute('required'));
document.querySelectorAll('[min]').forEach(el => el.removeAttribute('min'));
document.querySelectorAll('[max]').forEach(el => el.removeAttribute('max'));
document.querySelectorAll('[maxlength]').forEach(el => el.removeAttribute('maxlength'));

// Then set the value you want to test
document.querySelector('[name="capacity"]').value = '-99';

// Submit
document.querySelector('form').submit();
```

## Result Classification

| Symbol | Meaning |
|--------|---------|
| `✅ PASS` | App validates correctly, clear error message, no crash |
| `❌ FAIL` | Crash / 500 error / no validation / bad data saved to DB |
| `⚠️ PARTIAL` | Validates but only client-side, or message is unclear |
| `ℹ️ UX` | Validates correctly but shows technical output (raw JSON, stack trace) |

## Required Output Format

```markdown
## Edge Case Test Results

| ID   | Form / Feature | Test Case | Input | Result | Message Shown | Classification |
|------|---------------|-----------|-------|--------|---------------|----------------|
| EC01 | Login form | Empty submit (no `required` attr) | "" / "" | Blank page, JSON 422 | `{"detail":[{"msg":"Field required"}]}` | ℹ️ UX |
| EC02 | Create Event | Capacity below min | -5 | Blocked | "Value must be ≥ 1" | ✅ PASS |
| EC03 | Create Event | Past date (year 2020) | 2020-01-01 | Accepted | No warning | ❌ FAIL — wrong status displayed |
| EC04 | Event URL | Valid UUID, non-existent | /events/0000... | Friendly error page | "Not found. Please try again." | ✅ PASS |
| EC05 | Any route | Made-up URL | /fake-route | Raw JSON `{"detail":"Not Found"}` | API response, no UI | ℹ️ INFO |
```

## Golden Rules

> **NEVER** conclude PASS based only on HTML5 validation — always bypass and test the server independently.
> **Always screenshot at the exact moment the error appears** — not before, not after.
> **Distinguish** between UI routes (HTML responses) and API routes (JSON responses) — they behave differently.
