# GSD (Get Shit Done) Skills Builder

Your job: Read the GSD system for Claude Code and create skills that teach an AI agent how to USE these patterns when running Claude Code sessions autonomously.

## Context

The target user is an AI agent (running in OpenClaw) that needs to manage Claude Code sessions WITHOUT human supervision. The skills must teach:

1. How to apply GSD principles when running Claude Code
2. How to manage sessions, spawn subagents, keep context lean
3. The full operational workflow — not just command references

## Sources to Read

### Primary
- https://github.com/glittercowboy/get-shit-done — Full repo, READ EVERYTHING
  - README.md
  - All files in `commands/gsd/`
  - All files in `agents/`
  - `hooks/` directory
  - Any docs or guides

### Understand
- The phase workflow (new-project → plan → execute → verify → complete)
- How it keeps context lean (30-40% main session)
- The subagent spawning patterns
- The planning document structure (.planning/ folder)
- Model profiles and when to use each

## Output: Skills

Create skills in the `skills/` directory. Each skill is a folder following this structure:

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name + description)
│   └── Markdown instructions
└── Optional resources:
    ├── references/   - Detailed docs to load as needed
    └── templates/    - Reusable templates
```

### SKILL.md Format

```markdown
---
name: skill-name
description: "What this skill does and WHEN to use it."
---

# Skill Title

Instructions go here...
```

### Required Skills

Create skills that teach an AI agent to:

1. **GSD Fundamentals** — Core philosophy, why fresh context matters, the phase structure

2. **Project Initialization** — How to set up a new project with GSD patterns (the questioning, research, requirements, roadmap flow)

3. **Planning** — How to create atomic task plans, XML structure, verification steps, the right granularity

4. **Execution Management** — How to spawn executors, monitor them, handle failures, maintain quality

5. **Session Management** — How to keep main context lean, when to spawn vs do inline, how to track state across sessions

6. **Verification** — How to verify work, acceptance testing, what to check

7. **State & Memory** — How to use STATE.md and planning docs to maintain continuity

### Key Focus

This is NOT about knowing slash commands. It's about understanding:

- WHEN to plan vs execute
- HOW to structure tasks for subagents
- HOW to monitor and manage spawned sessions
- HOW to maintain quality without context rot
- HOW to recover from failures
- The WORKFLOW of running projects autonomously

The agent using these skills should be able to take a project from idea to shipped without human intervention on the Claude Code management side.

## Quality Standards

- Focus on OPERATIONAL knowledge, not command references
- Include decision trees: "If X, do Y. If Z, do W."
- Cover failure modes and recovery
- Explain the WHY behind patterns, not just the WHAT
- Include templates for common structures (plans, state docs, etc.)

## After Completion

Create a `quick-reference.md` with the most important operational patterns — a cheat sheet for running GSD workflows.
