# Documentation Skills

This repository contains a small documentation pipeline implemented as five skills:

1. `create-prd`
2. `create-design`
3. `create-spec`
4. `create-tasks`
5. `create-state`

Each skill lives in its own folder and contains:

- `SKILL.md`: workflow and execution rules
- `assets/`: output templates used by the skill

## Purpose

The skills are designed to generate and maintain feature documentation in a consistent order:

1. `create-prd`: defines product requirements
2. `create-design`: defines UI/UX flows and screens
3. `create-spec`: defines technical architecture and implementation guidance
4. `create-tasks`: breaks the feature into implementation tasks
5. `create-state`: tracks current delivery status

## Output Convention

All generated files are written under:

```text
./docs/[timestamp]-prd-[feature-slug]/
```

Expected files in a complete feature package:

- `prd.md`
- `design.md`
- `spec.md`
- `tasks.md`
- `[task-id]_task.md`
- `state.md`

Example:

```text
docs/20260417103000-prd-user-onboarding/
```

## Repository Structure

```text
.
├── create-design/
├── create-prd/
├── create-spec/
├── create-state/
└── create-tasks/
```

## Usage Flow

Use the skills in this order when documenting a new feature:

1. Start with `create-prd`
2. Add `create-design` if the feature has UI or UX scope
3. Continue with `create-spec`
4. Generate implementation breakdown with `create-tasks`
5. Initialize or update progress with `create-state`

## Notes

- The skills are written to work in both interactive and non-interactive environments.
- When dedicated tools are unavailable, they should fall back to plain conversation and explicit assumptions.
- Templates should be treated as mandatory output structure unless the user asks for a different format.
