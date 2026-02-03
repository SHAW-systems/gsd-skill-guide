# Plan Template

## PLAN.md Structure

```markdown
---
phase: "01"
plan: "01"
wave: 1
status: pending
requirements:
  - REQ-001
  - REQ-002
must_haves:
  - key_artifact: "Description of what must be true"
  - another_artifact: "Another required outcome"
---

# Phase 01, Plan 01: [Descriptive Name]

## Objective
[1-2 sentences describing what this plan delivers]

## Context
[Key information executor needs - user decisions, constraints, relevant prior work]

## Tasks

<tasks>

<task type="auto">
  <name>Task 1: [Action-Oriented Name]</name>
  <files>
    path/to/file1.ext
    path/to/file2.ext
  </files>
  <action>
    [Detailed implementation instructions]

    1. Create [specific component/function]
       - Use [specific library/pattern]
       - Handle [specific edge cases]

    2. Implement [specific logic]
       - [Exact behavior]
       - [Error handling approach]

    3. Wire up [connections]
       - [How components connect]
  </action>
  <verify>
    [Executable verification]

    ```bash
    npm test -- --grep "feature"
    # or
    curl -X POST http://localhost:3000/api/endpoint
    ```
  </verify>
  <done>
    [Observable acceptance criteria]

    - [Specific behavior 1]
    - [Specific behavior 2]
    - [Measurable outcome]
  </done>
</task>

<task type="auto">
  <name>Task 2: [Action-Oriented Name]</name>
  <files>
    path/to/file3.ext
  </files>
  <action>
    [Detailed implementation instructions]
  </action>
  <verify>
    [Executable verification]
  </verify>
  <done>
    [Observable acceptance criteria]
  </done>
</task>

<task type="checkpoint:human-verify">
  <name>Task 3: [Verification Name]</name>
  <files>
    [Files to review]
  </files>
  <action>
    [What to present to user for verification]
  </action>
  <verify>
    User confirms:
    - [Visual appearance correct]
    - [Interaction behavior correct]
    - [Edge cases handled]
  </verify>
  <done>
    User approval received
  </done>
</task>

</tasks>

## Success Criteria
- [ ] [Phase requirement 1 is satisfied]
- [ ] [Phase requirement 2 is satisfied]
- [ ] [All must-haves verified]
```

## Task Type Examples

### Auto Task (Most Common)
```xml
<task type="auto">
  <name>Task 1: Create User Authentication API</name>
  <files>
    src/app/api/auth/login/route.ts
    src/app/api/auth/register/route.ts
    src/lib/auth.ts
  </files>
  <action>
    1. Create auth utility (src/lib/auth.ts)
       - hashPassword(password: string): Promise<string> using bcrypt, 10 rounds
       - verifyPassword(password: string, hash: string): Promise<boolean>
       - createToken(userId: string): string using jose, HS256, 15min expiry
       - verifyToken(token: string): { userId: string } | null

    2. Create login route (src/app/api/auth/login/route.ts)
       - POST handler accepting { email: string, password: string }
       - Validate with zod schema
       - Find user by email using Prisma
       - Verify password hash
       - Return { token, user: { id, email } } on success
       - Return 401 { error: "Invalid credentials" } on failure

    3. Create register route (src/app/api/auth/register/route.ts)
       - POST handler accepting { email, password, name }
       - Validate: email format, password min 8 chars
       - Check email uniqueness
       - Hash password, create user
       - Return { user: { id, email, name } } on success
       - Return 400 with validation errors on failure
  </action>
  <verify>
    # Test registration
    curl -X POST http://localhost:3000/api/auth/register \
      -H "Content-Type: application/json" \
      -d '{"email":"test@example.com","password":"Test1234","name":"Test"}'

    # Test login
    curl -X POST http://localhost:3000/api/auth/login \
      -H "Content-Type: application/json" \
      -d '{"email":"test@example.com","password":"Test1234"}'

    # Test invalid login
    curl -X POST http://localhost:3000/api/auth/login \
      -H "Content-Type: application/json" \
      -d '{"email":"test@example.com","password":"wrong"}'
  </verify>
  <done>
    - POST /api/auth/register creates user, returns 201 with user object
    - POST /api/auth/login returns 200 with token for valid credentials
    - POST /api/auth/login returns 401 for invalid credentials
    - Passwords are hashed (not stored plaintext)
    - Tokens are valid JWTs with userId claim
  </done>
</task>
```

### Human Verify Checkpoint
```xml
<task type="checkpoint:human-verify">
  <name>Task 3: Verify Login UI</name>
  <files>
    src/app/login/page.tsx
    src/components/LoginForm.tsx
  </files>
  <action>
    Present login page to user for visual verification:
    1. Navigate to /login
    2. Show form layout and styling
    3. Demonstrate validation behavior
    4. Show error states
    5. Show success redirect
  </action>
  <verify>
    User confirms:
    - Form appears centered and styled correctly
    - Validation messages show inline
    - Submit button shows loading state
    - Successful login redirects to dashboard
    - Error messages are clear and helpful
  </verify>
  <done>
    User provides explicit approval of UI/UX
  </done>
</task>
```

### Decision Checkpoint
```xml
<task type="checkpoint:decision">
  <name>Task 2: Choose State Management</name>
  <files>N/A - decision point</files>
  <action>
    Present options to user:

    Option A: React Context + useReducer
    - Pros: No additional dependencies, simple for small state
    - Cons: Prop drilling for deeply nested components

    Option B: Zustand
    - Pros: Minimal boilerplate, great DevTools, easy persistence
    - Cons: Additional 3KB dependency

    Option C: Jotai
    - Pros: Atomic model fits React mental model
    - Cons: Learning curve for team

    Recommendation: Option B (Zustand) based on project scope
  </action>
  <verify>
    User selects option and provides any additional constraints
  </verify>
  <done>
    Decision recorded in CONTEXT.md for future reference
  </done>
</task>
```

### Human Action Checkpoint (Rare)
```xml
<task type="checkpoint:human-action">
  <name>Task 1: Configure Stripe Dashboard</name>
  <files>N/A - external action</files>
  <action>
    User must complete in Stripe Dashboard:

    1. Go to https://dashboard.stripe.com/apikeys
    2. Copy Publishable key → set as NEXT_PUBLIC_STRIPE_KEY
    3. Copy Secret key → set as STRIPE_SECRET_KEY
    4. Go to Webhooks → Add endpoint
    5. URL: https://yourdomain.com/api/webhooks/stripe
    6. Select events: checkout.session.completed, customer.subscription.*
    7. Copy Webhook signing secret → set as STRIPE_WEBHOOK_SECRET

    Add to .env.local:
    ```
    NEXT_PUBLIC_STRIPE_KEY=pk_test_...
    STRIPE_SECRET_KEY=sk_test_...
    STRIPE_WEBHOOK_SECRET=whsec_...
    ```
  </action>
  <verify>
    Run verification:
    ```bash
    node -e "console.log('Stripe keys:', !!process.env.STRIPE_SECRET_KEY)"
    ```
  </verify>
  <done>
    Environment variables set and verified
  </done>
</task>
```

## Wave Organization

```xml
<plan>
  <!-- Wave 1: Independent tasks, can run in parallel -->
  <wave number="1">
    <task type="auto">
      <name>Task 1: Create database schema</name>
      ...
    </task>
    <task type="auto">
      <name>Task 2: Create API types</name>
      ...
    </task>
  </wave>

  <!-- Wave 2: Depends on Wave 1 completion -->
  <wave number="2">
    <task type="auto">
      <name>Task 3: Implement API routes</name>
      ...
    </task>
  </wave>

  <!-- Wave 3: Depends on Wave 2 -->
  <wave number="3">
    <task type="auto">
      <name>Task 4: Create UI components</name>
      ...
    </task>
    <task type="checkpoint:human-verify">
      <name>Task 5: Verify complete feature</name>
      ...
    </task>
  </wave>
</plan>
```
