---
name: create-design
description: Creates a Design Specification from an existing PRD. Defines user flows, screen layouts, components, responsive behavior, and accessibility requirements. Use when the user asks to design the interface, create mockups, or define user flows. Do not use for product requirements (PRD) or technical implementation details (Spec).
---

# Design Specification Creation

## Procedures

**Step 1: Validate Prerequisites**
1. Confirm the timestamped PRD directory has been provided using the pattern `docs/[timestamp]-prd-[feature-slug]/`.
2. Verify the PRD exists at `docs/[timestamp]-prd-[feature-slug]/prd.md`. If missing, halt.

**Step 2: Analyze PRD (Mandatory)**
1. Read the PRD completely to extract user stories, personas, experience goals, and constraints.
2. Identify the functionality that requires UI, UX, or interaction design.

**Step 3: Clarify Design Requirements (Mandatory)**
1. Ask focused clarification questions covering:
   - Specific UI elements and layouts.
   - Design system or brand guidelines to follow.
   - Key interactions and transitions.
   - Device and platform priorities.
2. Use the interaction mechanism available in the current environment. If no dedicated question tool exists, ask in plain conversation.
3. If no clarification is possible, proceed with explicit design assumptions and record them in the design spec.

**Step 4: Plan the Design (Mandatory)**
1. Create a design plan that includes:
   - Primary screens and components.
   - Key user flows to document.
   - Responsive and accessibility considerations.
2. Present the plan to the user when collaboration is interactive.

**Step 5: Draft the Design Spec (Mandatory)**
1. Read the template at `assets/design-template.md`.
2. Focus on UI/UX, user flows, and accessibility.
3. Use Mermaid diagrams when they improve clarity; otherwise use structured text for simple flows.
4. Provide detailed descriptions for each primary screen or state.
5. Do NOT deviate from the template structure.

**Step 6: Save the Design Spec (Mandatory)**
1. Save the design spec to: `./docs/[timestamp]-prd-[feature-slug]/design.md`.

**Step 7: Report Results**
1. Provide the final file path.
2. Provide a brief summary of the design outcome.

## Core Principles
- Design for usability, accessibility, and clarity.
- User flows define the path; screen descriptions define the destination.
- Follow the project's established design language when one exists.
- Keep assumptions visible when design inputs are incomplete.

## Quality Checklist
- [ ] PRD reviewed.
- [ ] Design clarifications answered or assumptions documented.
- [ ] Design plan created.
- [ ] Design spec generated using the template.
- [ ] User flows documented with Mermaid or structured text.
- [ ] File saved to `./docs/[timestamp]-prd-[feature-slug]/design.md`.

## Error Handling
- If the PRD is missing, halt and ask the user to create it first via the `create-prd` skill.
- If the output file already exists, confirm before overwriting.
