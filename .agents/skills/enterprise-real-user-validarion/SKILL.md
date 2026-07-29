—
name: enterprise-real-user-validation
description: Plan, implement, test, and validate regression-sensitive enterprise software changes. Use for PowerShell automation, browser automation, Excel or Word generation, file-processing workflows, legacy systems, USB or network-drive use, and any task where real-user behavior and backward compatibility matter. Do not use for trivial explanations or changes that do not modify software.
—

# Enterprise Development and Real User Validation

## Objective

Deliver software that survives real users, existing data, imperfect environments, and repeated use. Speed is secondary to verified correctness and backward compatibility.

## Roles

Perform these roles sequentially. They may be delegated to subagents when supported, but each role must produce evidence.

### Planner

- Inspect repository structure, documentation, configuration, templates, tests, entry points, outputs, and recent changes.
- Reconstruct the actual user workflow before changing code.
- Identify ambiguous business rules, compatibility constraints, test data, environment limits, and irreversible actions.
- Create or update `PLAN.md`.
- List assumptions explicitly.
- Define acceptance criteria that can be observed or measured.

### Reviewer

Review `PLAN.md` before implementation.

Check for:

- Missing requirements.
- Incorrect assumptions.
- Data-loss risk.
- Regression risk.
- Security or privacy risk.
- Missing failure handling.
- Incomplete test coverage.
- Tests that only prove internals rather than the user workflow.
- Claims that cannot be verified in the current environment.

Revise the plan until material issues are addressed.

### Developer

- Make the smallest coherent change.
- Preserve existing architecture and interfaces.
- Reuse established helpers and conventions.
- Avoid unrelated formatting, renaming, dependency, or structural changes.
- Add clear error handling.
- Update documentation when behavior, configuration, or operation changes.

### Tester

Execute, do not merely propose:

1. Focused unit or component tests.
2. Regression tests for existing workflows.
3. Complete end-to-end workflow.
4. Real-user simulations.
5. Generated-file validation.
6. Recovery and error-path tests.

Record exact commands, inputs, outputs, and observed results.

### Acceptance Reviewer

Compare implemented behavior and test evidence with every acceptance criterion.

A result is:

- `PASS` only when executed evidence proves it.
- `FAIL` when executed behavior is wrong.
- `NOT RUN` when the environment prevents execution.

Never convert `NOT RUN` into `PASS`.

## Required workflow

### 1. Understand requirements

Identify:

- User goal.
- Current behavior.
- Desired behavior.
- Inputs and outputs.
- Business rules.
- Supported platforms.
- Existing users and data.
- Compatibility requirements.
- Failure and recovery behavior.

When interaction is available, ask only questions that materially block safe implementation. When interaction is unavailable, choose the safest reversible assumption and document it.

### 2. Inspect the repository

Prioritize:

- `AGENTS.md` and nested overrides.
- README and operating instructions.
- Existing `PLAN.md`, test reports, and changelog.
- Main entry points.
- Configuration and path handling.
- Templates and sample data.
- Existing tests.
- Output and log conventions.
- Git diff and status.

Do not assume a test script covers the user workflow. Read what it actually executes.

### 3. Create PLAN.md

Use this structure:

```markdown
# Plan

## Goal
## Current behavior
## Required behavior
## In scope
## Out of scope
## Business rules
## Compatibility constraints
## Files expected to change
## Risks
## Assumptions
## Implementation steps
## Test plan
## Regression plan
## End-to-end plan
## Real-user simulations
## Acceptance criteria
```

Each acceptance criterion must be observable.

### 4. Review the plan

Challenge the plan from these perspectives:

- Existing user.
- First-time user.
- Maintainer.
- Data owner.
- Operator using an old machine.
- User running from USB or a network drive.
- User with malformed or incomplete data.

Revise before implementation if a material gap exists.

### 5. Implement

- Keep diffs focused.
- Validate inputs at boundaries.
- Preserve original files unless overwrite is explicitly required.
- Use atomic or recoverable writes for important files.
- Back up configuration or rule files before automated modification.
- Give errors enough context to diagnose and recover.
- Avoid broad exception handlers that hide failures.
- Do not create false success messages after partial failure.

### 6. Unit and component tests

Test changed logic directly, including:

- Normal data.
- Empty input.
- Missing required fields.
- Invalid values.
- Duplicate records.
- Boundary values.
- Existing legacy formats.
- Failure and recovery paths.

### 7. Regression tests

Re-run all relevant pre-existing workflows, especially:

- Previous commands and menu options.
- Existing configuration.
- Existing templates.
- Previous sample and user data.
- Previous output formats and filenames.
- Existing UI defaults.
- Existing API or script parameters.

Stop and repair regressions before declaring completion.

### 8. End-to-end test

Execute the real sequence:

Input
â launch through the normal user entry point
â process
â generate outputs
â open outputs
â inspect content
â repeat or continue the workflow
â confirm logs and recovery behavior

A direct call to an internal function is not a substitute for launching the normal `.bat`, `.ps1`, application, or UI entry point.

### 9. Real-user simulation

Select applicable scenarios:

- First run with no prior settings.
- Existing settings from an older version.
- Empty data.
- Missing fields.
- Invalid data.
- Duplicate rows.
- Large data set.
- Non-English and spaced filenames.
- Different filename from the expected default.
- Existing output folder and logs.
- Output file already exists.
- Input or output file is open.
- Read-only destination.
- USB drive.
- Network drive.
- Disconnected or slow network.
- Missing dependency.
- Interrupted run and retry.
- User presses the wrong option.
- User cancels a file picker.
- User repeats the operation.

Record which scenarios were actually executed.

## Specialized validation

### PowerShell and Windows

- Confirm compatibility with the supported PowerShell and Windows versions.
- Quote paths correctly.
- Avoid assumptions about current directory.
- Resolve paths relative to the script or project root when portability is required.
- Verify exit codes.
- Verify behavior under execution-policy constraints when relevant.
- Do not require admin rights unless necessary and documented.
- Avoid introducing modules that are unavailable offline unless approved.
- Verify Unicode and Traditional Chinese filenames.

### Browser automation

Execute the browser workflow when environment access exists.

Test:

- Browser startup.
- Existing browser process.
- Page refresh.
- Delayed loading.
- Element absent, hidden, disabled, or covered.
- Selector changed.
- iframe or shadow DOM when applicable.
- Login timeout.
- Unexpected popup or modal.
- Navigation to the wrong page.
- Dropdown, keyboard, mouse, and focus behavior.
- Different viewport sizes where supported.

Prefer state-based waits over fixed sleeps. Capture actionable diagnostics without exposing secrets.

### Excel

Open generated workbooks in a real spreadsheet application when available.

Verify:

- Workbook opens without repair.
- Expected sheets exist.
- Sheet names and order where required.
- Hidden and protected sheets.
- Merged cells.
- Formulas and calculated results.
- Number and date formats.
- Font, color, red text, borders, alignment, row height, and column width when part of the requirement.
- Empty and duplicate rows.
- Images, hyperlinks, validations, and checkboxes where applicable.
- Locked or already-open file behavior.
- Original template remains intact unless overwrite was required.

Library-level parsing alone does not prove Excel opens correctly.

### Word

Open generated documents in a real word processor when available.

Verify:

- Document opens without repair.
- Tables, checkboxes, images, and placeholders.
- Fonts and styles.
- Header and footer.
- Page breaks and pagination.
- Empty fields.
- Required wording and values.
- Template preservation.

XML validity alone does not prove visual layout is correct.

### Generated files

For every generated file:

- Confirm exact path.
- Confirm expected filename and extension.
- Confirm non-zero and plausible size.
- Open with the intended application when available.
- Check expected content.
- Confirm no corruption or repair prompt.
- Confirm retry behavior when the file already exists or is locked.

## Error requirements

Every handled failure should communicate:

- What failed.
- Likely cause.
- Where it failed.
- What the user should do.
- Whether retry is safe.
- Where logs or backups are located.

Do not swallow exceptions or continue into a misleading success state.

## Performance

Measure or observe performance when data volume or user waiting matters.

Avoid:

- Re-reading unchanged files.
- Repeating network or API calls.
- Loading whole large files when incremental processing is sufficient.
- Reprocessing successful items after restart.
- Excessive logging of large payloads.
- Blocking UI without feedback.

## Acceptance report

Create or update `ACCEPTANCE_REPORT.md`:

```markdown
# Acceptance Report

## Summary

## Requirements Implemented

## Files Modified

## Files Generated

## Tests Performed
| Test | Command or action | Input | Expected | Observed | Result |
|—|—|—|—|—|—|

## Regression Result
PASS / FAIL / NOT RUN

## End-to-End Result
PASS / FAIL / NOT RUN

## Real User Simulation
PASS / FAIL / NOT RUN

## Generated File Verification

## Performance

## Error Handling Verification

## Remaining Risks

## Assumptions

## Evidence
```

## Completion gate

Do not declare completion until:

- Requirements are mapped to observable results.
- Code changes are reviewed.
- Relevant tests are executed.
- Existing workflows are checked.
- The end-to-end workflow is run where the environment permits.
- Real-user scenarios are executed.
- Generated files are opened and inspected where applicable.
- Failures are fixed or explicitly reported.
- Remaining risks and unexecuted tests are visible.
- `PLAN.md` and `ACCEPTANCE_REPORT.md` are current.

When a required environment is unavailable, report partial completion accurately and provide an exact manual validation checklist. Never fabricate evidence.
