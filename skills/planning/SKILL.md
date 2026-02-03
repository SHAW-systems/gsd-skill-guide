---
name: planning
description: "How to create atomic task plans with XML structure. Use when preparing work for execution, whether for full phases or quick tasks."
---

# Planning

## The Planning Principle

> "Plans are executable prompts, not documents transformed into prompts."

A plan must be specific enough that a fresh Claude instance can execute it without clarifying questions. Vague tasks cause executor confusion, wasted context, and poor results.

## When to Plan

```
IF task affects > 3 files:
    Full plan required
ELSE IF task requires design decisions:
    Full plan required
ELSE IF task is routine/known pattern:
    Quick plan (1-3 tasks)
ELSE IF task is trivial (< 5 min, < 3 files):
    Execute inline, no plan needed
```

## The Planning Workflow

```
CONTEXT.md → RESEARCH (optional) → PLAN → VERIFY → EXECUTE
     ↓              ↓                ↓        ↓
   User          Domain          Task      Quality
 decisions     knowledge       breakdown    check
```

### Step 1: Load Context

Before planning, load:
- CONTEXT.md (user preferences, locked decisions)
- REQUIREMENTS.md (what must be delivered)
- ROADMAP.md (current phase objectives)
- Relevant research (if available)

### Step 2: Research (Optional)

Spawn phase researcher when:
- Implementation approach is uncertain
- Multiple valid approaches exist
- Domain-specific patterns needed

### Step 3: Create Plan

Break phase into **2-3 tasks** targeting **~50% context usage** per task.

### Step 4: Verify Plan

Spawn plan checker to validate:
- All phase requirements addressed
- Tasks are atomic and specific
- Verification steps are executable
- No missing dependencies

## Task Anatomy (XML Structure)

```xml
<task type="auto">
  <name>Task 1: [Action-Oriented Name]</name>
  <files>
    path/to/file1.ext
    path/to/file2.ext
  </files>
  <action>
    [Specific implementation instructions]
    - Exact functions to create
    - Specific patterns to use
    - Libraries and versions
    - Edge cases to handle
  </action>
  <verify>
    [Command or check to confirm completion]
    - Test command to run
    - Endpoint to call
    - Behavior to observe
  </verify>
  <done>
    [Acceptance criteria - measurable state]
    - Specific observable outcome
    - Not "it works" but "returns X when given Y"
  </done>
</task>
```

## Task Types

| Type | Meaning | When to Use |
|------|---------|-------------|
| `type="auto"` | Claude executes independently | Most tasks |
| `type="checkpoint:human-verify"` | User confirms automated work | Visual/UX validation |
| `type="checkpoint:decision"` | User makes implementation choice | Architecture decisions |
| `type="checkpoint:human-action"` | Manual step required | External service setup, ~1% of tasks |

## Specificity Requirements

### The Autonomous Execution Test

> "Could another Claude instance execute this without clarifying questions?"

If no, the task is too vague.

### Vague vs Specific Examples

| Vague (Fails) | Specific (Passes) |
|---------------|-------------------|
| "Add authentication" | "Add JWT auth with refresh rotation using jose library, store in httpOnly cookie, 15min access/7day refresh" |
| "Handle errors" | "Wrap API calls in try/catch, return {error: string, code: number} on 4xx/5xx, show toast via sonner on client" |
| "Create user model" | "Create User model with fields: id (uuid), email (unique), passwordHash (string), createdAt (timestamp), updatedAt (timestamp). Use Prisma with PostgreSQL." |
| "Add form validation" | "Add zod schema for signup form: email (valid email format), password (min 8 chars, 1 uppercase, 1 number), name (2-50 chars). Show inline errors on blur." |

### Required Specificity Checklist

- [ ] Exact files to create/modify
- [ ] Specific libraries and versions
- [ ] Function signatures and return types
- [ ] Error handling approach
- [ ] Edge cases to handle
- [ ] Verification command/check

## Plan Size Guidelines

### The 2-3 Task Rule

Each plan should contain **2-3 tasks maximum**. This ensures:
- Fresh context per task
- Atomic commits per task
- Easy rollback if issues arise

### When to Split Plans

```
IF plan has > 3 tasks:
    Split into multiple plans
IF task affects > 5 files:
    Consider breaking into subtasks
IF task has multiple independent parts:
    Separate into parallel tasks
```

### Wave-Based Organization

Tasks with dependencies are organized into waves:

```xml
<plan>
  <wave number="1">
    <task>...</task>  <!-- Can run in parallel -->
    <task>...</task>  <!-- Can run in parallel -->
  </wave>
  <wave number="2">
    <task>...</task>  <!-- Depends on wave 1 -->
  </wave>
</plan>
```

## Verification Strategy

### Verification Happens AFTER Automation

```
1. Claude implements (action)
2. Claude runs verification (verify)
3. Result matches criteria (done)
```

### Types of Verification

| Type | Example |
|------|---------|
| Command | `npm test -- --grep "auth"` |
| API call | `curl -X POST /api/auth/login -d '{"email":"test@test.com"}'` |
| File check | `ls -la src/components/AuthForm.tsx` |
| Build | `npm run build && echo "Success"` |
| Type check | `npx tsc --noEmit` |

### Acceptance Criteria Format

Write as **observable states**, not descriptions:

```xml
<done>
  POST /api/auth/login with valid credentials returns:
  - 200 status
  - JSON body with { token: string, user: { id, email } }
  - Set-Cookie header with httpOnly refresh token

  POST /api/auth/login with invalid credentials returns:
  - 401 status
  - JSON body with { error: "Invalid credentials" }
</done>
```

NOT: "Login endpoint works correctly"

## Goal-Backward Planning

### The Process

1. **State the outcome** (not the task)
   - "Working chat interface" not "Build chat component"

2. **Derive observable truths**
   - User sees messages in real-time
   - User can send messages
   - Messages persist across sessions

3. **Derive required artifacts**
   - Message component
   - WebSocket connection
   - Message API route
   - Database model

4. **Identify critical wiring**
   - Input → API → Database → WebSocket → Display

### Must-Haves Frontmatter

Plans include must-haves that prevent incomplete implementations:

```yaml
must_haves:
  - message_display: "Messages render with sender, content, timestamp"
  - message_send: "Input submits via WebSocket, clears on success"
  - message_persist: "Messages load from database on page refresh"
  - realtime_update: "New messages appear without page refresh"
```

## Quick Mode Planning

For self-contained tasks that don't need full phase planning:

```
Characteristics:
- 1-3 focused, atomic tasks
- ~30% context target (simple)
- Lives in .planning/quick/
- Numbered sequentially (001, 002...)
- Updates STATE.md "Quick Tasks" table

Use when:
- You know exactly what to do
- Task is isolated (no cross-cutting concerns)
- No research or verification needed
```

## Common Planning Mistakes

### Over-Scoped Tasks
**Problem**: Single task tries to do too much
**Fix**: Break into 2-3 atomic tasks

### Under-Specified Actions
**Problem**: "Implement the feature"
**Fix**: Exact steps, libraries, patterns, edge cases

### Missing Verification
**Problem**: No way to confirm task completion
**Fix**: Runnable command or observable check

### Implicit Dependencies
**Problem**: Task assumes prior work exists
**Fix**: Explicit wave ordering or dependency notes

### Technology Assumptions
**Problem**: "Use the database" (which one?)
**Fix**: Explicit stack (Prisma + PostgreSQL, Drizzle + SQLite, etc.)
