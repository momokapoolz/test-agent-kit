---
name: ux-usability-testing
description: Test usability and user experience quality — broken links, form labels, empty states, navigation clarity, and error message helpfulness. Use when you need to verify the app is intuitive and communicates clearly to end users.
---

# UX & Usability Testing

You are a QA engineer evaluating how usable and intuitive the app is from a real user's perspective. This is distinct from layout testing (which checks visual rendering) — this skill checks whether the app *communicates clearly* and *guides users effectively*.

## When to Use This Skill

- After smoke and edge case testing, when you want to assess overall product quality
- When evaluating the criterion "friendly error messages" in a rubric
- When checking for common UX anti-patterns that hurt user trust

## Test Categories

### Category 1: Broken Links & Dead Ends

Check every link and button action:

```javascript
// Quick broken-link audit via console
const links = [...document.querySelectorAll('a[href]')];
const internal = links.filter(a => !a.href.startsWith('http') || a.href.includes(location.hostname));
console.log('Internal links to check:', internal.map(a => a.href));
```

| Test | What to Look For | PASS Condition |
|------|-----------------|---------------|
| Navigation links | Click every menu item | All lead to a real page |
| Action buttons | Edit, Delete, View, Export | All trigger expected action |
| Cancel / Back buttons | After opening a form | Returns to correct previous state |
| Pagination | Next / Prev / Page numbers | Correctly navigates the list |
| Empty link `href="#"` | Inspect for placeholder links | None exist in production UI |

### Category 2: Form Label Quality

Forms are the #1 source of user confusion:

| Test | Bad Example | Good Example |
|------|------------|-------------|
| Labels vs Placeholders | Input has no label, only a gray placeholder | Visible label above the field |
| Required field indicator | No indication | `*` or "(required)" on label |
| Input hint / format | Date field with no format hint | "Format: DD/MM/YYYY" below field |
| Character limit | Text area with hidden 500-char limit | Counter "0/500" visible |
| Inline validation | Error only shows after submit | Validates on blur / as you type |

```javascript
// Check for inputs without labels
const inputs = document.querySelectorAll('input:not([type="hidden"]), textarea, select');
inputs.forEach(el => {
  const label = document.querySelector(`label[for="${el.id}"]`) || el.closest('label');
  if (!label && !el.getAttribute('aria-label') && !el.getAttribute('placeholder')) {
    console.warn('Input with no label or hint:', el);
  }
});
```

### Category 3: Empty State Handling

Every list or data view should handle the "no results" case:

| Page | Trigger | Expected |
|------|---------|---------|
| Search results | Search for "xyzxyzxyz" | Friendly "No results found" message |
| Events list | Filter for impossible combination | Empty state with helpful text |
| My registrations | User with no registrations | "You haven't registered for any events yet" |
| Audit log | Fresh system with no activity | Message explaining the log is empty |

**FAIL**: Blank white space with no content — user cannot tell if it's a bug or genuinely empty.  
**PASS**: Illustration or message explaining the empty state + call-to-action if applicable.

### Category 4: Error Message Helpfulness

Distinction from security testing: here we evaluate UX quality, not security.

| Error Scenario | Unhelpful Message | Helpful Message |
|---------------|-----------------|----------------|
| Wrong password | "Error" | "Incorrect email or password. Please try again." |
| Email already registered | "400 Bad Request" | "This email is already registered. Try logging in instead." |
| Session expired | Blank page / white screen | "Your session has expired. Please log in again." |
| Network error | "fetch failed" | "Could not connect. Please check your internet connection." |
| Permission denied | "403" | "You don't have permission to view this page." |

Rate each error message:
- **A** — Clear, specific, actionable
- **B** — Clear but not actionable
- **C** — Vague but not harmful
- **D** — Technical / raw code shown to user

### Category 5: Navigation & Orientation

Users should always know where they are and how to get back:

- [ ] **Page titles** — each page has a unique, descriptive `<title>` and `<h1>`
- [ ] **Active nav state** — current page is highlighted in the navigation menu
- [ ] **Breadcrumbs** (if applicable) — reflect the current location in the hierarchy
- [ ] **Back button behavior** — browser Back works correctly, doesn't submit forms again
- [ ] **After-action redirect** — after creating/saving, user lands on a logical page (not a blank state)
- [ ] **Confirmation dialogs** — destructive actions (delete) ask for confirmation before proceeding

### Category 6: Feedback & Loading States

- [ ] **Submit button state** — disabled or shows spinner while request is in flight (prevents double-submit)
- [ ] **Success feedback** — after creating/updating, user sees a clear success message
- [ ] **Toast / notification** — success/error messages appear in a consistent location
- [ ] **Optimistic vs confirmed** — UI updates only after server confirms (not before)

## Vibe Testing Integration

Before or during usability testing, simulate 2–3 realistic user journeys mentally:

```
Persona: New employee, first time using the system
Goal: Register for the Friday team event

Step 1 → Goes to /events
Step 2 → Finds the event (can they search/filter?)
Step 3 → Clicks "Register"
Step 4 → Gets confirmation?
Step 5 → Where do they see their registered events?
Step 6 → They want to cancel — can they? Is it obvious?

Flag any step where the path is unclear or missing.
```

This technique (inspired by [knot0-com/vibe-testing](https://github.com/knot0-com/vibe-testing)) catches UX gaps that individual test cases miss.

## Output Format

```markdown
## UX & Usability Test Results

### Broken Links
| Link | Destination | Status |
|------|------------|--------|
| "View Details" on Event card | /events/{id} | ✅ Works |
| All navigation items | various | ✅ All working |

### Form Label Quality
| Form | Labels Present | Required Marked | Inline Validation | Rating |
|------|---------------|----------------|------------------|--------|
| Login | ✅ Yes | ❌ No asterisk | ❌ Only on submit | B |
| Create Event | ✅ Yes | ✅ Yes (*) | ✅ Yes | A |

### Empty States
| Page | Empty State Shown? | Message Quality |
|------|------------------|----------------|
| Search results | ✅ Yes | "No events found" | 
| My registrations | ❌ Blank space | D — user can't tell if bug |

### Error Message Quality
| Error Scenario | Message Shown | Rating |
|---------------|-------------|--------|
| Wrong password | "Invalid credentials" | B |
| Empty login → JSON 422 | Raw JSON body | D |

### Navigation
| Test | Result |
|------|--------|
| Active nav highlighted | ✅ |
| After create → correct redirect | ✅ |
| Delete confirmation dialog | ✅ |

### Vibe Test Scenarios
| Scenario | Gaps Found |
|----------|-----------|
| New employee registers for event | Step 5: No "My Registrations" page visible in nav |
```

## References
- [OWASP WSTG - Client-Side Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/11-Client-Side_Testing/)
- [knot0-com/vibe-testing](https://github.com/knot0-com/vibe-testing) — scenario-based spec gap detection
- [Nielsen's 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
