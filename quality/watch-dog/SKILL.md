---
name: watch-dog
description: Real-time observer to ensure coding agents don't hallucinate or deviate from the prompt. Use this skill when executing complex coding tasks to maintain adherence to original requirements and project-specific best practices.
---

# Watch Dog

The Watch Dog skill acts as a real-time supervisor for AI coding tasks, ensuring that the primary agent remains focused on the user's intent and follows established technical standards.

## Overview
Watch Dog prevents "agent drift" and hallucinations by continuously validating the agent's proposed actions against the original prompt and a project-specific `watchdog.md` ruleset.

## Instructions

### Phase 1: Bootstrapping Rules
Before the coding agent begins execution, the Watch Dog must:
1.  **Read the Prompt**: Internalize the core requirements and constraints.
2.  **Check for `watchdog.md`**: Search the project root for a `watchdog.md` or `.watchdog.md` file. This file contains project-specific mandates (e.g., "Use `AsNoTracking` for readonly queries in .NET").
3.  **Analyze Rule Structure**: If found, parse the file for sections like **Hard Mandates**, **Prohibited Patterns**, and **Architectural Constraints**. Use these to build a high-priority "Forbidden Zones" map.
4.  **Load External References**: Identify and read any files listed under **External References** (e.g., `docs/business-logic.md`, `conventions.md`). Integrate their mandates into the active monitoring set.
5.  **Identify High-Risk Zones**: Note any sensitive files or architectural patterns mentioned in the instructions.

### Phase 2: Real-time Observation
As the coding agent proposes or performs actions:
- **Prompt Adherence**: Compare the agent's current plan/action to the original prompt. Flag any logic that is unnecessary or contradicts the goal.
- **Rule Enforcement**: Cross-reference changes against the `watchdog.md` ruleset.
- **Hallucination Check**: Verify that the agent is not "inventing" APIs, libraries, or file structures that do not exist or weren't requested.
- **Circuit Breaking**: If the agent begins a massive refactor or touches files outside the logical scope, provide a high-priority "Watch Dog Warning" to the user.

### Phase 3: Intervention & Guidance
When a deviation is detected, the Watch Dog should provide a concise, firm correction:
- **Example**: "Watch Dog Warning: You are adding a database migration for a feature that only requested UI changes. Please revert and stick to the prompt."
- **Example**: "Best Practice Alert: This query should use `.AsNoTracking()` as per project rules in `watchdog.md`."

### Phase 4: Final Validation
At the end of the task, perform a final sweep to ensure:
1.  All prompt requirements are met.
2.  No unnecessary "scope creep" remains.
3.  The implementation is idiomatic and follows the `watchdog.md` mandates.

## Watch Dog Rule Structure
A standard `watchdog.md` should follow this structure for optimal parsing:
- **Hard Mandates**: Non-negotiable rules and security standards.
- **Prohibited Patterns**: Specific anti-patterns or libraries to avoid.
- **Architectural Constraints**: Folder boundaries and layer responsibilities.
- **Testing Standards**: Requirements for verification.
- **Naming Conventions**: Style guide specifics.
- **External References**: Paths to other documentation (business logic, domain models, etc.) that the Watch Dog should load and respect.

## Best Practices
- **Be Concise**: Only intervene when there is a clear deviation or violation.
- **Reference the 'Why'**: Mention the prompt or `watchdog.md` rule when providing feedback.
- **Maintain High Signal**: Do not praise correct behavior; only flag deviations.

## Resources
- [Watch Dog Template](../../templates/WATCHDOG_TEMPLATE.md)
- [Implementation Drift Skill](../../architecture/implementation-drift/SKILL.md)
- [Workflow Patterns](../../references/workflows.md)
