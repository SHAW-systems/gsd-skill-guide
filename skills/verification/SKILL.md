---
name: verification
description: "How to verify work, perform acceptance testing, and identify gaps. Use after execution to ensure goals are met, not just tasks completed."
---

# Verification

## The Verification Principle

> "Task completion ≠ goal achievement. A task marked done is not the same as functionality that works."

A file existing is not verification. Real verification confirms:
1. Artifact exists (Level 1)
2. Artifact has substance (Level 2)
3. Artifact is wired into the system (Level 3)

## Three-Level Artifact Verification

### Level 1: Existence

> "Does the file exist?"

```bash
# Check file exists
ls -la path/to/expected/file.ext

# Check directory exists
ls -la path/to/expected/directory/
```

Level 1 passing means: The artifact was created.

### Level 2: Substance

> "Does it contain real implementation or just stubs?"

Check for red flags:
- TODO/FIXME comments
- Empty returns (`return null`, `return {}`, `return []`)
- Placeholder text ("Lorem ipsum", "Example content")
- Minimal handlers (`onClick={() => {}}`)
- Console.log-only functions

```
Level 2 Questions:
- Does the function have actual logic?
- Are all code paths implemented?
- Are edge cases handled?
- Is error handling present?
```

Level 2 passing means: The artifact does something real.

### Level 3: Wiring

> "Is it actually connected and used in the system?"

```
Level 3 Questions:
- Is the component rendered anywhere?
- Is the API route accessible?
- Is the function called from other code?
- Are database queries using the model?
- Is the hook imported and used?
```

Level 3 passing means: The artifact participates in the system.

### Verification Matrix

| Artifact | L1: Exists | L2: Substance | L3: Wired |
|----------|------------|---------------|-----------|
| Component | File exists | Has JSX, handlers | Rendered in page/layout |
| API route | File exists | Has logic, response | Called from frontend |
| Database model | Schema defined | Has all fields | Used in queries |
| Utility function | File exists | Has implementation | Imported and called |
| Type definition | File exists | Has complete types | Used in components |

## Goal-Backward Verification

### The Process

Instead of validating task lists, work backward from outcomes:

```
1. State the phase goal
   "Users can authenticate and maintain sessions"

2. Derive observable truths
   - User can create account
   - User can log in
   - User stays logged in across browser sessions
   - User can log out
   - Invalid credentials show error

3. Identify required artifacts
   - User model in database
   - Auth API routes
   - Login/Register UI
   - Session management
   - Protected route middleware

4. Map critical connections
   - Form → API → Database → Session → Protected Routes

5. Verify each level against actual codebase
```

### Observable Truths Format

Write as testable statements:

```
✓ User can create account with email and password
  Verify: POST /api/auth/register returns 201, creates user in DB

✓ User can log in with valid credentials
  Verify: POST /api/auth/login returns 200, sets session cookie

✓ Protected routes redirect unauthenticated users
  Verify: GET /dashboard without session redirects to /login

✓ User can log out
  Verify: POST /api/auth/logout clears session, redirects to /
```

## Stub Detection

### Common Stub Patterns

| Pattern | Example | Problem |
|---------|---------|---------|
| TODO comments | `// TODO: implement validation` | Incomplete |
| Empty handlers | `onClick={() => {}}` | No behavior |
| Placeholder returns | `return null` | No output |
| Console only | `console.log("clicked")` | No effect |
| Pass-through | `return input` | No transformation |
| Mock data only | `return [{id: 1, name: "Test"}]` | No real data |

### Substance Verification Commands

```bash
# Find TODO/FIXME comments
grep -r "TODO\|FIXME" src/

# Find empty arrow functions
grep -r "() => {}" src/

# Find placeholder returns
grep -r "return null\|return {}\|return \[\]" src/

# Find console.log only functions
grep -rA2 "function\|const.*=.*=>" src/ | grep -B1 "console.log"
```

## Wiring Verification

### Component Wiring

```bash
# Check if component is imported anywhere
grep -r "import.*ComponentName" src/

# Check if component is rendered
grep -r "<ComponentName" src/
```

### API Wiring

```bash
# Check if API route is called
grep -r "fetch.*api/route\|/api/route" src/

# Check route accessibility
curl -I http://localhost:3000/api/route
```

### Database Wiring

```bash
# Check if model is used in queries
grep -r "prisma.modelName\|Model.find\|Model.create" src/
```

## Re-Verification Mode

When VERIFICATION.md exists with gaps:

```
1. Extract failed items from previous verification
2. Focus on those items only
3. Perform full three-level checks
4. Run regression checks on previously-passed items
5. Document improvements or new regressions
```

### Regression Check

Previously passing items should still pass:

```
IF previously passed item now fails:
    Flag as REGRESSION
    Priority: Higher than new gaps
```

## Verification Report Structure

### VERIFICATION.md Format

```markdown
---
phase: "01"
verified_at: "2024-01-15T10:30:00Z"
status: pass | partial | fail
gaps:
  - id: GAP-001
    level: 2
    artifact: "src/components/LoginForm.tsx"
    issue: "Form submit handler only logs, no API call"
  - id: GAP-002
    level: 3
    artifact: "src/lib/auth.ts"
    issue: "Functions exported but never imported"
---

# Phase 01 Verification Report

## Summary
[Overall assessment of phase delivery]

## Observable Truths Checked

### User Authentication
- [x] User can create account: PASS
- [x] User can log in: PASS
- [ ] Session persists: FAIL (GAP-001)
- [x] User can log out: PASS

## Artifact Verification

### LoginForm.tsx
- [x] Level 1: EXISTS
- [ ] Level 2: STUB DETECTED - handler empty
- [ ] Level 3: NOT WIRED - no API call

### auth.ts
- [x] Level 1: EXISTS
- [x] Level 2: IMPLEMENTED
- [ ] Level 3: NOT WIRED - no imports found

## Gaps Summary

| ID | Artifact | Level | Issue |
|----|----------|-------|-------|
| GAP-001 | LoginForm.tsx | 2 | Empty handler |
| GAP-002 | auth.ts | 3 | Unused exports |

## Recommendations
[Specific actions to close gaps]

## Human Verification Required
- [ ] Visual appearance of login form
- [ ] Error message clarity
- [ ] Responsive behavior
```

## Human Verification

### When Human Verification Needed

```
Cannot programmatically verify:
- Visual appearance
- Animation smoothness
- UX flow quality
- Real-time behavior
- External integrations
- Mobile responsiveness
```

### Human Verification Checklist

```markdown
## Human Verification Required

### Visual Review
- [ ] Layout matches design
- [ ] Colors and typography correct
- [ ] Spacing and alignment proper
- [ ] Responsive at all breakpoints

### Interaction Review
- [ ] Buttons provide feedback
- [ ] Forms validate correctly
- [ ] Loading states shown
- [ ] Error states clear

### Flow Review
- [ ] User journey makes sense
- [ ] Navigation is intuitive
- [ ] Edge cases handled gracefully
```

## Gap Closure

### From Verification to Planning

Gaps feed back into planning:

```
VERIFICATION.md (gaps) → gsd-planner → GAP-PLAN.md → execution
```

### Gap Plan Structure

```xml
<task type="auto">
  <name>Close GAP-001: Wire LoginForm submit</name>
  <files>src/components/LoginForm.tsx</files>
  <action>
    Replace empty onClick with:
    1. Call POST /api/auth/login with form data
    2. Handle success: redirect to /dashboard
    3. Handle error: show error message
  </action>
  <verify>
    Submit form, verify API call made (Network tab)
    Verify redirect on success
    Verify error display on failure
  </verify>
  <done>
    Form submits to API, handles responses correctly
  </done>
</task>
```
