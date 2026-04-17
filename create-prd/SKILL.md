---
name: create-prd
description: Creates Product Requirements Documents (PRDs) from feature requests using a structured workflow of clarification, planning, and drafting. Outputs a standardized PRD to the project documentation directory. Use when the user asks to create a PRD, define requirements, or document a new feature. Do not use for technical specifications, task breakdowns, or implementation planning.
---

# PRD Creation

## Procedures

**Step 1: Validate Prerequisites**
1. Confirm the feature name or description has been provided.
2. Derive the feature slug in kebab-case.
3. Generate a creation timestamp in the format `YYYYMMDDHHmmss`.
4. Use the output directory pattern: `./docs/[timestamp]-prd-[feature-slug]/`.

**Step 2: Clarify Requirements (Mandatory)**
1. Ask clarification questions before generating any content.
2. Use whatever interaction mechanism is available in the current environment. If no dedicated question tool exists, ask in plain conversation.
3. Cover the full clarification checklist:
   - **Problem and Objectives**: what problem to solve, measurable goals.
   - **Users and Stories**: primary users, user stories, main flows.
   - **Core Functionality**: inputs, outputs, actions, constraints.
   - **Scope and Planning**: what is NOT included, dependencies, rollout boundaries.
   - **Design and Experience**: UI/UX expectations and accessibility requirements.
4. If clarification is impossible, proceed with explicit assumptions and record them in the PRD.

**Step 3: Plan the PRD (Mandatory)**
1. Create a short drafting plan including:
   - Section-by-section approach.
   - Areas that require domain validation or research.
   - Assumptions and dependencies.
2. Present the plan to the user when collaboration is interactive.
3. If the environment is non-interactive, continue with the plan and keep assumptions explicit.

**Step 4: Draft the PRD (Mandatory)**
1. Read the template at `assets/prd-template.md`.
2. Focus on WHAT and WHY, never on HOW.
3. Include numbered functional requirements.
4. Keep the document under 2,000 words unless the user explicitly asks for more.
5. Do NOT deviate from the template structure.

**Step 5: Save the PRD (Mandatory)**
1. Create the directory: `./docs/[timestamp]-prd-[feature-slug]/`.
2. Save the PRD to: `./docs/[timestamp]-prd-[feature-slug]/prd.md`.

**Step 6: Report Results**
1. Provide the final file path.
2. Provide a brief summary of the PRD outcome.
3. Suggest the next logical step, usually `create-design` or `create-spec`.

## Core Principles
- Clarify before planning; plan before drafting.
- Minimize ambiguity; prefer measurable statements.
- PRD defines outcomes and constraints, not implementation.
- Always consider usability and accessibility.
- Keep assumptions visible when information is incomplete.

## Quality Checklist
- [ ] Clarification questions completed or explicit assumptions documented.
- [ ] Drafting plan created.
- [ ] PRD generated using the template.
- [ ] Numbered functional requirements included.
- [ ] File saved to `./docs/[timestamp]-prd-[feature-slug]/prd.md`.
- [ ] Final path provided.

## Error Handling
- If the user provides insufficient context, ask follow-up questions before proceeding whenever possible.
- If the template file is missing, report the error and halt.
- If the output directory already exists, confirm before overwriting.
