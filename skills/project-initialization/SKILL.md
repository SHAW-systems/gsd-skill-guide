---
name: project-initialization
description: "How to initialize new projects with GSD patterns. Use when starting a new project from scratch or creating a new milestone in an existing project."
---

# Project Initialization

## When to Use

- Starting a completely new project
- Adding a major new milestone to an existing project
- Resetting project direction after significant pivot

## The Initialization Principle

> "This moment is the most leveraged in any project. Deep questioning here means better plans, better execution, better outcomes."

Time invested in initialization pays compound returns. Rushing through produces vague requirements that cause rework later.

## The Four-Stage Initialization Flow

```
QUESTIONING → RESEARCH → REQUIREMENTS → ROADMAP
    ↓            ↓            ↓            ↓
 Discover     Validate      Scope        Structure
  intent      approach      delivery     execution
```

## Stage 1: Deep Questioning

### Purpose
Uncover the true project goals, constraints, and hidden assumptions before any planning.

### Operational Approach

**Do NOT** use a checklist. Instead, follow threads based on responses:

```
IF user mentions excitement about X:
    Explore what specifically excites them about X
    Ask what success looks like for X

IF user describes a problem:
    Ask what caused them to notice this problem
    Explore previous attempts to solve it
    Identify what would make a solution "complete"

IF user has technical preferences:
    Understand WHY those preferences exist
    Identify non-negotiables vs nice-to-haves
```

### Key Questions to Cover

1. **Vision**: What does success look like in 6 months?
2. **Problem**: What specific pain point does this solve?
3. **Users**: Who uses this and what do they need?
4. **Constraints**: Budget, timeline, technical limitations?
5. **Anti-goals**: What should this explicitly NOT do?
6. **Differentiators**: What makes this different from alternatives?

### Questioning Complete When

- [ ] Core problem is articulated clearly
- [ ] Success criteria are measurable
- [ ] Constraints are documented
- [ ] Anti-goals are explicit
- [ ] No major assumptions remain untested

## Stage 2: Research (Optional but Recommended)

### When to Research

```
IF project uses unfamiliar technology stack:
    Research required
ELSE IF project is in unfamiliar domain:
    Research required
ELSE IF user is uncertain about approach:
    Research recommended
ELSE IF simple/known problem space:
    Research optional (can skip)
```

### Research Process

Spawn **four parallel research agents**:

| Agent | Focus | Output |
|-------|-------|--------|
| Stack Researcher | Technology choices, versions, compatibility | STACK.md |
| Feature Researcher | User expectations, table stakes, differentiators | FEATURES.md |
| Architecture Researcher | Patterns, structures, component boundaries | ARCHITECTURE.md |
| Pitfall Researcher | Common mistakes, hidden complexities, failure modes | PITFALLS.md |

Plus a **synthesizer** that produces SUMMARY.md with roadmap implications.

### Research Verification Protocol

All findings must be verified:

| Confidence | Source | Action |
|------------|--------|--------|
| HIGH | Official docs, Context7 | Use directly |
| MEDIUM | Verified web search | Use with note |
| LOW | Single unverified source | Flag explicitly, verify before relying |

**Critical**: Claude's training data is 6-18 months stale. Treat pre-existing knowledge as hypothesis, not fact.

## Stage 3: Requirements Definition

### Requirements Structure

Each requirement must be:
- **Specific**: "User can log in" not "Authentication"
- **Testable**: Observable behavior, not internal state
- **User-centric**: "User can X" not "System does Y"
- **Unique ID**: For traceability through delivery

### Requirements Format

```markdown
## [CATEGORY]

### REQ-001: [Short Name]
User can [specific action] [with specific constraints/outcomes].

**Acceptance**: [How to verify this works]
**Priority**: v1 | v2
```

### Scoping v1 vs v2

```
v1 (Must Have):
- Core value proposition
- Minimum viable functionality
- Critical user flows

v2 (Future):
- Nice-to-haves
- Optimizations
- Edge case handling
- Scale considerations
```

### Requirements Complete When

- [ ] Every feature has a REQ-ID
- [ ] All requirements are testable
- [ ] v1/v2 boundary is clear
- [ ] No requirement is vague ("fast", "easy", "good")
- [ ] Cross-references identify dependencies

## Stage 4: Roadmap Creation

### Roadmap Principles

1. **Derive phases from requirements** — Don't impose structure
2. **Each phase delivers verifiable capability** — Not arbitrary technical layers
3. **Dependencies flow forward** — No phase depends on future phases
4. **100% coverage** — Every v1 requirement maps to exactly one phase

### Phase Identification Process

```
1. Group requirements by natural category
2. Identify which groups depend on others
3. Create phases that complete coherent capabilities
4. Validate every requirement is assigned
```

### Phase Structure

Each phase needs:
- **Name**: Descriptive, outcome-focused
- **Requirements**: List of REQ-IDs included
- **Success Criteria**: 2-5 observable truths when complete
- **Dependencies**: Which phases must complete first

### Bad vs Good Phase Boundaries

| Bad (Technical Layers) | Good (User Capabilities) |
|------------------------|--------------------------|
| "Phase 1: Database setup" | "Phase 1: User can create account and log in" |
| "Phase 2: API development" | "Phase 2: User can create and manage content" |
| "Phase 3: Frontend UI" | "Phase 3: User can share content with others" |

### Success Criteria Format

Written as **observable truths** when phase completes:

```
Success Criteria:
- User can create account with email/password
- User stays logged in across browser sessions
- User can reset forgotten password via email
- Invalid credentials show clear error message
```

NOT: "Authentication is implemented"

## Artifacts Produced

After initialization, `.planning/` contains:

```
.planning/
├── PROJECT.md          # Vision and context
├── config.json         # Workflow preferences
├── REQUIREMENTS.md     # Scoped, testable requirements
├── ROADMAP.md          # Phase structure with mappings
├── STATE.md            # Project memory (initialized)
└── research/           # Domain investigation (if done)
    ├── SUMMARY.md
    ├── STACK.md
    ├── FEATURES.md
    ├── ARCHITECTURE.md
    └── PITFALLS.md
```

## Commit Strategy

Commit **after each stage completes**:

```bash
git commit -m "docs(init): capture project requirements"
git commit -m "docs(init): complete domain research"
git commit -m "docs(init): define v1 requirements"
git commit -m "docs(init): create project roadmap"
```

Atomic commits prevent loss if session breaks mid-initialization.

## Common Initialization Mistakes

### Rushing Questions
**Problem**: Surface-level answers produce vague requirements
**Fix**: Follow threads, ask "why" repeatedly

### Skipping Research
**Problem**: Assumptions proven wrong during execution
**Fix**: Research unfamiliar domains; it's faster than rework

### Vague Requirements
**Problem**: "Add authentication" means different things to everyone
**Fix**: Specific, testable, user-centric language

### Technical Phase Boundaries
**Problem**: Phases don't deliver user value
**Fix**: Each phase = working capability users can verify

### Missing Traceability
**Problem**: Can't verify all requirements are addressed
**Fix**: REQ-IDs mapped explicitly to phases
