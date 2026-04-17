---
name: create-spec
description: Creates Technical Specifications from existing PRDs, translating product requirements into architectural decisions and implementation guidance. Performs repository analysis first, then uses available references or research tools only when needed. Use when the user asks to create a tech spec, define architecture, or plan implementation for a feature with an existing PRD. Do not use for PRD creation, task breakdowns, or direct code implementation.
---

# Technical Specification Creation

## Procedures

**Step 1: Validate Prerequisites**
1. Confirm the timestamped PRD directory has been provided using the pattern `docs/[timestamp]-prd-[feature-slug]/`.
2. Verify the PRD exists at `docs/[timestamp]-prd-[feature-slug]/prd.md`. If missing, halt and report.

**Step 2: Analyze Product Inputs (Mandatory)**
1. Read the PRD completely.
2. Read the Design Spec at `docs/[timestamp]-prd-[feature-slug]/design.md` if it exists.
3. Identify technical constraints, success criteria, UX-driven requirements, and integration expectations.

**Step 3: Deep Project Analysis (Mandatory)**
1. Explore the codebase to discover files, modules, interfaces, and integration points.
2. Map symbols, dependencies, and critical paths.
3. Analyze callers/callees, config, middleware, persistence, concurrency, error handling, tests, and infrastructure.
4. Explore solution strategies, patterns, risks, and alternatives before choosing an approach.

**Step 4: Research (As Needed)**
1. Consult local project docs, existing code, and official framework documentation first.
2. Use MCP tools, web search, or external references only when they are available and materially improve accuracy.
3. If external research tools are unavailable, continue using local context and document open assumptions or unknowns.

**Step 5: Technical Clarifications (Mandatory When Needed)**
1. Ask focused clarification questions only after exploring the product documents and repository.
2. Cover unresolved areas such as:
   - Domain rules.
   - Data flow.
   - External dependencies.
   - Key interfaces.
   - Test scenarios.
3. Use plain conversation if no dedicated question tool exists.
4. If clarification is not possible, proceed with explicit assumptions and call out the risks.

**Step 6: Standards and Skill Alignment (Mandatory)**
1. Identify relevant skills, conventions, or procedural guides available in the current workspace or environment.
2. Highlight meaningful deviations, with justification and compliant alternatives when applicable.

**Step 7: Generate the Spec (Mandatory)**
1. Read the template at `assets/spec-template.md`.
2. Provide architecture overview, component design, interfaces, data models, endpoints, integration points, impact analysis, test strategy, sequencing, and observability.
3. Focus on HOW, not WHAT.
4. Avoid repeating PRD content unless needed for context.
5. The spec is about architecture and implementation guidance, not full implementation code.
6. Keep under ~2,000 words unless the user asks for more.
7. Do NOT deviate from the template structure.
8. Prefer existing libraries and project patterns over custom solutions.

**Step 8: Save the Spec (Mandatory)**
1. Save to: `docs/[timestamp]-prd-[feature-slug]/spec.md`.
2. Confirm the write operation and path.

## Core Principles
- The spec focuses on HOW, not WHAT.
- Prefer simple, evolutionary architecture with clear interfaces.
- Design for testability and observability from the start.
- Prefer existing libraries and project patterns over custom solutions.
- Make assumptions and risks explicit when information is incomplete.

## Quality Checklist
- [ ] PRD reviewed.
- [ ] Design Spec reviewed when present.
- [ ] Deep repository analysis completed.
- [ ] Technical clarifications answered or assumptions documented.
- [ ] Spec generated using the template.
- [ ] Relevant workspace skills or conventions reviewed when available.
- [ ] File written to `./docs/[timestamp]-prd-[feature-slug]/spec.md`.
- [ ] Final output path provided and confirmed.

## Error Handling
- If the PRD does not exist at the expected path, halt and ask the user to create it first via the `create-prd` skill.
- If external research tools are unavailable, continue with local context and state the limitation.
- If the output file already exists, confirm before overwriting.
