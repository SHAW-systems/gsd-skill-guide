# Roadmap Template

## ROADMAP.md Structure

```markdown
# [Project Name] Roadmap

## Overview
[1-2 sentences describing the delivery approach]

## Phase Summary

| Phase | Name | Requirements | Status |
|-------|------|--------------|--------|
| 01 | [Name] | REQ-001, REQ-002 | pending |
| 02 | [Name] | REQ-003, REQ-004 | pending |
| 03 | [Name] | REQ-005, REQ-006, REQ-007 | pending |

---

## Phase 01: [Outcome-Focused Name]

### Objective
[What user capability is delivered by this phase]

### Requirements Addressed
- REQ-001: [Name]
- REQ-002: [Name]

### Success Criteria
1. User can [observable behavior 1]
2. User can [observable behavior 2]
3. [System observable state if needed]

### Dependencies
None (first phase)

### Estimated Scope
- [X] files expected to be created/modified
- [Key component 1]
- [Key component 2]

---

## Phase 02: [Outcome-Focused Name]

### Objective
[User capability delivered]

### Requirements Addressed
- REQ-003: [Name]
- REQ-004: [Name]

### Success Criteria
1. User can [observable behavior]
2. [Additional criteria]

### Dependencies
- Phase 01 (requires: authentication system)

### Estimated Scope
- [Components to build]

---

## Coverage Verification

### All v1 Requirements Mapped
| REQ-ID | Phase | Verified |
|--------|-------|----------|
| REQ-001 | 01 | yes |
| REQ-002 | 01 | yes |
| REQ-003 | 02 | yes |
| REQ-004 | 02 | yes |

### No Orphaned Requirements
[Confirm every v1 REQ-ID appears in exactly one phase]

### No Duplicate Assignments
[Confirm no REQ-ID appears in multiple phases]
```

## Phase Naming Guidelines

### Good Phase Names (Outcome-Focused)
- "User Authentication & Onboarding"
- "Content Creation & Management"
- "Social Sharing & Collaboration"
- "Real-time Notifications"

### Bad Phase Names (Technical Layers)
- "Database Setup"
- "API Development"
- "Frontend Implementation"
- "Integration Layer"

## Success Criteria Guidelines

### Write as Observable Truths
Each criterion should complete the sentence: "When this phase is done, it is TRUE that..."

### Examples by Type

**User Actions**
- User can create account with email and password
- User can upload images up to 10MB
- User can search content by keyword

**System Behaviors**
- Failed login attempts are rate-limited after 5 failures
- Session expires after 30 minutes of inactivity
- Deleted content is soft-deleted and recoverable for 30 days

**Data States**
- User profile contains name, email, avatar, bio
- Content items have title, body, author, timestamps
- Activity log captures all CRUD operations

## Dependency Mapping

```
Phase 01: Foundation
    ↓
Phase 02: Core Features ←──┐
    ↓                      │
Phase 03: Social ──────────┘ (depends on both)
    ↓
Phase 04: Polish
```

### Documenting Dependencies
```markdown
### Dependencies
- Phase 01 (requires: user authentication)
- Phase 02 (requires: content model)
```

### Parallel Phases
If phases have no dependencies on each other, they can execute in parallel:

```markdown
## Phase 02a: Feature Set A
### Dependencies
- Phase 01

## Phase 02b: Feature Set B
### Dependencies
- Phase 01

[Note: 02a and 02b can execute in parallel]
```
