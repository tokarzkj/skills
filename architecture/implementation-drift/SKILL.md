---
name: implementation-drift
description: Detect and analyze implementation drift or scope creep. Use this skill during a review phase to compare current code changes against the original goal, design documents, and architectural standards to ensure the project remains on track.
---

# Implementation Drift

This skill helps identify when an AI agent's work has diverged from the original objective, introduced unnecessary changes (scope creep), or violated architectural patterns (implementation drift).

## Overview
Implementation drift occurs when an agent loses track of the "signal" of the original goal amidst the "noise" of execution. This skill provides a structured framework for reviewing work-in-progress to ensure alignment and maintainability.

## Instructions

### Phase 1: Context Gathering
Before analyzing drift, gather the following inputs:
1.  **Original Goal**: The initial prompt or task description.
2.  **Reference Documents**: Any design specs, `GEMINI.md` files, or architectural guides.
3.  **Current Changes**: Use `git diff HEAD` (or staged changes) to see what has actually been modified.
4.  **Execution History**: Briefly review the recent sub-tasks performed.

### Phase 2: Drift Analysis
Compare the *Current Changes* against the *Original Goal* and *Reference Documents*. Categorize findings into the following types:

#### 1. Scope Drift (Feature Creep)
- **Check**: Are there new features, files, or logic that were not requested?
- **Indicator**: "While I was at it" refactors, extra utility functions, or added dependencies.

#### 2. Implementation Drift (Logical/Pattern Decay)
- **Check**: Does the code violate established project patterns or architectural mandates?
- **Indicator**: Bypassing service layers, inconsistent naming, or "working but hacky" solutions that diverge from the codebase's idiom.

#### 3. Context Pollution (Lost the Plot)
- **Check**: Is the agent stuck in a loop or performing repetitive, unnecessary research?
- **Indicator**: Multiple reads of the same file without progress, or complex solutions for simple tasks.

### Phase 3: The Drift Report
Generate a concise **Drift Report** for the user. Use the following structure:

- **Alignment Score**: (0-100%) How closely the current state matches the goal.
- **Scope Creep**: List any unauthorized expansions of the task.
- **Architectural Divergence**: List any violations of project standards.
- **Recommendation**: Actionable steps to "course-correct" (e.g., "Revert changes to `auth.ts`", "Simplify the `DataMapper` logic").

## Best Practices
- **Be Objective**: Focus on the diff and the documentation, not the intent.
- **Prioritize Simplicity**: Flag over-engineered solutions as drift.
- **Respect Mandates**: Treat `GEMINI.md` instructions as absolute; any deviation is high-severity drift.

## Resources
- [Output Patterns](../../references/output-patterns.md)
- [Workflow Guide](../../references/workflows.md)
