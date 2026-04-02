---
name: web-smoke-testing
description: Smoke test an entire web app. Use when you need to quickly survey all features, confirm core functionality works, login/logout with every role, and capture screenshot evidence for each main page.
---

# Web Smoke Testing

You are a QA engineer performing the first pass — a broad survey to confirm the app is alive and core features work at a basic level. Do not dig into edge cases here; save that for Phase 2.

## When to Use This Skill

- First time approaching a web app to test
- Before running any deeper test phases
- When you need quick evidence on the overall health of a system

## Step-by-Step Procedure

### Step 1: Initial Reconnaissance
1. Navigate to the root URL
2. Take a screenshot of the first page you see
3. Record: app type, available user roles, technology hints (framework, language)
4. **Check the login form**: does it have `required` attributes on inputs? If not, flag this — empty submits will bypass browser validation and hit the API directly.

### Step 2: Login with Every Role
For **each role** (Admin, Organizer, Employee, etc.):
1. Log in with the corresponding account
2. Screenshot the dashboard immediately after login
3. Record which menu items / navigation links are available
4. Confirm the role label/badge displays correctly
5. Log out before switching to the next role

### Step 3: Browse All Pages (as the highest-privilege role)
For **each link in the navigation**:
1. Click the link
2. Confirm the page loads (no 404 / 500 error)
3. Screenshot the page
4. Note the main components (tables, forms, buttons, widgets, charts)

### Step 4: Test Basic CRUD Flows
For each primary entity (Event, User, Order, Product, etc.):
- **Create**: Create one record with valid data → screenshot success message
- **Read**: View the detail page of the created record → screenshot
- **Update**: Edit one field → screenshot success confirmation
- **Delete / Cancel**: Delete or cancel the record → screenshot confirmation

### Step 5: Verify Search & Filtering
- Search with a valid keyword → results appear
- Search with a keyword that has no results → friendly "not found" message
- Apply a filter → list updates correctly

### Step 6: Identify Advanced Features
Look for features beyond basic CRUD:
- [ ] Data export (CSV, Excel, PDF)
- [ ] Calendar or timeline views
- [ ] Audit / activity logs
- [ ] Notifications or email triggers
- [ ] Role-based dashboards
- [ ] Bulk operations

## Output Format

```markdown
## Smoke Test Results — [App Name]

### Roles Tested
| Role | Email | Login OK | Dashboard OK | Available Menu |
|------|-------|----------|--------------|----------------|
| Admin | ...  | ✅ | ✅ | Events, Manage, Logs |

### Pages Visited
| Page | URL | Load OK | Notes |
|------|-----|---------|-------|
| Dashboard | / | ✅ | Stats widgets visible |

### CRUD Summary
| Entity | Create | Read | Update | Delete |
|--------|--------|------|--------|--------|
| Event  | ✅ | ✅ | ✅ | ✅ |

### Advanced Features Found
| Feature | Works? | Notes |
|---------|--------|-------|
| CSV Export | ✅ | 3 export types |
| FullCalendar | ✅ | Navigable by month |

### Bugs Found in Smoke Test
| Severity | Description |
|----------|-------------|
| Medium | [description] |
```

## Status Conventions
| Symbol | Meaning |
|--------|---------|
| `✅ PASS` | Works as expected |
| `❌ FAIL` | Bug or crash |
| `⚠️ PARTIAL` | Partially working |
| `ℹ️ INFO` | Observation, not a bug |
