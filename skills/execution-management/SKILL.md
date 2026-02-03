---
name: execution-management
description: "How to spawn executors, monitor progress, handle failures, and maintain quality during task execution. Use during the execute phase of any GSD workflow."
---

# Execution Management

## The Execution Principle

> "Each executor gets a fresh context with only what it needs. The orchestrator coordinates but never executes."

Execution quality depends on:
1. Fresh context per task (no degradation)
2. Atomic commits (easy rollback)
3. Clear deviation handling (predictable behavior)
4. Proper checkpoint management (human-in-loop when needed)

## Execution Patterns

### Pattern 1: Sequential Execution
```
Task 1 → Commit → Task 2 → Commit → Task 3 → Commit
```
Use when tasks have dependencies within a plan.

### Pattern 2: Parallel Execution
```
Wave 1: [Task A, Task B, Task C] → all run simultaneously
         ↓
Wave 2: [Task D] → runs after Wave 1 completes
```
Use when tasks are independent within a wave.

### Pattern 3: Checkpoint-Based
```
Task 1 → Commit → CHECKPOINT → User Input → Task 2 → Commit
```
Use when human verification or decision is required.

## Spawning Executors

### Single Executor Spawn
```
Spawn executor with:
- Plan content (inline or file reference)
- Relevant source files only
- Model profile (opus/sonnet/haiku)

Executor returns:
- Completion status
- Commit hashes
- Any deviations made
- Checkpoint triggers (if any)
```

### Parallel Executor Spawn
```
Spawn multiple executors in single operation:
- Each gets independent plan/task
- Each has fresh context
- All run concurrently
- Wait for all to complete
- Collect results together
```

### What to Include in Executor Context

| Include | Exclude |
|---------|---------|
| Specific PLAN.md for this task | Other plans |
| Source files being modified | Unrelated source files |
| Type definitions needed | Full codebase dump |
| CONTEXT.md (user preferences) | Research files |
| Relevant STATE.md sections | Full project history |

## Deviation Handling

Executors follow strict deviation rules:

### Auto-Fix (No Permission Needed)

| Deviation | Example | Action |
|-----------|---------|--------|
| Bug fix | Wrong SQL query, logic error | Fix and document |
| Security fix | Missing input validation, XSS | Fix and document |
| Missing critical code | No error handling, null checks | Add and document |
| Blocking issue | Wrong import path, missing dep | Fix and continue |

### Escalate (Stop and Ask)

| Deviation | Example | Action |
|-----------|---------|--------|
| Architecture change | New database table | Stop, return to orchestrator |
| Library change | Switch from X to Y | Stop, return to orchestrator |
| Scope expansion | "Should also add feature Z" | Stop, return to orchestrator |
| Unclear requirement | Multiple valid interpretations | Stop, return to orchestrator |

### Decision Tree for Deviations

```
Deviation detected:
    ↓
Is it a bug/security/blocker?
    YES → Auto-fix, document in SUMMARY.md
    NO ↓
Does it change architecture?
    YES → STOP, escalate to user
    NO ↓
Does it expand scope?
    YES → STOP, escalate to user
    NO ↓
Is the requirement unclear?
    YES → STOP, ask for clarification
    NO → Continue execution
```

## Checkpoint Handling

### Human-Verify Checkpoint

```
1. Executor completes automated work
2. Executor prepares verification artifacts
3. Executor returns control to orchestrator
4. Orchestrator presents to user
5. User confirms or requests changes
6. IF changes needed:
     Spawn fresh executor with feedback
   ELSE:
     Mark checkpoint passed, continue
```

### Decision Checkpoint

```
1. Executor reaches decision point
2. Executor prepares options with pros/cons
3. Returns control to orchestrator
4. Orchestrator presents options to user
5. User makes selection
6. Record decision in CONTEXT.md
7. Spawn fresh executor with decision
```

### Human-Action Checkpoint

```
1. Executor identifies required manual action
2. Provides exact steps for user
3. Returns control to orchestrator
4. User performs manual action
5. User signals completion
6. Spawn fresh executor to verify and continue
```

## Commit Protocol

### Per-Task Atomic Commits

Every task completion = one commit:

```bash
# Format
{type}({phase}-{plan}): {description}

# Examples
feat(01-01): add user authentication API
fix(01-02): correct password validation logic
docs(01-03): add API documentation
```

### Commit Process

```
1. Identify modified files via git status
2. Stage files individually (never bulk add)
3. Commit with conventional format
4. Record commit hash in execution log
```

### What NOT to Commit

- Environment files (.env)
- Credentials or secrets
- Node modules / dependencies
- Build artifacts
- IDE settings

## Monitoring Execution

### Progress Indicators

Track these for each executor:

| Metric | Meaning |
|--------|---------|
| Tasks completed | N of M tasks done |
| Current task | What's being worked on |
| Deviations | Auto-fixes made |
| Blockers | Issues requiring escalation |
| Time elapsed | Execution duration |

### Executor Health Signals

| Signal | Meaning | Action |
|--------|---------|--------|
| Task completing normally | Healthy | Continue |
| Auto-fix applied | Minor issue | Log, continue |
| Checkpoint triggered | Needs input | Handle, resume |
| Escalation returned | Architecture issue | User decision needed |
| Authentication error | Blocked | Human action required |
| Repeated failures | Unhealthy | Debug or abort |

## Failure Recovery

### Task Failure

```
IF task fails:
    1. Capture error details
    2. Check if auto-fixable
    IF auto-fixable:
        Apply fix, retry task
    ELSE:
        Return to orchestrator with:
        - Error description
        - Attempted actions
        - Suggested fix approach
```

### Executor Crash

```
IF executor crashes/times out:
    1. Check git status for partial work
    2. Commit any completed tasks
    3. Spawn fresh executor for remaining tasks
    4. If repeated crashes, escalate to user
```

### Authentication Errors

```
IF 401/403 error:
    1. Stop immediately
    2. Return to orchestrator
    3. Provide exact CLI commands needed
    4. Wait for human action
    5. Verify credentials work
    6. Resume with fresh executor
```

## Post-Execution Artifacts

### SUMMARY.md

Generated after plan completion:

```markdown
# Plan Execution Summary

## Completed Tasks
- Task 1: [name] - commit abc123
- Task 2: [name] - commit def456

## Deviations
- [Deviation 1]: [what was changed and why]
- [Deviation 2]: [what was changed and why]

## Files Modified
- path/to/file1.ext
- path/to/file2.ext

## Notes
[Any important observations for future work]
```

### STATE.md Update

After execution:
- Update progress indicators
- Record decisions made
- Note any blockers encountered
- Update phase status

## Quality Maintenance

### Pre-Execution Checks

Before spawning executor:
- [ ] Plan is verified
- [ ] Dependencies are met
- [ ] Required context is gathered
- [ ] Model profile is appropriate

### During Execution

- Fresh context per task
- Atomic commits after each task
- Deviations documented immediately
- Checkpoints handled properly

### Post-Execution Checks

- [ ] All tasks committed
- [ ] SUMMARY.md generated
- [ ] STATE.md updated
- [ ] No uncommitted changes
- [ ] Verification ready to run
