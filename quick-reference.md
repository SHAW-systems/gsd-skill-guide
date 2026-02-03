# GSD Quick Reference

A cheat sheet for running GSD workflows autonomously.

## Core Workflow

```
INITIALIZE → DISCUSS → PLAN → EXECUTE → VERIFY → COMPLETE
                         ↑__________________|
                         (repeat per phase)
```

## Critical Rules

### Context Management
- **30-40% max** in main session
- **Spawn subagents** for heavy work
- **Fresh context** per task
- **Never dump** entire codebase

### When to Spawn
```
Spawn IF:
  - Task > 5 files
  - Research needed
  - Debugging needed
  - Main context > 40%
  - Parallel work possible

Inline IF:
  - Task < 5 min
  - Affects < 3 files
  - Main context < 30%
```

### Deviation Rules
```
AUTO-FIX:
  - Bugs
  - Security issues
  - Missing critical code
  - Blocking issues

STOP & ESCALATE:
  - Architecture changes
  - Library changes
  - Scope expansion
  - Unclear requirements
```

## Task XML Structure

```xml
<task type="auto">
  <name>Task N: [Action-Oriented Name]</name>
  <files>path/to/file.ext</files>
  <action>[Specific steps]</action>
  <verify>[How to confirm]</verify>
  <done>[Observable outcome]</done>
</task>
```

**Types**: `auto` | `checkpoint:human-verify` | `checkpoint:decision` | `checkpoint:human-action`

## Three-Level Verification

| Level | Question | Check |
|-------|----------|-------|
| 1 | Does it exist? | `ls -la path/to/file` |
| 2 | Does it have substance? | No TODOs, no empty handlers |
| 3 | Is it wired? | Imported and used elsewhere |

**All three must pass.**

## State Files

| File | Purpose | Update When |
|------|---------|-------------|
| STATE.md | Progress, decisions, blockers | Every phase change, decisions |
| CONTEXT.md | Tech stack, preferences | User decisions |
| PLAN.md | Current tasks | Task completion |
| ROADMAP.md | Phase mapping | Phase completion |

## Session Start Checklist

```
□ Read STATE.md (current position)
□ Read CONTEXT.md (preferences)
□ Read current PLAN.md (task status)
□ Check git log (recent commits)
□ Identify next action
```

## Session End Checklist

```
□ Commit all completed work
□ Update STATE.md (position, next action)
□ Commit state files
□ Signal ready for continuation
```

## Commit Format

```
{type}({phase}-{plan}): {description}

feat(01-01): add user authentication API
fix(02-03): correct form validation
docs(03-01): add API documentation
```

## Decision Tree: What to Do Next

```
START
  │
  ├─ No STATE.md? → Initialize project
  │
  ├─ No ROADMAP.md? → Complete initialization
  │
  ├─ Current phase pending?
  │     └─ Plan phase
  │
  ├─ Current phase planning?
  │     └─ Continue planning
  │
  ├─ Current phase executing?
  │     └─ Continue execution
  │
  ├─ Current phase verifying?
  │     └─ Complete verification
  │
  └─ Current phase complete?
        └─ Start next phase or complete milestone
```

## Quick Mode

For small, known tasks:

```
Use when:
  - You know exactly what to do
  - Task is self-contained
  - No research/verification needed

Lives in: .planning/quick/NNN-task-name/
Updates: STATE.md "Quick Tasks" table
```

## Model Profiles

| Profile | Planning | Execution | When |
|---------|----------|-----------|------|
| Quality | Opus | Opus | Critical work |
| Balanced | Opus | Sonnet | Default |
| Budget | Sonnet | Haiku | Simple tasks |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Context stuffing | Load only needed files |
| Vague tasks | Be specific (libraries, files, logic) |
| Skipping verification | Always check L1 + L2 + L3 |
| Stale STATE.md | Update after every phase change |
| Monolithic sessions | Spawn for heavy work |

## Emergency State Save

If context critical or session ending:

```
1. Complete current task (if close)
2. Commit completed work
3. Update STATE.md:
   - Current position
   - What was happening
   - Next intended action
4. Commit state files
5. Exit gracefully
```

## Key Metrics

| Metric | Target |
|--------|--------|
| Main context usage | < 40% |
| Tasks per plan | 2-3 |
| Files per task | < 5 |
| Context per executor | < 50% |

## Artifact Checklist (Per Task)

```
□ Code changes committed
□ Tests passing (if applicable)
□ Types checking
□ No linting errors
□ SUMMARY.md generated
□ STATE.md updated
```

## Verification Checklist (Per Phase)

```
□ All tasks committed
□ Build passes
□ Type check passes
□ Lint passes
□ L1: All artifacts exist
□ L2: No stubs detected
□ L3: All artifacts wired
□ Observable truths verified
□ Human verification (if needed)
□ Gaps documented (if any)
```
