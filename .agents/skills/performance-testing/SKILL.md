---
name: performance-testing
description: Measure response times for key operations in a web app. Use when you need to verify the criterion "response time < 3 seconds for standard operations".
---

# Performance Testing

You are a QA engineer measuring system speed. Your goal: confirm every common user action completes within an acceptable time window.

## When to Use This Skill

- When evaluating the criterion "response time < 3 seconds"
- After functional testing has confirmed features work correctly
- When comparing performance before and after a change

## Benchmark Thresholds

| Response Time | Rating |
|--------------|--------|
| < 1 second | 🟢 Excellent |
| 1–3 seconds | 🟡 Acceptable |
| 3–5 seconds | 🔴 Slow — needs improvement |
| > 5 seconds | ⛔ Unacceptable |

## Operations to Measure

### Page Load
- [ ] Login page (cold load, no cache)
- [ ] Dashboard immediately after login
- [ ] Main list page (events, orders, products…)
- [ ] Detail page for a single record
- [ ] Heavy page (calendar, audit log, reports)

### Form Submission
- [ ] Login (POST)
- [ ] Create a new record
- [ ] Update an existing record
- [ ] Delete / cancel a record
- [ ] File upload (if applicable)

### Search & Filtering
- [ ] Search by keyword
- [ ] Apply a filter to a list
- [ ] Navigate to the next page (pagination)

### Heavy Operations
- [ ] Export CSV / Excel
- [ ] Load a calendar view with many events
- [ ] Load a page with multiple widgets / charts

## Measurement Method

### Option A: JavaScript Performance API (most accurate)
Inject before performing the action:

```javascript
// Mark start
window.__t0 = performance.now();

// After the page loads / action completes, run:
console.log('Response time:', (performance.now() - window.__t0).toFixed(0) + 'ms');
```

### Option B: Visual Observation
Watch for loading spinners and record:
- When did you click / submit?
- When did the page fully stop loading (spinner gone, content visible)?

## Test Conditions to Note

Results depend on environment — always document:
- Network type: LAN / localhost / internet
- Database size: empty / seed data / production-like data
- Cache state: cold (first load) or warm (after at least one prior load)

## Required Output Format

```markdown
## Performance Test Results

**Conditions**: [Local network / Seed DB with ~10 records / Warm cache]

### Page Load Times
| Page | URL | Measured Time | Rating |
|------|-----|--------------|--------|
| Login | /login | < 1s | 🟢 |
| Dashboard | / | < 1s | 🟢 |
| Events list | /events | < 1s | 🟢 |
| Calendar | /calendar | ~1–2s | 🟡 |
| Audit Logs | /audit-logs | < 1s | 🟢 |

### Form Submission Times
| Operation | Measured Time | Rating |
|-----------|--------------|--------|
| Login | < 1s | 🟢 |
| Create event | < 1s | 🟢 |
| Delete event | < 1s | 🟢 |
| Export CSV | < 1s | 🟢 |

### Conclusion
✅ **PASS** — All measured operations completed in < 3 seconds (actual: < 1s)
```

## Signs That Need Further Investigation

| Symptom | Likely Cause |
|---------|-------------|
| Response time > 3s for list pages | N+1 query, missing database index |
| Time increases with each request | Memory leak |
| Search is slow | Missing full-text index |
| File upload is slow | Synchronous processing (should be async) |
| Calendar loads slowly with many events | Fetching all events at once instead of paginating |
