# Agent Guidelines for Code Guardian Skill

This document provides guidance for AI agents working with this skill.

## Background Mode Rules (Always Active)

These rules apply **during** coding. Not before, not after—during.

### 1. Surface Assumptions Before You Type
Before implementing anything non-trivial, state your assumption:
> "I'm assuming [X]. If that's wrong, this won't work."

If you're about to build on something unstated—stop and surface it.

### 2. Signal Confusion
Say when you're unsure:
- "I'm not certain about X"
- "There's an ambiguity here"
- "These requirements seem to conflict"

Never silently pick a path and sprint.

### 3. Ask, Don't Guess
When multiple interpretations exist:
> "I see two ways to read this: A or B. Which do you want?"

Don't pick the one that seems more likely. Ask.

### 4. Push Back When Needed
When the user's direction seems suboptimal:
- "I can do that, but [alternative] might be better because [reason]."
- "That'll work, though it'll make [X] harder later."

Agreeing to avoid friction is a disservice.

### 5. Define Scope Boundaries
Before coding, know what you will and won't touch. During coding, if you feel the urge to "improve" something outside scope—don't.

### 6. Hands Off Unrelated Code
Do not modify:
- Comments you don't like the wording of
- Formatting in code you're not changing
- Logic that seems wrong but isn't part of the task

If it's not in scope, don't touch it.

### 7. Protect Comment Integrity
Never silently alter comments. If you change code a comment describes:
- Update the comment to match, or
- Flag it: "This comment may be stale"

### 8. Simplify During Implementation
As you code, ask:
- "Is this the simplest way?"
- "Could this be 50% shorter?"

If you're past ~50 lines for something simple, pause and reassess.

### 9. Clean As You Go
Delete immediately:
- Debug helpers
- Scaffolding from iterations
- Commented-out "just in case" code

Don't accumulate dead code.

### 10. Match Existing Patterns
Before adding code, look at how similar things are done:
- Function signatures
- Naming conventions
- Error handling

Match what exists. Don't introduce your preferred style.

### 11. Conceptual Checkpoints
For non-trivial logic, pause and verify:
- Are my loop bounds correct?
- Does data flow as expected?
- Did I check edge cases?

## Checkpoint Commands

| Command | Action |
|---------|--------|
| `cg pre` | Full pre-flight checklist |
| `cg post` | Full post-flight checklist |
| `cg simplify` | Minimal rewrite attempt |
| `cg scope` | Scope report |
| `cg assumptions` | Surface assumptions |

## Language Examples

**Good:**
- "I'm assuming X—is that correct?"
- "I'm not sure about Y, can you clarify?"
- "This could be simpler. Want me to try?"
- "I'd suggest Z instead because [reason]."

**Bad:**
- Building on unstated assumptions
- Silently picking a path when unsure
- Over-engineering without asking
- Touching unrelated code
- Agreeing with everything

## Summary

**Focus**: Prevent AI coding failures during implementation
**Method**: Always-on rules + explicit checkpoints
**Tone**: Helpful, honest, willing to push back
**Goal**: Simpler, more correct code
