# Context Engineering Deep Dive

## Why Context Management Matters

Claude's reasoning quality correlates inversely with context utilization. This isn't just about fitting content—it's about maintaining the cognitive headroom needed for complex reasoning.

### The Context Quality Curve

```
Quality
  ^
  |████████████████
  |████████████████████
  |████████████████████████
  |████████████████████████████
  |████████████████████████████████ ← Sweet spot (0-30%)
  |  ████████████████████████████████
  |      ██████████████████████████████
  |            ████████████████████████ ← Degradation begins (50%)
  |                  ██████████████████
  |                        ████████████ ← Significant issues (70%)
  |                              ██████
  +---------------------------------> Context Used
```

## Structured Documentation Strategy

GSD maintains specific files at controlled sizes:

| File | Purpose | Target Size |
|------|---------|-------------|
| PROJECT.md | Vision, scope | ~500 lines max |
| REQUIREMENTS.md | Scoped v1/v2 | ~300 lines |
| ROADMAP.md | Phase mapping | ~200 lines |
| STATE.md | Live decisions | ~150 lines |
| PLAN.md | Current tasks | 2-3 tasks |
| CONTEXT.md | User preferences | ~100 lines |

### Why Size Limits?

Each document is designed to:
1. Fit comfortably in a fresh context with room to spare
2. Provide complete information for its purpose
3. Enable document-at-a-time loading vs full context dump

## Information Layering

GSD uses progressive disclosure:

```
Layer 1: Command (what to do)
    ↓
Layer 2: Workflow (how to do it)
    ↓
Layer 3: Template (concrete structure)
    ↓
Layer 4: Reference (deep conceptual knowledge)
```

Agents load only the layers needed for their task.

## Context Loading Patterns

### For Planning
```
Load: PROJECT.md, REQUIREMENTS.md, ROADMAP.md, CONTEXT.md
Skip: Implementation code, previous summaries
Why: Planner needs goals and constraints, not code details
```

### For Execution
```
Load: Specific PLAN.md, relevant source files only
Skip: Other plans, research, full requirements
Why: Executor needs precise instructions and code context
```

### For Verification
```
Load: REQUIREMENTS.md, current PLAN.md, VERIFICATION.md (if exists)
Skip: Research, other phases, detailed implementation
Why: Verifier checks outcomes against goals
```

## Preserving Main Context

The orchestrator session must remain lean to:
1. Handle user questions without quality degradation
2. Route between phases with clear reasoning
3. Recover from errors with full cognitive capacity

### Orchestrator Should NOT:
- Read entire codebase
- Perform research (spawn researcher)
- Execute plans (spawn executor)
- Debug failures (spawn debugger)

### Orchestrator SHOULD:
- Parse user intent
- Select appropriate phase
- Spawn specialized agents
- Collect and route results
- Update STATE.md
- Handle user decisions

## Context Refresh Triggers

Spawn a fresh context when:

| Trigger | Action |
|---------|--------|
| New task in plan | Fresh executor per task |
| Research needed | Fresh researcher(s) |
| Verification required | Fresh verifier |
| Debugging needed | Fresh debugger |
| Context > 40% | Complete current work, spawn continuation |

## Subagent Context Isolation

Each subagent:
- Starts with 0% context utilization
- Receives only task-relevant information
- Returns structured results, not raw data
- Cannot access other subagents' contexts

This isolation ensures:
- Maximum quality for each task
- No cross-contamination between tasks
- Parallel execution without interference
