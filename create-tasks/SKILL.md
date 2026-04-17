---
name: create-tasks
description: Converts a PRD and Spec into a detailed, sequenced list of implementation tasks. Each main task is a functional, incremental deliverable with scoped subtasks and test expectations. Outputs `tasks.md`, individual main-task files, and initializes `state.md`. Use when the user asks to create tasks, break down work, or plan implementation from existing documentation. Do not use for PRD creation, spec creation, or direct implementation.
---

# Task Creation

## Procedures

**Step 1: Validate Prerequisites**
1. Confirm the timestamped PRD directory has been provided using the pattern `docs/[timestamp]-prd-[feature-slug]/`.
2. Verify the PRD exists at `docs/[timestamp]-prd-[feature-slug]/prd.md`. If missing, halt.
3. Verify the Spec exists at `docs/[timestamp]-prd-[feature-slug]/spec.md`. If missing, halt.

**Step 2: Analyze Inputs (Mandatory)**
1. Read the PRD completely to extract requirements.
2. Read `design.md` if it exists to capture UI and UX requirements.
3. Read the Spec completely to extract technical decisions and sequencing constraints.
4. Identify components, dependencies, and delivery slices.

**Step 3: Generate the High-Level Task List (Mandatory)**
1. Present the high-level task list to the user for approval before generating files when collaboration is interactive.
2. Organize tasks by logical deliverable.
3. Order tasks by dependency, with foundational work before dependents.
4. Make each main task a functional, incremental deliverable.
5. Include test work inside each main task.
6. Limit the plan to a maximum of 15 main tasks unless the user asks for a finer breakdown.
7. If the environment is non-interactive, proceed with explicit assumptions and note that approval was not available.

**Step 4: Generate Task Files (Mandatory)**
1. Read `assets/tasks-template.md` and `assets/task-template.md`.
2. Create `./docs/[timestamp]-prd-[feature-slug]/tasks.md`.
3. Create one file per main task using the filename pattern `./docs/[timestamp]-prd-[feature-slug]/[task-id]_task.md`, where `task-id` is the main task ID such as `1.0` or `2.0`.
4. Use `X.0` for main task IDs.
5. Use `X.Y` for subtasks listed inside the parent task file. Do not create separate files for subtasks.
6. Do NOT repeat implementation details already captured in `spec.md`; reference them instead.

**Step 5: Initialize the State File (Mandatory)**
1. Initialize `state.md` after generating tasks.
2. If the current environment supports invoking sibling skills, use `create-state`.
3. Otherwise, create `state.md` directly from `create-state/assets/state-template.md` and populate it from `tasks.md`.

**Step 6: Report Results**
1. Present all generated files to the user, including `state.md`.
2. Await confirmation before implementation begins when collaboration is interactive.

## Guidelines
- Assume the primary reader is a junior developer.
- Group tasks by logical deliverable.
- Make each main task independently completable.
- Define clear scope and deliverables for each task.
- Include unit, integration, and E2E expectations only when applicable.
- Do NOT implement anything.

## Quality Checklist
- [ ] PRD reviewed.
- [ ] Design reviewed when available.
- [ ] Spec reviewed.
- [ ] High-level task list approved or assumption-based fallback documented.
- [ ] Task files generated using templates.
- [ ] `state.md` initialized.
- [ ] Each main task includes scoped subtasks and test expectations.
- [ ] Files saved to `./docs/[timestamp]-prd-[feature-slug]/`.

## Error Handling
- If the PRD or Spec is missing, halt and direct the user to `create-prd` or `create-spec`.
- If the user rejects the high-level task list, revise it and re-present it.
- If the output directory already contains task files, confirm before overwriting.
