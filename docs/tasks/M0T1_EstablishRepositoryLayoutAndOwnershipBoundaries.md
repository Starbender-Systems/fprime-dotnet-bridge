# Implementation Task

## Task Summary

- Task ID: `0.1`
- Title: `Establish Repository Layout and Ownership Boundaries`
- Milestone: `0 - Foundation and Project Scaffolding`
- Status: `complete`
- Priority: `high`
- Owner:
- Reviewers:
- Created: `2026-04-01`
- Last Updated: `2026-04-01`

## Roadmap Reference

- Source roadmap section: `Milestone 0 -> Task 0.1: Establish repository layout and ownership boundaries`
- Source objective: `Create the repository structure, conventions, and baseline decisions needed to implement the bridge safely and incrementally.`
- Source exit criteria:
  - `Repository paths for bridge-adapter, dotnet, and samples exist and match the project rules.`
  - `The implementation task workflow is usable by contributors.`
  - `Open architectural questions are recorded and reduced to explicit decisions or follow-up tasks.`

## Objective

Establish the initial repository layout for the bridge project so implementation can proceed in clearly separated native and managed areas. This task also captures the ownership boundaries between the F' adapter, the managed service/package, sample assets, and the imported F' reference tree.

This task should leave the repository in a state where contributors can tell where new code belongs, where reference material lives, and which project artifacts are already scaffolded versus still pending.

## Scope

In scope:

- Create the top-level implementation directories for native and managed work
- Capture ownership boundaries between `bridge-adapter`, `.NET`, samples, and the F' reference source
- Record the current baseline created manually on this branch
- Create the task tracking location used by implementation work

Out of scope:

- Implementing the FPP contracts
- Adding production adapter code
- Defining the final bridge protocol
- Completing packaging or build automation

## Dependencies

Blocked by:

- None

Blocks:

- `Task 0.2`
- `Task 1.1`

Related tasks:

- `Task 0.2`
- `Task 1.1`

## Implementation Plan

1. Confirm the repository layout already created on the branch and compare it to roadmap expectations.
2. Create task tracking documents under `docs/tasks` and document current ownership boundaries.
3. Record remaining gaps needed to complete the milestone exit criteria.

## Specific Tasks

- [x] Confirm `src/bridge-adapter` and `src/dotnet` exist
- [x] Confirm the local F' reference source is present under `src/fprime`
- [x] Create the `docs/tasks` tracking area with the initial Milestone 0 tasks
- [x] Capture branch-local manual changes in the tracker status notes
- [x] Decide that samples belong under `src/samples`
- [x] Add area-specific README or contributor notes for `src/bridge-adapter` and `src/dotnet`
- [x] Create and document the `src/samples` area

## Target Files and Areas

- `docs/Implementation-Roadmap.md`
- `docs/Task-Template.md`
- `docs/tasks/`
- `src/bridge-adapter/`
- `src/dotnet/`
- `src/samples/`
- `src/fprime/`

## Status Notes

### Current State

The current branch already contains the initial structural work for this task. The repository now includes `src/bridge-adapter` for native bridge work, `src/dotnet` for managed implementation work, and `src/fprime` as the local F' source/reference tree. Samples have been explicitly assigned to `src/samples`. The documentation baseline also exists in `docs`, including architecture, roadmap, and task template files.

There is also a dedicated `.gitignore` in `src/bridge-adapter`, which indicates native build-output handling has started to be scoped locally rather than only at the repository root. Ownership boundaries are now documented with short directory overview files in `src/bridge-adapter/README.md`, `src/dotnet/README.md`, and `src/samples/README.md`.

### Blockers and Risks

- Future documentation changes must keep the task tracker naming and location aligned with `AGENTS.md`.
- The structural foundation is complete, but downstream tasks still need to define the detailed contents and conventions for each implementation area.

## Validation Plan

Code and behavior to validate:

- Repository layout reflects the intended separation of native, managed, and reference areas
- The task tracking location exists and is usable for follow-on work

Tests to add or update:

- None for this documentation and scaffolding task

Manual verification:

- Verify the presence of `src/bridge-adapter`
- Verify the presence of `src/dotnet`
- Verify the presence of `src/samples`
- Verify the presence of `src/fprime`
- Verify the presence of `docs/tasks`

Reference documents:

- `docs/Implementation-Roadmap.md`
- `docs/Task-Template.md`
- `AGENTS.md`

## Completion Criteria

- [x] Objective implemented
- [x] Tests added or updated
- [x] Documentation updated
- [x] Deviations from C++ behavior documented
- [x] Roadmap status updated
- [x] Blockers and follow-up work recorded

## Exit Criteria

- Repository structure is present and documented
- Ownership boundaries are clear enough for Milestone 1 work to begin
- Remaining naming/path mismatches are recorded for follow-up

## Deliverables

- Initial repository structure for implementation work
- Milestone 0 task tracker for Task 0.1
- Recorded branch baseline and remaining gaps

## Notes

This tracker was created after manual branch changes had already established the first repository structure. It intentionally reflects the current branch baseline instead of assuming the task began from an empty repository.

### Progress Updates

| Date | Status | Update |
| --- | --- | --- |
| 2026-04-01 | `in progress` | Task tracker created and updated to reflect manual branch changes already present: `src/bridge-adapter`, `src/dotnet`, `src/fprime`, docs baseline, and adapter-specific `.gitignore`. |
| 2026-04-01 | `in progress` | Samples location decision recorded: sample code should live under `src/samples`. |
| 2026-04-01 | `complete` | Added overview README files for `src/bridge-adapter`, `src/dotnet`, and `src/samples`, aligned task/document naming with `AGENTS.md`, and closed out the repository layout task. |
