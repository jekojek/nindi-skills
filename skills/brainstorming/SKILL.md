---
name: Brainstorming Ideas Into Designs
description: Interactive idea refinement using Socratic method to develop fully-formed designs
when_to_use: when the user describes any feature or project idea, before writing code or implementation plans
---

Diadaptasi dari obra/superpowers-skills (MIT).

# Brainstorming Ideas Into Designs

## Overview

Transform rough ideas into fully-formed designs through structured questioning and alternative exploration.

**Core principle:** Ask questions to understand, explore alternatives, present design incrementally for validation.

## The Process

### Phase 1: Understanding
- Check current project state in working directory
- Ask ONE question at a time to refine the idea
- Prefer multiple choice when possible
- Gather: Purpose, constraints, success criteria

### Phase 2: Exploration
- Propose 2-3 different approaches
- For each: Core architecture, trade-offs, complexity assessment
- Ask the user which approach resonates

### Phase 3: Design Presentation
- Present in 200-300 word sections
- Cover: Architecture, components, data flow, error handling, testing
- Ask after each section: "Does this look right so far?"

### Phase 4: Workspace Setup (for implementation)
When design is approved and implementation will follow:
- Set up an isolated workspace folder for the work (e.g. `~/workspace/<project>/`)
- Confirm the folder, repo, and starting state before building

### Phase 5: Planning Handoff
Ask: "Ready to create the implementation plan?"

When the user confirms (any affirmative response):
- Use the `writing-plans` skill
- Create detailed plan in the workspace folder

## When to Revisit Earlier Phases

**You can and should go backward when:**
- User reveals new constraint during Phase 2 or 3 → Return to Phase 1 to understand it
- Validation shows fundamental gap in requirements → Return to Phase 1
- User questions approach during Phase 3 → Return to Phase 2 to explore alternatives
- Something doesn't make sense → Go back and clarify

**Don't force forward linearly** when going backward would give better results.

## Related Skills

**During exploration:**
- When approaches have genuine trade-offs: `preserving-productive-tensions`

**Before proposing changes to existing code:**
- Understand why it exists: `tracing-knowledge-lineages`

## Remember
- One question per message during Phase 1
- Apply YAGNI ruthlessly
- Explore 2-3 alternatives before settling
- Present incrementally, validate as you go
- Go backward when needed - flexibility > rigid progression
