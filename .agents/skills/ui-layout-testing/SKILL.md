---
name: ui-layout-testing
description: Test the user interface for broken layouts, text overflow, and hidden buttons across viewports 1920×1080, 1366×768, and 375×812 (mobile). Use when you need to verify the UI renders correctly at standard screen sizes.
---

# UI & Layout Testing

You are a QA engineer specializing in visual correctness. Your goal: confirm the app looks right and remains usable at every standard screen size — with special focus on desktop 1080p.

## When to Use This Skill

- When evaluating the criterion "UI renders correctly on 1080p without broken layout"
- When testing with extreme content lengths (100+ character names)
- When verifying responsive behavior on mobile viewports

## Viewports to Test

| Name | Resolution | Priority |
|------|-----------|----------|
| Desktop Full HD | 1920×1080 | 🔴 Required |
| Desktop HD | 1366×768 | 🟡 Recommended |
| Mobile | 375×812 | 🟡 Recommended |

## Checklist Per Viewport

### Overall Layout
- [ ] No unexpected horizontal scrollbar
- [ ] Header/navbar is intact — no broken or overlapping elements
- [ ] Footer sits at the correct position (not floating in the middle)
- [ ] Sidebar collapses correctly on mobile

### Typography & Text
- [ ] Text does not overflow its container
- [ ] Long names (100+ characters) are handled: truncated with ellipsis OR wrapped cleanly
- [ ] Font sizes are readable (≥ 12px desktop, ≥ 14px mobile)

### Data Display (Cards, Tables, Lists)
- [ ] Card grid columns break at the right breakpoints
- [ ] Long cell content does not destroy table column widths
- [ ] Empty state ("no records found") displays correctly and is centered

### Buttons & Interactive Elements
- [ ] No action button is hidden under another element
- [ ] Buttons have sufficient click target size on mobile (≥ 44×44px)
- [ ] Dropdowns and modals don't overflow the viewport

### Forms
- [ ] Labels align correctly with their inputs
- [ ] Error messages appear in the right location, don't overlap other elements
- [ ] Submit button is visible without excessive scrolling

## How to Resize the Viewport (in browser subagent)

```
# Desktop — 1920×1080
browser_resize_window(width=1920, height=1080)

# Mobile — 375×812
browser_resize_window(width=375, height=812)

# IMPORTANT: Wait 1–2 seconds after resizing before screenshotting
# to allow the browser to re-render the layout.
```

## ⚠️ Critical Test: Extremely Long Name + XSS Payload

This is a confirmed bug pattern. Always run this test on any card-based UI:

**Create a record with this name:**
```
<script>alert('XSS')</script>Test Event Very Long Name AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
```

**Then check the card view:**
- Does the title overflow the card horizontally?
- Are action buttons (Edit, Delete, Checklist) still visible or pushed off-screen?
- Are the buttons stacked vertically instead of inline?

**Classification**:
- Buttons hidden or unusable → `⚠️ Medium` — UI broken for that record
- Text overflows but buttons still work → `ℹ️ Minor`
- XSS script executes → `❌ Critical` (should be caught by security testing)

## Common Layout Bug Patterns

| Bug | Symptom | Likely Cause | Fix |
|-----|---------|-------------|-----|
| Text overflow | Title runs past card boundary | Missing `overflow: hidden` or `word-break: break-word` | Add `overflow: hidden; text-overflow: ellipsis` |
| Broken grid | Columns stack unexpectedly | Missing `flex-wrap` or breakpoint | Check CSS media queries |
| Hidden buttons | Action buttons not visible | z-index or overflow issue | Check `overflow: hidden` on parent |
| Modal out of viewport | Dialog appears off-screen | Fixed positioning without max-height | Add `max-height: 90vh; overflow-y: auto` |

## Required Output Format

```markdown
## UI Layout Test Results

### 1920×1080 Desktop
| Page | Layout OK? | Issue Description |
|------|-----------|------------------|
| Dashboard | ✅ | None |
| Event list (normal) | ✅ | None |
| Event list (long name) | ⚠️ | Card overflow — action buttons pushed off-screen |
| Create Event form | ✅ | None |
| Calendar | ✅ | None |
| Audit Logs | ✅ | None |

### 375×812 Mobile
| Page | Layout OK? | Issue Description |
|------|-----------|------------------|
| Dashboard | ✅ | Sidebar collapses correctly |
| Event list | ✅ | Single-column layout OK |

### Bugs Found
| Severity | Page | Description | Fix Suggestion |
|----------|------|-------------|----------------|
| Medium | Manage Events | Card layout breaks with 150+ char name — buttons pushed off-screen | CSS: `overflow: hidden; text-overflow: ellipsis` on title |
```
