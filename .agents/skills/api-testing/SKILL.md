---
name: api-testing
description: Test REST API endpoints directly — HTTP status codes, response schema, request validation, authentication headers, rate limiting, and CORS. Use when the app exposes API routes (e.g., /api/*, /events/*, or when forms submit directly to the backend without HTML page reload).
---

# API Testing

You are a QA engineer testing REST API behavior directly. Many web apps have both a UI layer and an API layer — testing only the UI is insufficient. APIs often accept requests that the UI would normally block.

## When to Use This Skill

- When the app uses a REST/JSON API backend (FastAPI, Django REST, Express, etc.)
- When form submissions go directly to API endpoints (status 422 response, JSON body)
- When you want to verify HTTP status codes, response structure, and headers
- After Phase 1 smoke test has identified the API routes in use

## How to Discover API Endpoints

```javascript
// Check XHR/Fetch calls during normal usage — open DevTools > Network > Filter: Fetch/XHR
// Look for patterns: /api/*, /v1/*, /events/*, /auth/*

// Also check for OpenAPI docs (common paths):
// /docs        (FastAPI Swagger UI)
// /redoc       (FastAPI ReDoc)
// /api/schema  (Django REST)
// /openapi.json
```

## Test Categories

### Category 1: HTTP Status Codes (Happy Path)

| Method | Scenario | Expected Status |
|--------|----------|----------------|
| GET | Fetch existing resource | `200 OK` |
| POST | Create valid resource | `201 Created` |
| PUT/PATCH | Update existing resource | `200 OK` |
| DELETE | Delete existing resource | `200 OK` or `204 No Content` |

```javascript
// Test via browser console fetch()
const r = await fetch('/api/events', {
  method: 'POST',
  headers: {'Content-Type': 'application/json'},
  body: JSON.stringify({name: 'Test', start_at: '2026-06-01T09:00', capacity: 50})
});
console.log(r.status, await r.json());
```

### Category 2: HTTP Status Codes (Error Path)

| Test Case | Expected Status | Wrong if... |
|-----------|----------------|-------------|
| Resource not found | `404 Not Found` | Returns `200` with empty body |
| Unauthorized request | `401 Unauthorized` | Returns `200` with empty data |
| Insufficient permissions | `403 Forbidden` | Returns `401` |
| Invalid payload (missing fields) | `422 Unprocessable Entity` or `400 Bad Request` | Returns `200` or `500` |
| Server error | `500 Internal Server Error` | Should never be triggered by normal input |

### Category 3: Request Validation

For every POST/PUT endpoint, test:

| ID | Payload | Expected |
|----|---------|---------|
| V01 | Missing required field | `422` with field name in error |
| V02 | Wrong data type (string where int expected) | `422` |
| V03 | Value out of range (negative capacity) | `422` or `400` |
| V04 | Empty string `""` on required string field | `422` |
| V05 | Null value on required field | `422` |
| V06 | Extremely large string (10,000+ chars) | `422` or `400` — not `500` |
| V07 | Invalid UUID format in URL param | `422` or `404` |
| V08 | SQL injection in JSON body | Sanitized — `422` or stored as literal string |
| V09 | XSS payload in text field | Stored escaped — script never executes |

### Category 4: Authentication & Authorization on API

| Test Case | Request | Expected |
|-----------|---------|---------|
| No auth token/cookie | `GET /api/admin-only` | `401 Unauthorized` |
| Invalid token | `Authorization: Bearer invalid123` | `401 Unauthorized` |
| Expired token | Use an old JWT | `401 Unauthorized` |
| Valid token, wrong role | Employee token on admin endpoint | `403 Forbidden` |
| Another user's resource | GET `/api/events/{other_user_event_id}` | `403` or `404` |

### Category 5: Response Body Validation

For each API response, verify:

```javascript
const data = await (await fetch('/api/events')).json();

// Check structure
console.assert(Array.isArray(data) || typeof data === 'object', 'Response should be array or object');

// Check no sensitive fields leaked
const hasPassword = JSON.stringify(data).toLowerCase().includes('password');
console.assert(!hasPassword, 'Response should not contain password field');

// Check expected fields present
const event = data[0];
console.assert(event.id, 'Event should have id');
console.assert(event.name, 'Event should have name');
```

Fields that should NEVER appear in responses:
- `password`, `password_hash`, `hashed_password`
- `secret_key`, `api_key`
- Internal database IDs used for other tables

### Category 6: Security Headers

```javascript
// Check response headers
const r = await fetch('/');
const headers = Object.fromEntries(r.headers.entries());

// Desired security headers (not all may be present, just observe):
console.log('X-Content-Type-Options:', headers['x-content-type-options']); // should be 'nosniff'
console.log('X-Frame-Options:', headers['x-frame-options']);               // should be 'DENY' or 'SAMEORIGIN'
console.log('Strict-Transport-Security:', headers['strict-transport-security']);
console.log('Content-Security-Policy:', headers['content-security-policy']);
```

**Classification**: Missing security headers = `ℹ️ INFO` (not a bug for most small apps, worth noting)

### Category 7: CORS (if API is accessed cross-origin)

```javascript
// Check CORS headers
const r = await fetch('/api/events', {method: 'OPTIONS'});
console.log('Access-Control-Allow-Origin:', r.headers.get('access-control-allow-origin'));
// Should NOT be '*' if the API handles authenticated requests
```

### Category 8: Rate Limiting (if applicable)

```javascript
// Send 20 rapid requests and observe response
const results = await Promise.all(
  Array.from({length: 20}, () => fetch('/api/login', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({email: 'test@x.com', password: 'wrong'})
  }).then(r => r.status))
);
console.log('Status codes:', [...new Set(results)]);
// If 429 appears → rate limiting is in place ✅
// If all 200/401 → no rate limiting (note as ℹ️ INFO)
```

### Category 9: Business Logic via API

These are bugs that automated tools often miss (OWASP-inspired):

| Test Case | How to Test | Potential Bug |
|-----------|-------------|--------------|
| Register for full event | POST to /register when capacity = 0 | Over-registration allowed |
| Register twice for same event | POST /register twice with same user | Duplicate allowed |
| Create event in the past | POST with `start_at = "2020-01-01"` | No warning or validation |
| Delete event with attendees | DELETE event that has registered users | No cascade warning |
| Modify another user's data | PATCH `/api/events/{other_user_event}` | IDOR — data modified |

## Output Format

```markdown
## API Test Results

### Endpoint Coverage
| Endpoint | Method | Auth Required | Tested |
|----------|--------|--------------|--------|
| /api/events | GET | ✅ Yes | ✅ |
| /api/events | POST | ✅ Yes | ✅ |
| /api/events/{id} | DELETE | ✅ Yes | ✅ |

### Status Code Validation
| ID | Endpoint | Input | Expected | Actual | Pass? |
|----|----------|-------|---------|--------|-------|
| SC01 | GET /api/events/fake-id | Invalid UUID | 422 | 422 | ✅ |
| SC02 | POST /api/events (empty body) | `{}` | 422 | 422 | ✅ |
| SC03 | GET /api/admin-only (no auth) | — | 401/403 | 401 | ✅ |

### Response Body Issues
| Endpoint | Issue | Classification |
|----------|-------|----------------|
| None found | — | ✅ |

### Security Headers
| Header | Present | Value |
|--------|---------|-------|
| X-Content-Type-Options | ❌ No | — |
| X-Frame-Options | ❌ No | — |

### Business Logic
| Test | Result | Classification |
|------|--------|----------------|
| Past date accepted | ✅ Accepted without warning | ❌ FAIL |
| Double registration | Blocked | ✅ PASS |
```

## References
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [OWASP WSTG - Input Validation Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/)
- [REST API Testing Checklist — Ministry of Testing](https://www.ministryoftesting.com)
