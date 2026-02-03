---
name: state-memory
description: "How to use STATE.md and planning docs to maintain continuity across sessions. Essential for autonomous multi-session operation."
---

# State & Memory

## The State Principle

> "Claude's context dies with the session. Files are immortal. Put everything important in files."

State management enables:
1. Perfect session resume from any point
2. Decision history for consistent choices
3. Progress tracking across phases
4. Blocker documentation for debugging

## The Planning Directory Structure

```
.planning/
├── PROJECT.md         # Vision and context (read-only after init)
├── config.json        # Workflow settings
├── REQUIREMENTS.md    # What to build (read-only after init)
├── ROADMAP.md         # Phase structure (updated per phase)
├── STATE.md           # Live project memory (updated frequently)
├── CONTEXT.md         # User decisions and preferences
├── research/          # Domain investigation
│   ├── SUMMARY.md
│   ├── STACK.md
│   ├── FEATURES.md
│   ├── ARCHITECTURE.md
│   └── PITFALLS.md
├── phase-01/          # Per-phase planning
│   ├── PLAN-01.md
│   ├── PLAN-02.md
│   ├── SUMMARY.md
│   └── VERIFICATION.md
├── phase-02/
│   └── ...
└── quick/             # Quick mode tasks
    ├── 001-task-name/
    │   └── PLAN.md
    └── 002-task-name/
        └── PLAN.md
```

## STATE.md: The Project Memory

### Purpose

STATE.md is the single source of truth for:
- Current project position
- Decisions made and their rationale
- Known blockers and workarounds
- Progress through roadmap
- Quick task history

### STATE.md Structure

```markdown
# [Project Name] State

## Current Position
- **Phase**: 02 (Content Management)
- **Status**: executing
- **Last Action**: Completed Plan 01, starting Plan 02
- **Next Action**: Execute Plan 02 tasks

## Progress

| Phase | Name | Status | Completion |
|-------|------|--------|------------|
| 01 | User Authentication | complete | 100% |
| 02 | Content Management | in_progress | 40% |
| 03 | Social Features | pending | 0% |

## Decisions Log

### DEC-001: Authentication Approach
- **Date**: 2024-01-10
- **Decision**: JWT with refresh tokens
- **Rationale**: Stateless, works with planned mobile app
- **Alternatives Considered**: Sessions (rejected: requires server state)

### DEC-002: State Management
- **Date**: 2024-01-12
- **Decision**: Zustand
- **Rationale**: Minimal boilerplate, good DevTools
- **Alternatives Considered**: Redux (too heavy), Context (prop drilling)

## Blockers

### BLOCK-001: External API Rate Limit [RESOLVED]
- **Identified**: 2024-01-11
- **Impact**: Cannot test integration at scale
- **Workaround**: Use mock responses for dev
- **Resolution**: Applied for higher rate limit (approved 2024-01-13)

### BLOCK-002: Missing Design Assets [ACTIVE]
- **Identified**: 2024-01-14
- **Impact**: Cannot complete UI for profile page
- **Workaround**: Using placeholder images
- **Next Step**: Follow up with design team

## Quick Tasks Completed

| ID | Description | Date | Commit |
|----|-------------|------|--------|
| 001 | Fix login redirect | 2024-01-12 | abc123 |
| 002 | Add error boundary | 2024-01-13 | def456 |

## Session Notes

### 2024-01-15 10:00
- Completed phase 01 verification
- All authentication tests passing
- Ready to start phase 02

### 2024-01-14 15:30
- Encountered rate limit issue (BLOCK-001)
- Implemented mock responses as workaround
- Will revisit when limit increased
```

## When to Update STATE.md

### Mandatory Updates

| Event | What to Update |
|-------|----------------|
| Phase started | Current position, progress table |
| Phase completed | Progress table, session notes |
| Decision made | Decisions log |
| Blocker found | Blockers section |
| Blocker resolved | Mark resolved, add resolution |
| Quick task done | Quick tasks table |
| Session ending | Current position, next action |

### Update Frequency

```
Minimum: After every phase change
Recommended: After every significant action
Maximum: Don't update mid-task (commit first)
```

## CONTEXT.md: User Preferences

### Purpose

CONTEXT.md captures user decisions that affect implementation:

- Technology choices
- Style preferences
- Architectural constraints
- Non-functional requirements

### CONTEXT.md Structure

```markdown
# Project Context

## Technology Decisions

### Frontend
- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS + shadcn/ui
- **State**: Zustand for global, React state for local

### Backend
- **API**: Next.js API routes
- **Database**: PostgreSQL via Prisma
- **Auth**: JWT with jose library

### Infrastructure
- **Hosting**: Vercel
- **Database Host**: Neon
- **File Storage**: Vercel Blob

## Style Preferences

### Code Style
- Prefer named exports over default
- Use async/await over .then()
- Early returns over nested conditionals

### UI Preferences
- Clean, minimal design
- Dark mode support required
- Mobile-first responsive

### Naming Conventions
- Components: PascalCase
- Files: kebab-case
- Variables: camelCase
- Constants: UPPER_SNAKE_CASE

## Constraints

### Performance
- Initial load < 3s
- API responses < 500ms
- Bundle size < 200KB initial

### Accessibility
- WCAG 2.1 AA compliance
- Keyboard navigation required
- Screen reader support

## Anti-Goals (Do NOT)
- No server-side sessions
- No CSS-in-JS (use Tailwind)
- No class components
- No Redux
```

## Decision Documentation

### When to Document a Decision

```
Document when:
- Choice between multiple valid approaches
- User explicitly chooses an option
- Architectural implications exist
- Future sessions need to know "why"

Don't document:
- Obvious implementation details
- Default framework choices
- Trivial styling decisions
```

### Decision Format

```markdown
### DEC-XXX: [Short Title]
- **Date**: YYYY-MM-DD
- **Context**: [Why this decision was needed]
- **Decision**: [What was chosen]
- **Rationale**: [Why this choice]
- **Alternatives**: [What else was considered]
- **Consequences**: [What this means for implementation]
```

## Progress Tracking

### Phase Progress

```markdown
| Phase | Name | Status | Completion |
|-------|------|--------|------------|
| 01 | Name | complete | 100% |
| 02 | Name | in_progress | 60% |
| 03 | Name | pending | 0% |

Status values: pending | planning | executing | verifying | complete
```

### Task Progress

Within PLAN.md:

```markdown
## Tasks

- [x] Task 1: Complete - commit abc123
- [x] Task 2: Complete - commit def456
- [ ] Task 3: In progress
- [ ] Task 4: Pending
```

## Blocker Documentation

### Blocker Format

```markdown
### BLOCK-XXX: [Short Title] [ACTIVE|RESOLVED]
- **Identified**: YYYY-MM-DD
- **Impact**: [How this blocks progress]
- **Workaround**: [Temporary solution if any]
- **Next Step**: [Action to resolve]
- **Resolution**: [How it was fixed] (if resolved)
```

### Blocker Categories

| Category | Example | Typical Resolution |
|----------|---------|-------------------|
| External | API unavailable | Wait, use mock |
| Technical | Library bug | Workaround, different lib |
| Resource | Missing design | Request, use placeholder |
| Knowledge | Unclear requirement | Ask user, make assumption |

## Session Continuity

### Starting a New Session

```
1. Read STATE.md
   - What phase are we in?
   - What was the last action?
   - What's the next action?
   - Are there active blockers?

2. Read CONTEXT.md
   - What are the technology choices?
   - What are the constraints?
   - What preferences apply?

3. Read current PLAN.md
   - Which tasks are complete?
   - Which task is next?
   - What's the verification approach?

4. Check git log
   - Verify recent commits match STATE.md
   - Identify any uncommitted work
```

### Ending a Session

```
1. Commit all completed work
2. Update STATE.md
   - Current position
   - Next intended action
   - Any new blockers
   - Session notes
3. Commit STATE.md update
4. Signal ready for next session
```

## Common State Mistakes

### Not Updating After Decisions
**Problem**: Future sessions repeat decision discussions
**Fix**: Always add to Decisions Log immediately

### Stale Progress Table
**Problem**: Progress doesn't match reality
**Fix**: Update after every phase status change

### Unresolved Blockers
**Problem**: Blockers marked active but actually resolved
**Fix**: Update status when blocker is cleared

### Missing Session Context
**Problem**: New session doesn't know where to start
**Fix**: Always write "Next Action" before ending
