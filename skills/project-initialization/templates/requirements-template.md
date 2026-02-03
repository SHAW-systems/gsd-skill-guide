# Requirements Template

## REQUIREMENTS.md Structure

```markdown
# [Project Name] Requirements

## Overview
[1-2 sentence project description]

## Scope

### v1 (MVP)
[Core functionality that must ship]

### v2 (Future)
[Enhancements for later iterations]

---

## [CATEGORY_1]

### REQ-001: [Feature Name]
User can [specific action] [with specific context/constraints].

**Acceptance**: [How to verify - specific test or observation]
**Priority**: v1
**Dependencies**: [REQ-IDs this depends on, or "None"]

### REQ-002: [Feature Name]
User can [specific action].

**Acceptance**: [Verification method]
**Priority**: v1
**Dependencies**: REQ-001

---

## [CATEGORY_2]

### REQ-003: [Feature Name]
...

---

## Non-Functional Requirements

### REQ-NF-001: [Performance/Security/etc]
System must [specific measurable requirement].

**Acceptance**: [Measurement method]
**Priority**: v1

---

## Traceability Matrix

| REQ-ID | Phase | Status |
|--------|-------|--------|
| REQ-001 | 01 | pending |
| REQ-002 | 01 | pending |
| REQ-003 | 02 | pending |
```

## Writing Good Requirements

### Specific Action Verbs
- "User can create..." (not "System supports creation")
- "User can view..." (not "Display functionality exists")
- "User can edit..." (not "Edit capability")
- "User can delete..." (not "Deletion available")
- "User receives..." (for notifications/feedback)

### Acceptance Criteria Examples

| Vague | Specific |
|-------|----------|
| "Works correctly" | "Returns 200 status with user object containing id, email, createdAt" |
| "Fast response" | "API responds in < 200ms for 95th percentile" |
| "Secure login" | "Passwords hashed with bcrypt, minimum 10 rounds" |
| "Good UX" | "Form shows inline validation errors within 100ms of blur" |

### Dependency Notation
```
Dependencies: REQ-001, REQ-003
Dependencies: None
Dependencies: REQ-001 (partial - only needs auth token)
```

## Common Categories

- AUTH (authentication/authorization)
- USER (user management)
- CONTENT (core content/data management)
- SOCIAL (sharing, collaboration)
- NOTIFY (notifications, alerts)
- ADMIN (administration, moderation)
- ANALYTICS (tracking, reporting)
- INTEGRATION (external services)
- INFRA (infrastructure, deployment)
