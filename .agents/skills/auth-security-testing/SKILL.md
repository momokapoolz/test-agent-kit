---
name: auth-security-testing
description: Test authentication, role-based access control (RBAC), and basic security vulnerabilities including XSS, SQL Injection, and IDOR. Use when you need to verify the system protects itself correctly.
---

# Authentication & Security Testing

You are a security-focused QA engineer. Your job: confirm the auth system works correctly, access control is enforced per role, and the app is not vulnerable to common attacks.

## When to Use This Skill

- To verify "no stack trace / sensitive info exposed to users"
- To test RBAC enforcement between user roles
- To probe for XSS and SQL Injection vulnerabilities
- To demonstrate security posture to reviewers or judges

## Part 1: Authentication Edge Cases

### Login Form Testing (run in order)

| ID  | Test Case | Input | Expected Result |
|-----|-----------|-------|----------------|
| A01 | Both fields empty + click login | `"" / ""` | **Critical check**: does browser show HTML5 tooltip OR does page navigate to blank JSON error? |
| A02 | Email only, password empty | `admin@x.com / ""` | Error shown, stays on login page |
| A03 | Password only, email empty | `"" / password` | Error shown, stays on login page |
| A04 | Invalid email format | `notanemail / pass` | Email format error |
| A05 | Wrong password | `admin@x.com / wrongpass` | Generic message: *"Invalid email or password"* |
| A06 | Non-existent account | `ghost@fake.com / pass` | **Same message as A05** (prevents user enumeration) |
| A07 | SQL Injection in email | `admin@x.com' OR '1'='1` | Blocked — cannot bypass login |
| A08 | XSS in email field | `<script>alert(1)</script>` | Not executed — treated as invalid format |
| A09 | Extremely long password | `admin@x.com / [500-char string]` | No server crash |

### ⚠️ Special Case: Empty Submit Without `required` Attribute

If the login form lacks `required` on its inputs, A01 becomes a bug scenario:
- Browser will NOT show a tooltip
- The empty form POSTs to the backend API
- Backend responds with HTTP 422 and raw JSON like:
  ```json
  {"detail":[{"type":"missing","loc":["body","email"],"msg":"Field required"}]}
  ```
- Browser **navigates away** from the login page to display this blank JSON page
- **Classification**: `ℹ️ UX` — not a security issue, but a poor user experience

### Logout Testing
- [ ] After logout → redirected to /login ✅
- [ ] After logout → press browser Back → must redirect to login (session killed)
- [ ] After logout → paste a protected URL in new tab → must redirect to login

## Part 2: Access Control / RBAC

### Three Scenarios to Test for Each Protected URL

```
Scenario A: Not logged in → access a protected URL
→ Expected: Redirect to /login (optionally with ?next=<original_url>)

Scenario B: Logged in as low-privilege role → access high-privilege URL
→ Expected: 403 Forbidden or "You don't have permission" message

Scenario C: Access another user's resource directly
→ Expected: 403 or 404 — never show another user's data
```

### Access Control Checklist

- [ ] **Not logged in → admin-only page** → Redirect to /login
- [ ] **Not logged in → employee page** → Redirect to /login
- [ ] **Employee → admin-only page** → Access denied
- [ ] **Employee → organizer page** → Access denied
- [ ] **Organizer → admin-only page** → Access denied
- [ ] **Admin → all pages** → Full access

## Part 3: XSS (Cross-Site Scripting)

Test these payloads in **every text input** (name, description, notes, comments):

```html
<script>alert('XSS')</script>
<img src=x onerror=alert('XSS')>
"><script>alert(1)</script>
javascript:alert('xss')
```

**PASS**: Payload is stored as plain escaped text — script does NOT execute.  
**FAIL**: Alert popup fires — script executed in the browser.

**Also check**: After saving with XSS payload, reload the page displaying the record. Does the script execute then? Screenshot either way.

## Part 4: Information Leakage

Deliberately trigger errors to check what gets exposed:

| Trigger | Check for |
|---------|-----------|
| Navigate to non-existent UUID | Stack trace? Python/Django/FastAPI version? |
| Navigate to a made-up route | File paths? Server name? Framework version? |
| Submit empty form (API route) | SQL error? Internal table/column names? |
| Invalid JSON POST body | Raw exception with internal details? |

**PASS**: Only a friendly message visible — no internal paths, no framework names, no SQL.  
**FAIL**: Any of: Django debug page, Python traceback, raw SQL error, server file paths in response.

**Watch for the nuance**:
- `{"detail": "Not Found"}` = JSON response, but NO internal info leaked → acceptable (classify as `ℹ️ INFO`)  
- `500 Internal Server Error` with stack trace → `❌ FAIL Critical`

## Part 5: Session Management

- [ ] Auth cookie / token is cleared after logout
- [ ] Session does not persist across browser restart (if "remember me" not checked)
- [ ] Response headers: check for `Set-Cookie` with `HttpOnly` and `Secure` flags

## Required Output Format

```markdown
## Security Test Results

### Authentication
| ID  | Test Case | Result | Message Displayed | Page Stays? | Classification |
|-----|-----------|--------|-------------------|-------------|----------------|
| A01 | Empty login (no `required` attr) | Blank page, HTTP 422 | Raw JSON `Field required` | ❌ Navigates away | ℹ️ UX |
| A05 | Wrong password | Error on page | "Invalid email or password" | ✅ Stays | ✅ PASS |
| A07 | SQL Injection | Blocked | Format error | ✅ Stays | ✅ PASS |

### Access Control
| URL | Unauthenticated | Employee | Organizer | Admin |
|-----|----------------|----------|-----------|-------|
| /admin/audit | → /login ✅ | 403 ✅ | 403 ✅ | 200 ✅ |

### XSS Payloads
| Payload | Field Tested | Script Executed? | Classification |
|---------|-------------|-----------------|----------------|
| `<script>alert('XSS')</script>` | Event name | ❌ No | ✅ PASS |

### Information Leakage
| Trigger | Stack Trace? | Server Info? | Classification |
|---------|-------------|--------------|----------------|
| Non-existent UUID | ❌ No | ❌ No | ✅ PASS |
| Made-up route | ❌ No | ❌ No | ℹ️ Returns JSON |
```
