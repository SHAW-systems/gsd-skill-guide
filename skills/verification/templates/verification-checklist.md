# Verification Checklist Template

## Pre-Verification Setup

```bash
# Ensure latest code
git pull origin main

# Start development server
npm run dev

# Run type check
npm run typecheck

# Run linter
npm run lint
```

## Automated Verification Checklist

### Build Verification
- [ ] `npm run build` completes without errors
- [ ] `npm run typecheck` passes
- [ ] `npm run lint` passes (or only warnings)
- [ ] `npm test` passes (if tests exist)

### API Route Verification

```bash
# Template for each route
curl -X [METHOD] http://localhost:3000/api/[route] \
  -H "Content-Type: application/json" \
  -d '[request body]'

# Expected: [status code] [response structure]
```

#### Example Checks
```bash
# Health check
curl http://localhost:3000/api/health
# Expected: 200 {"status": "ok"}

# Auth endpoints
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Test1234"}'
# Expected: 201 {"user": {"id": "...", "email": "..."}}

curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@test.com","password":"Test1234"}'
# Expected: 200 {"token": "..."}
```

### Database Verification

```bash
# Check migrations applied
npx prisma migrate status

# Check data exists (example)
npx prisma studio
# Or via SQL
sqlite3 prisma/dev.db "SELECT * FROM User LIMIT 5;"
```

## Three-Level Artifact Verification

### For Each Critical Artifact

```markdown
## [Artifact Name]
File: `path/to/artifact.ext`

### Level 1: Existence
- [ ] File exists at expected path
- [ ] File has content (not empty)

### Level 2: Substance
- [ ] No TODO/FIXME comments for critical code
- [ ] No empty handlers or placeholder returns
- [ ] Logic is implemented (not stubbed)
- [ ] Error handling present
- [ ] Edge cases considered

### Level 3: Wiring
- [ ] Imported in other files: [list files]
- [ ] Called/rendered in: [list locations]
- [ ] Connected to: [API/DB/other systems]
```

## Observable Truth Verification

### Template

```markdown
## [Feature Name]

### Truth: [Observable statement]
**Verify**: [How to test]
**Result**: [ ] PASS / [ ] FAIL
**Evidence**: [Screenshot/output/log]

### Example:

## User Authentication

### Truth: User can create account with email and password
**Verify**: POST /api/auth/register with valid data returns 201
**Result**: [x] PASS
**Evidence**:
```json
{"user":{"id":"abc123","email":"test@test.com","createdAt":"..."}}
```

### Truth: Invalid email shows validation error
**Verify**: POST /api/auth/register with "bad-email" returns 400
**Result**: [x] PASS
**Evidence**:
```json
{"error":"Invalid email format"}
```
```

## Stub Detection Scan

Run these commands and review results:

```bash
# Find incomplete implementations
grep -rn "TODO\|FIXME\|XXX\|HACK" src/

# Find empty handlers
grep -rn "() => {}\|function.*{}" src/ | grep -v "test\|spec"

# Find placeholder returns
grep -rn "return null\|return undefined\|return {}" src/

# Find console-only functions
grep -rn "console.log" src/ | grep -v "debug\|test"

# Find unused exports
npx ts-unused-exports tsconfig.json
```

## Integration Verification

### Database ↔ API
- [ ] API routes can read from database
- [ ] API routes can write to database
- [ ] Transactions work correctly
- [ ] Foreign keys enforced

### API ↔ Frontend
- [ ] Frontend can call API routes
- [ ] Responses are correctly parsed
- [ ] Errors are handled gracefully
- [ ] Loading states are shown

### Auth ↔ Protected Routes
- [ ] Unauthenticated users redirected
- [ ] Authenticated users access protected content
- [ ] Tokens/sessions expire correctly
- [ ] Logout clears all auth state

## Human Verification Items

Items requiring manual review:

### Visual/UI
- [ ] Layout matches design specifications
- [ ] Responsive at mobile/tablet/desktop
- [ ] Colors match brand guidelines
- [ ] Typography is readable
- [ ] Spacing is consistent

### UX/Interaction
- [ ] Forms provide clear validation
- [ ] Loading states are shown
- [ ] Error messages are helpful
- [ ] Success feedback is clear
- [ ] Navigation is intuitive

### Performance
- [ ] Page loads quickly (< 3s)
- [ ] No visible jank/lag
- [ ] Images are optimized
- [ ] Large lists scroll smoothly

## Gap Documentation Template

```markdown
## Gap Report

### GAP-[XXX]: [Short description]
- **Artifact**: `path/to/file.ext`
- **Level Failed**: 1 (existence) / 2 (substance) / 3 (wiring)
- **Issue**: [Detailed description of what's wrong]
- **Expected**: [What should be true]
- **Actual**: [What is currently true]
- **Fix Required**: [Specific action to close gap]
```

## Verification Summary Template

```markdown
# Verification Summary

## Phase: [XX]
## Date: [YYYY-MM-DD]
## Status: PASS / PARTIAL / FAIL

## Quick Stats
- Artifacts Verified: [X/Y]
- Level 1 (Existence): [X/Y]
- Level 2 (Substance): [X/Y]
- Level 3 (Wiring): [X/Y]
- Gaps Found: [N]
- Critical Gaps: [N]

## Observable Truths
- [X/Y] truths verified
- [List any failed truths]

## Gaps
[List gaps with priorities]

## Human Verification Needed
[List items requiring manual review]

## Recommendation
- [ ] Proceed to next phase
- [ ] Close gaps first
- [ ] Major rework needed
```
