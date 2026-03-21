# AI Skills Repository

A collection of tool-agnostic AI skill files following the [Agent Skills](https://agentskills.io) standard. These skills provide specialized instructions and workflows for AI agents.

## Repository Structure

- `architecture/`: Skills related to system design, patterns, and structural planning.
- `design/`: Skills focused on UI/UX, aesthetics, and user interaction.
- `templates/`: Base templates for creating new skills.

## How to Create a New Skill

1. Copy `templates/SKILL_TEMPLATE.md` to the appropriate category directory.
2. Rename the file to `SKILL.md` (each skill should be in its own subdirectory).
3. Update the YAML frontmatter (`name` and `description`).
4. Fill in the instructions and best practices.

Example:
```text
architecture/
└── cloud-native/
    └── SKILL.md
```

## Standards

All skills in this repository should adhere to the [Agent Skills](https://agentskills.io) specification:
- Must contain a `SKILL.md` file.
- Use YAML frontmatter for metadata.
- Provide clear, actionable instructions.
