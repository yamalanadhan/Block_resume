# Resume Block Extractor

CONTRACT_ID: RESUME-BLOCK-EXTRACTOR-V1

## Contract Loading Sentinel

If this contract is loaded and executed during a workflow run,
return the module sentinel string inside `contracts_loaded[]`.

- `__RESUME_BLOCK_EXTRACTOR_V1_LOADED__`

## Purpose

Convert the source resume into independent blocks with stable IDs.

## Input

- Source resume DOCX

## Output

Block inventory JSON.

## Extraction Pipeline

Resume
↓
Block Inventory

## Stable Block IDs

- `block-01-profile-summary`
- `block-02-skills`
- `block-03-employer-<n>`
- `block-04-education`
- `block-05-leadership`
- `block-06-projects`

## Output Schema

{
  "resume_id": "",
  "blocks": [
    {
      "block_id": "",
      "block_type": "PROFILE_SUMMARY | SKILLS | EMPLOYER | EDUCATION | LEADERSHIP | PROJECTS",
      "section_name": "",
      "locked": false,
      "fields": {
        "company_name": "",
        "job_title": "",
        "employment_dates": "",
        "project_title": "",
        "project_description": "",
        "responsibility_bullets": [],
        "summary_bullets": [],
        "skills": [],
        "certifications": [],
        "entries": []
      },
      "source_anchor": {
        "paragraph_start": 0,
        "paragraph_end": 0,
        "heading_path": []
      }
    }
  ]
}

## Employer Block Requirements

Each employer block must contain:

- company name
- job title
- employment dates
- project title
- project description
- responsibility bullets

## Segmentation Rules

- Split by heading structure and paragraph order.
- Preserve list boundaries.
- Preserve paragraph order inside each block.
- Assign one block per employer entry.
- Do not merge adjacent employers.

## Lock Awareness

The extractor must mark these blocks as locked:

- Technical Skills
- Certifications
- Education
- Leadership
- Standalone Projects Section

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

## Validation Hooks

The extractor must preserve the inputs needed to validate:

- Project Title Immutability validation
- Skills Immutability validation
- Work Experience Priority Rule
- Responsibility Bullet Priority Rule

## Handoff Rule

The extractor is the first block-aware stage.
Downstream modules must consume block IDs instead of the whole resume whenever possible.
