---
name: gsd-fundamentals
description: "Core GSD philosophy and workflow. Use this to understand WHY GSD patterns work and the phase structure for autonomous project delivery."
---

# GSD Fundamentals

## The Problem GSD Solves

AI-assisted development suffers from **context rot**: quality degrades as Claude's context window fills during long sessions. This manifests as:

- Hallucinated function names and incorrect APIs
- Lost track of requirements and decisions
- Repetitive patterns and inconsistent solutions
- Degraded reasoning as context approaches capacity

GSD prevents context rot through **atomic planning**, **fresh context windows per task**, and **structured state management**.

## Core Philosophy

> "The complexity is in the system, not in your workflow."

GSD is a meta-prompting framework where **plans become prompts**. Instead of documents that Claude reads and transforms into code, plans are executable specifications that fresh Claude instances follow directly.

**Key insight**: Treating every session as potentially the last forces documentation that enables perfect continuation.

## The Six-Stage Workflow

```
1. INITIALIZE  →  Questions → Research → Requirements → Roadmap
2. DISCUSS     →  Capture implementation preferences before planning
3. PLAN        →  Domain research → Task creation → Plan verification
4. EXECUTE     →  Parallel task execution with fresh contexts
5. VERIFY      →  Automated + manual acceptance testing
6. COMPLETE    →  Move to next phase or milestone
```

### Stage Transitions

| From | To | Trigger |
|------|-----|---------|
| Initialize | Discuss | ROADMAP.md exists |
| Discuss | Plan | CONTEXT.md has user preferences |
| Plan | Execute | PLAN.md passes verification |
| Execute | Verify | All tasks committed |
| Verify | Complete/Plan | Verification passes/gaps found |

## Context Engineering Principles

### The 30-40% Rule

Keep the main orchestrating session at **30-40% context usage**. This preserves quality for:
- User interaction and decision-making
- Coordination between phases
- Error recovery and routing

Heavy work happens in **spawned subagents** with fresh 200k token contexts.

### Why Fresh Context Matters

| Context Level | Quality Impact |
|---------------|----------------|
| 0-30% | Full reasoning capability |
| 30-50% | Minor degradation begins |
| 50-70% | Noticeable quality drop |
| 70%+ | Significant errors, hallucinations |

Each task execution gets a **fresh context** containing only:
- The specific plan to execute
- Required codebase context
- Relevant state information

## Multi-Agent Architecture

GSD uses specialized agents for distinct responsibilities:

### Orchestrator (Main Session)
- Coordinates workflow
- Routes between phases
- Handles user interaction
- **Does NOT perform heavy computation**

### Research Agents
- Investigate domain ecosystem
- Four parallel specialists: stack, features, architecture, pitfalls
- Produce research files that inform planning

### Planning Agents
- Create atomic task plans
- Verify plans against requirements
- Structured XML output

### Execution Agents
- Fresh context per task/plan
- Atomic git commits
- Auto-fix bugs and blockers
- Escalate architectural changes

### Verification Agents
- Check deliverables against goals
- Three-level artifact verification
- Generate gap reports

## Decision Trees

### When to Spawn vs Execute Inline

```
IF task < 5 minutes AND < 3 files AND no complex reasoning:
    Execute inline
ELSE IF task is self-contained:
    Spawn single executor
ELSE IF task has parallelizable components:
    Spawn multiple executors simultaneously
ELSE:
    Break down task further before spawning
```

### When to Plan vs Execute Directly

```
IF you know exactly what to do AND task is small:
    Use quick mode (skip research/verification)
ELSE IF task affects > 3 files OR requires design decisions:
    Full planning workflow
ELSE IF task is exploration/research:
    Research phase first, then plan
```

### Handling Unexpected Situations

```
IF authentication error (401/403):
    Stop immediately → Return control to orchestrator
    Provide exact CLI commands needed
    Wait for human action, then resume

IF bug discovered during execution:
    Auto-fix if doesn't change architecture
    Document in SUMMARY.md deviations section
    Continue execution

IF architectural change needed:
    Stop execution → Escalate to user
    Do NOT make structural changes without approval

IF context approaching 50%:
    Complete current task → Commit
    Return control for fresh context spawn
```

## Model Profiles

GSD supports three cost/quality tiers:

| Profile | Planning | Execution | Verification | Use When |
|---------|----------|-----------|--------------|----------|
| Quality | Opus | Opus | Opus | Critical/complex projects |
| Balanced | Opus | Sonnet | Sonnet | Default, most projects |
| Budget | Sonnet | Sonnet | Haiku | Simple/quick tasks |

Select profile based on:
- Project complexity
- Cost constraints
- Quality requirements
- Time pressure

## Anti-Patterns to Avoid

### Context Stuffing
Dumping entire codebases into context. Instead, load only relevant files for current task.

### Monolithic Sessions
Running entire projects in one session. Instead, spawn fresh contexts per task.

### Vague Planning
"Add authentication" is not a task. "Add JWT auth with refresh rotation using jose library, store in httpOnly cookie, 15min access/7day refresh" is.

### Skipping Verification
Assuming completion without checking. Every artifact needs existence → substance → wiring verification.

### Ignoring State
Not updating STATE.md. Future sessions need decisions, blockers, and progress to continue effectively.

## Success Metrics

A GSD workflow succeeds when:

1. **No context rot**: Quality consistent from start to finish
2. **Full traceability**: Every requirement maps to implementation
3. **Atomic commits**: Each task = one revertable commit
4. **Documented decisions**: STATE.md captures all choices
5. **Verified delivery**: Goals met, not just tasks completed
