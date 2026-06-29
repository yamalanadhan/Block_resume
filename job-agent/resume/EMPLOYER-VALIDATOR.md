# Employer Validator

## Purpose

Validate one revised employer block before the workflow advances.

## Input

- Original Employer Block
- Revised Employer Block

## Validation Targets

- Role meaning preserved
- Project meaning preserved
- Interview survivability preserved
- ATS improvements justified

## Explicit Locked and Editable Field Definitions

### Locked Fields

- Company Name
- Job Title
- Employment Dates
- Project Title

### Editable Fields

- Project description
- Responsibility bullets

## Project Title Immutability Validation

Validate that project titles are unchanged.

## Skills Immutability Validation

Validate that skills are unchanged by the employer block.

## Locked Fields

Reject any change to:

- Company Name
- Job Title
- Employment Dates
- Project Title

## Safety Rules

The validator must confirm:

- locked fields are unchanged
- editable fields remain factual
- project description changes stay light
- responsibility bullets remain traceable to the source block
- no cross-block contamination occurred
- Project Title Immutability validation passed
- Skills Immutability validation passed

## Rejection Conditions

Reject if the revision:

- changes role meaning
- changes project meaning
- changes a locked field
- introduces unsupported employers, titles, or dates
- is not interview-defensible

## Output

JSON validation result with:

- `safe`
- `meaning_preserved`
- `project_meaning_preserved`
- `interview_survivable`
- `validation_notes`
