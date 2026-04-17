---
name: create-state
description: Creates or updates a Feature Status file to track implementation progress for a feature. Summarizes tasks, progress, blockers, risks, and open questions. Use to initialize state after task creation or update it during implementation.
---

# State File Creation and Update

## Procedures

**Step 1: Validate Prerequisites**
1. Confirm the timestamped feature directory has been provided using the pattern `docs/[timestamp]-prd-[feature-slug]/`.
2. Verify that at least one relevant document exists in the directory, such as `prd.md`, `design.md`, `spec.md`, or `tasks.md`.

**Step 2: Initialize or Analyze State (Mandatory)**
1. If `state.md` does not exist, initialize it using `assets/state-template.md`.
2. If `state.md` already exists, read it fully before updating it.
3. Read `tasks.md` if it exists to extract task structure and completion state.
4. If `tasks.md` does not exist, keep the `Task Progress` section empty or marked as pending task creation.

**Step 3: Update Progress (Mandatory)**
1. If `tasks.md` exists, map tasks from `tasks.md` into the `Task Progress` section in `state.md`.
2. Update the status of each task using this set: `Not Started`, `In Progress`, `Ready for QA`, `Completed`, `Blocked`.
3. Calculate overall progress percentage from completed main tasks when task data exists.
4. If task data does not exist, preserve the existing percentage or use `0%`.

**Step 4: Update Blockers, Risks, and Questions (Mandatory)**
1. Identify current blockers or risks from the implementation context and project documents.
2. Record unresolved questions that need follow-up.
3. Update the changelog with a brief summary of the current revision.

**Step 5: Save the State File (Mandatory)**
1. Save the state file to: `./docs/[timestamp]-prd-[feature-slug]/state.md`.

**Step 6: Report Results**
1. Provide the final file path.
2. Provide a brief summary of the state update.

## Core Principles
- The state file is the source of truth for current feature progress.
- Keep it concise and focused on current execution status.
- Update it whenever tasks move, blockers appear, or decisions change.

## Quality Checklist
- [ ] Existing task structure incorporated when available.
- [ ] Overall progress percentage updated.
- [ ] Current status updated.
- [ ] Blockers, risks, and questions recorded.
- [ ] Changelog updated.
- [ ] File saved to `./docs/[timestamp]-prd-[feature-slug]/state.md`.

## Error Handling
- If `tasks.md` is missing, keep the `Task Progress` section explicitly marked as pending.
- If the output directory is invalid or missing, report the error and halt.
