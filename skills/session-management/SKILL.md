---
name: session-management
description: "How to keep main context lean, when to spawn vs do inline, and how to track state across sessions. Essential for autonomous operation without context degradation."
---

# Session Management

## The Session Principle

> "Treat every session as potentially the last. Documentation must enable perfect continuation."

Autonomous operation requires:
1. Main session stays lean (30-40% context)
2. Heavy work happens in subagents
3. State persists in files, not memory
4. Any session can resume from any point

## Context Budget Management

### Main Session Budget

```
Target: 30-40% context utilization

Reserve for:
├── User interaction (questions, decisions)
├── Phase coordination (routing, spawning)
├── Error handling (recovery, re-routing)
└── State management (reading, updating)
```

### Subagent Budgets

```
Research agents: Up to 70% (complex investigation)
Planners: Up to 60% (detailed task creation)
Executors: Up to 50% (implementation + verification)
Verifiers: Up to 40% (checking + reporting)
```

### Monitoring Context Usage

Watch for these signals:

| Signal | Context Level | Action |
|--------|---------------|--------|
| Normal operation | < 40% | Continue |
| Approaching limit | 40-50% | Complete current task, consider spawning |
| At limit | 50-60% | Spawn immediately for remaining work |
| Over limit | > 60% | Emergency state save, fresh session |

## When to Spawn vs Execute Inline

### Execute Inline When

```
IF all conditions true:
    - Task takes < 5 minutes
    - Affects < 3 files
    - No complex reasoning needed
    - Main context < 30%
    - No parallel work possible
THEN: Execute inline
```

### Spawn Subagent When

```
IF any condition true:
    - Task is substantial (> 5 files)
    - Requires deep reasoning
    - Can run in parallel with other work
    - Main context approaching 40%
    - Task is specialized (research, debug)
THEN: Spawn subagent
```

### Decision Matrix

| Task Type | Inline | Spawn |
|-----------|--------|-------|
| Read single file | Yes | No |
| Edit 1-2 files (simple) | Yes | No |
| Create new feature | No | Yes |
| Research topic | No | Yes |
| Debug complex issue | No | Yes |
| Run tests | Yes | No |
| Generate documentation | No | Yes |
| Refactor component | No | Yes |

## Session Continuity

### Required State Files

These files enable session resume:

| File | Purpose | Update Frequency |
|------|---------|------------------|
| STATE.md | Decisions, progress, blockers | Every phase change |
| CONTEXT.md | User preferences | When decisions made |
| ROADMAP.md | Phase completion status | After verification |
| Current PLAN.md | Task completion status | After each task |

### Session Handoff Pattern

When session ends (planned or not):

```
1. Commit all completed work
2. Update STATE.md with:
   - Current position in workflow
   - Last completed action
   - Next intended action
   - Any blockers or notes
3. Ensure PLAN.md shows accurate task status
4. Commit state files
```

### Session Resume Pattern

When starting new session:

```
1. Read STATE.md for current position
2. Read relevant PLAN.md for task status
3. Check git log for recent commits
4. Identify next action
5. Continue from that point
```

## Parallel Session Coordination

### When to Run Parallel Sessions

```
IF work can be divided into independent streams:
    - Separate phases with no dependencies
    - Different feature areas
    - Research vs implementation
THEN: Consider parallel sessions
```

### Coordination Mechanisms

Parallel sessions coordinate through files:

```
Session A                    Session B
    │                            │
    ├─── writes ───► STATE.md ◄─── reads ───┤
    │                            │
    ├─── writes ───► PLAN-A.md   │
    │                            │
    │               PLAN-B.md ◄── writes ───┤
    │                            │
    └─── reads ────► git log ◄─── reads ────┘
```

### Avoiding Conflicts

```
Rules for parallel sessions:
1. Each session owns specific files
2. Check git status before committing
3. Pull changes before starting work
4. Use atomic commits per task
5. Update STATE.md after each milestone
```

## Subagent Communication

### Spawning a Subagent

Provide:
- Clear task description
- Relevant context files (not full codebase)
- Expected output format
- Deviation handling rules
- Checkpoint behaviors

### Receiving Results

Subagent returns:
- Completion status
- Work artifacts (commits, files)
- Deviations made
- Checkpoints triggered
- Next action recommendations

### Orchestrator Response

```
IF subagent completed successfully:
    Update STATE.md
    Continue to next step
ELSE IF checkpoint triggered:
    Handle checkpoint
    Resume with fresh subagent
ELSE IF failure occurred:
    Analyze failure
    Decide: retry, debug, or escalate
```

## Emergency State Preservation

### When to Emergency Save

```
Triggers:
- Context approaching critical level (> 60%)
- Unexpected error with risk of data loss
- Session about to terminate
- Complex state that must not be lost
```

### Emergency Save Protocol

```
1. Stop current work at safe point
2. Commit any completed changes
3. Write detailed STATE.md entry:
   - Exact position in workflow
   - What was being attempted
   - Any partial progress
   - Error details if applicable
4. Commit state files
5. Exit gracefully
```

### Recovery from Emergency Save

```
1. Read STATE.md emergency entry
2. Check git log for commits
3. Assess partial work state
4. Decide: continue, rollback, or restart
5. Update STATE.md with recovery status
6. Proceed with work
```

## Session Lifecycle Patterns

### Short Session (Single Task)

```
Start → Read STATE.md → Execute task → Commit → Update STATE.md → End
```

### Medium Session (Single Phase)

```
Start
  → Read STATE.md
  → Read PLAN.md
  → Spawn executors
  → Monitor completion
  → Run verification
  → Update STATE.md
  → Update ROADMAP.md
End
```

### Long Session (Multiple Phases)

```
Start
  → Read STATE.md
  LOOP until done:
    → Select next phase
    → Plan phase (spawn planner)
    → Execute phase (spawn executors)
    → Verify phase (spawn verifier)
    → Update state files
    → Check context budget
    IF context > 40%:
      → Save state
      → Signal for fresh session
  → Final state update
End
```

## Best Practices

### Do

- Update STATE.md frequently
- Commit after each meaningful change
- Spawn for heavy computation
- Monitor context usage
- Save state before risky operations

### Don't

- Keep entire codebase in context
- Perform research in main session
- Skip state updates "to save time"
- Ignore context budget signals
- Assume previous state without reading files
