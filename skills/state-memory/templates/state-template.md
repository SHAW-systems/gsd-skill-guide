# STATE.md Template

```markdown
# [Project Name] State

## Current Position
- **Phase**: [XX] ([Phase Name])
- **Status**: [pending|planning|executing|verifying|complete]
- **Last Action**: [What was just completed]
- **Next Action**: [What should happen next]

## Progress

| Phase | Name | Status | Completion |
|-------|------|--------|------------|
| 01 | [Phase 1 Name] | pending | 0% |
| 02 | [Phase 2 Name] | pending | 0% |
| 03 | [Phase 3 Name] | pending | 0% |

## Decisions Log

### DEC-001: [Decision Title]
- **Date**: YYYY-MM-DD
- **Context**: [Why decision was needed]
- **Decision**: [What was chosen]
- **Rationale**: [Why this choice]
- **Alternatives**: [What else was considered]

## Blockers

### BLOCK-001: [Blocker Title] [ACTIVE]
- **Identified**: YYYY-MM-DD
- **Impact**: [How this blocks progress]
- **Workaround**: [Temporary solution]
- **Next Step**: [Action to resolve]

## Quick Tasks Completed

| ID | Description | Date | Commit |
|----|-------------|------|--------|

## Session Notes

### YYYY-MM-DD HH:MM
[Session summary and observations]
```

## Usage Examples

### Initial State (After Project Init)

```markdown
# My SaaS App State

## Current Position
- **Phase**: 01 (User Authentication)
- **Status**: pending
- **Last Action**: Project initialization complete
- **Next Action**: Begin Phase 01 planning

## Progress

| Phase | Name | Status | Completion |
|-------|------|--------|------------|
| 01 | User Authentication | pending | 0% |
| 02 | Content Management | pending | 0% |
| 03 | Social Features | pending | 0% |
| 04 | Payment Integration | pending | 0% |

## Decisions Log

(No decisions yet)

## Blockers

(No blockers)

## Quick Tasks Completed

| ID | Description | Date | Commit |

## Session Notes

### 2024-01-15 09:00
- Project initialized from requirements discussion
- Research completed: using Next.js + Prisma + PostgreSQL
- Ready to begin Phase 01 planning
```

### Mid-Project State

```markdown
# My SaaS App State

## Current Position
- **Phase**: 02 (Content Management)
- **Status**: executing
- **Last Action**: Completed Plan 01 (CRUD API)
- **Next Action**: Execute Plan 02 (Content UI)

## Progress

| Phase | Name | Status | Completion |
|-------|------|--------|------------|
| 01 | User Authentication | complete | 100% |
| 02 | Content Management | executing | 50% |
| 03 | Social Features | pending | 0% |
| 04 | Payment Integration | pending | 0% |

## Decisions Log

### DEC-001: Authentication Strategy
- **Date**: 2024-01-15
- **Context**: Need to support web and future mobile app
- **Decision**: JWT with httpOnly refresh tokens
- **Rationale**: Stateless auth works across platforms
- **Alternatives**: Sessions (rejected - requires server state)

### DEC-002: Database Choice
- **Date**: 2024-01-15
- **Context**: Need relational data with good DX
- **Decision**: PostgreSQL with Prisma ORM
- **Rationale**: Type-safe queries, good migration story
- **Alternatives**: MongoDB (rejected - relational data better fit)

### DEC-003: Rich Text Editor
- **Date**: 2024-01-17
- **Context**: Users need to create formatted content
- **Decision**: Tiptap editor
- **Rationale**: Extensible, good React integration
- **Alternatives**: Slate (steeper learning curve), Draft.js (declining support)

## Blockers

### BLOCK-001: Database Connection Limit [RESOLVED]
- **Identified**: 2024-01-16
- **Impact**: Connection pool exhausted under load
- **Workaround**: Reduced pool size, added connection timeout
- **Resolution**: Upgraded to connection pooling with PgBouncer

### BLOCK-002: Image Upload Size [ACTIVE]
- **Identified**: 2024-01-18
- **Impact**: Users can't upload images > 4MB
- **Workaround**: Compress on client before upload
- **Next Step**: Configure Vercel Blob for larger uploads

## Quick Tasks Completed

| ID | Description | Date | Commit |
|----|-------------|------|--------|
| 001 | Fix auth redirect loop | 2024-01-16 | a1b2c3d |
| 002 | Add loading spinners | 2024-01-17 | e4f5g6h |
| 003 | Fix mobile nav menu | 2024-01-18 | i7j8k9l |

## Session Notes

### 2024-01-18 14:00
- Completed Phase 02 Plan 01 (Content CRUD API)
- All API endpoints tested and working
- Discovered image upload size limit (BLOCK-002)
- Starting Plan 02 (Content UI) next

### 2024-01-17 10:30
- Finished authentication verification
- Added loading states per quick task 002
- Decided on Tiptap for rich text (DEC-003)

### 2024-01-16 16:00
- Hit database connection limit (BLOCK-001)
- Implemented temporary workaround
- Will need proper fix before launch
```

## State Update Triggers

| Event | Update |
|-------|--------|
| Phase starts | Current Position, Progress table |
| Plan starts | Last Action |
| Plan completes | Last Action, Next Action, Progress % |
| Phase completes | Progress table (100%), status |
| Decision made | Decisions Log |
| Blocker found | Blockers section |
| Blocker resolved | Blockers (mark resolved) |
| Quick task done | Quick Tasks table |
| Session starts | Session Notes |
| Session ends | Current Position (Next Action) |
