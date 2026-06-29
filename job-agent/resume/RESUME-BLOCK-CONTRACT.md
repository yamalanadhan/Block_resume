# Resume Block Contract

## Purpose

Define the canonical block model for phased resume tailoring.

## Block Taxonomy

1. `PROFILE_SUMMARY`
2. `SKILLS`
3. `EMPLOYER`
4. `EDUCATION`
5. `LEADERSHIP`
6. `PROJECTS`

## Field Taxonomy

### PROFILE_SUMMARY

- Summary bullets

### SKILLS

- Technical skills
- Certifications

### EMPLOYER

- Company name
- Job title
- Employment dates
- Project title
- Project description
- Responsibility bullets

### EDUCATION

- Education entries

### LEADERSHIP

- Leadership entries

### PROJECTS

- Standalone project entries

## Lock Matrix

### Locked

- Technical Skills
- Certifications
- Education
- Leadership
- Standalone Projects Section
- Company Names
- Job Titles
- Employment Dates
- Project Titles

### Editable

- Profile Summary
- Work Experience Project Descriptions
- Work Experience Responsibility Bullets

## Explicit Locked and Editable Field Definitions

### Locked Fields

- Technical Skills
- Certifications
- Education
- Leadership
- Standalone Projects Section
- Company Names
- Job Titles
- Employment Dates
- Project Titles

### Editable Fields

- Profile Summary
- Work Experience Project Descriptions
- Work Experience Responsibility Bullets

## Immutable Rules

### Project Title Immutability Validation

Validate that project titles remain unchanged at every stage.

### Project Title Lock Rule

Project titles are immutable.

The workflow must never:

- rewrite project titles
- replace project titles
- reorder project titles
- generate new project titles

### Skills Immutability Rule

### Skills Immutability Validation

Validate that skills remain unchanged at every stage.

The workflow must never:

- add skills
- remove skills
- reorder skills
- rewrite skills

## Processing Order

1. Load resume
2. Extract blocks
3. Tailor profile summary
4. Tailor employer blocks one at a time
5. Validate each tailored employer block
6. Aggregate approved block changes
7. Plan patches
8. Apply DOCX patches

## Employer Isolation Rule

When tailoring an employer block, the model must only see:

- the job description
- the current employer block

It must not see:

- other employers
- the full resume
- downstream block results

## Work Experience Priority Rule

Work experience is the primary ATS optimization target.

## Responsibility Bullet Priority Rule

Within work experience, responsibility bullets receive the highest optimization priority.

## Block Permissions

- `PROFILE_SUMMARY`: editable
- `SKILLS`: locked
- `EMPLOYER`: editable only for project descriptions and responsibility bullets
- `EDUCATION`: locked
- `LEADERSHIP`: locked
- `PROJECTS`: locked
