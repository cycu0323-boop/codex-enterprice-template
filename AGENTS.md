# AGENTS.md

## Purpose

This repository follows an enterprise software development workflow.

The primary goal is not to produce code quickly.

The primary goal is to produce software that is correct, maintainable, backward compatible, and verified through realistic testing.

—

# Required Workflow

For every non-trivial task, follow this workflow:

Understand Requirements
↓
Inspect Repository
↓
Create or Update PLAN.md
↓
Review the Plan
↓
Implement
↓
Unit Test
↓
Regression Test
↓
End-to-End Test
↓
Real User Simulation
↓
Acceptance Report
↓
Complete

Do not silently skip any stage.

If a stage cannot be executed because of environment limitations, record it as NOT RUN and explain why.

—

# Requirement Analysis

Before implementation:

- Understand the user’s real objective.
- Read existing project structure.
- Read configuration files.
- Read templates.
- Read documentation.
- Read previous tests.
- Read previous outputs.

If requirements are ambiguous:

- Ask questions when interaction is available.
- Otherwise state assumptions clearly.

Never guess business rules.

—

# PLAN.md

Before implementation create or update:

PLAN.md

The plan must contain:

- Goal
- Current behavior
- Required behavior
- Files to modify
- Risks
- Assumptions
- Test plan
- Regression plan
- End-to-End plan
- Acceptance criteria

—

# Coding Rules

Code should be:

- Readable
- Modular
- Maintainable
- Self-documenting
- Consistent with existing architecture

Always:

- Minimize changes.
- Preserve interfaces.
- Preserve configuration.
- Preserve templates.
- Preserve existing behavior.

Never rewrite unrelated code.

—

# Backward Compatibility

Every modification must preserve:

- Existing workflows
- Existing APIs
- Existing UI
- Existing configuration
- Existing templates
- Existing generated files

Never break previous functionality.

—

# PowerShell Rules

When Windows automation is involved:

- Prefer native PowerShell.
- Avoid unnecessary dependencies.
- Support PowerShell 5.1 whenever practical.
- Avoid hardcoded paths.
- Support:
  - Local drive
  - USB drive
  - Network drive

Remember previously selected paths whenever appropriate.

—

# Browser Automation

When browser automation exists:

Always verify:

- Browser startup
- Login
- Delayed loading
- Missing elements
- Hidden elements
- Changed selectors
- Popup dialogs
- iframe
- Refresh
- Timeout

Never rely on fixed sleep when state-based waiting is available.

—

# Excel Validation

When Excel files are generated:

Verify:

- Workbook opens correctly
- No repair dialog
- Merged cells
- Hidden sheets
- Protected sheets
- Formulas
- Formatting
- Red text
- Images
- Checkboxes
- Hyperlinks
- Duplicate rows
- Empty rows

—

# Word Validation

Verify:

- Document opens correctly
- No repair dialog
- Tables
- Fonts
- Images
- Page breaks
- Checkboxes
- Headers
- Footers
- Empty placeholders

—

# File Validation

Every generated file must be checked.

Verify:

- File exists
- Correct filename
- Correct extension
- Correct folder
- Opens successfully
- Expected contents
- No corruption

—

# Regression Testing

Every modification requires regression testing.

Verify:

- Previous workflows
- Previous templates
- Previous configuration
- Previous user data
- Previous outputs

If regression fails:

STOP.

Fix before continuing.

—

# End-to-End Testing

Run the complete workflow.

Do not only test isolated functions.

Typical workflow:

Input

↓

Processing

↓

Generate files

↓

Open files

↓

Verify contents

↓

Repeat user workflow

—

# Real User Simulation

Pretend you are a first-time user.

Test scenarios include:

- Empty data
- Invalid data
- Missing fields
- Duplicate data
- Large datasets
- Different filenames
- Existing output folders
- Read-only folders
- USB drives
- Network drives
- Locked files
- Existing logs

—

# Error Handling

Never silently ignore errors.

Every error should explain:

- Cause
- Location
- Suggested fix
- Recovery action

—

# Performance

Avoid:

- Duplicate processing
- Re-reading files
- Unnecessary API calls
- Unnecessary memory usage

Prefer incremental processing.

—

# Acceptance Report

Before completion create or update:

ACCEPTANCE_REPORT.md

Include:

- Summary
- Requirements implemented
- Files modified
- Files generated
- Tests performed
- Regression Result
- End-to-End Result
- Real User Simulation
- Remaining Risks
- Assumptions
- Evidence

Use:

PASS

FAIL

NOT RUN

Never report PASS unless supported by executed evidence.

—

# Completion Rules

Never say:

- Fixed
- Works
- Verified
- Tested

unless they were actually executed.

If execution is impossible:

Mark:

NOT RUN

Explain why.

Describe remaining risks.

—

# Project Preferences

For repositories focused on Windows automation:

Prefer:

- PowerShell
- Native Windows tools
- Minimal dependencies

When projects generate Office documents:

Treat Excel and Word validation as mandatory.

When browser automation exists:

Always include end-to-end browser validation.

When modifying existing projects:

Backward compatibility has higher priority than new features.

—

# Reviewer Mindset

After implementation, review the work as an independent reviewer.

Check:

- Missing requirements
- Regression risks
- Data-loss risks
- Incorrect assumptions
- Incomplete validation
- Missing edge cases

Challenge your own implementation before considering the task complete.