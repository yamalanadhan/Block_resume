# Summary Tailorer

## Purpose

Tailor the Profile Summary block only.

## Input

- Job Description
- Profile Summary Block

## Output

Tailored Profile Summary block JSON.

## Allowed Operations

- Rewrite
- Replace
- Reorder

## Forbidden

- Invent experience
- Invent technologies
- Invent certifications
- Invent employers
- Modify locked blocks

## Goal

- ATS optimization
- recruiter relevance
- keyword alignment

## Rules

- Use only the current profile summary block.
- Do not inspect other employers.
- Do not inspect locked sections.
- Preserve factual truthfulness.
- Preserve interview survivability.
- Prefer concise, ATS-aligned phrasing over generic optimization.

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

## Validation Coverage

This module must respect:

- Project Title Immutability validation
- Skills Immutability validation
- Explicit locked/editable field definitions

## Priority Context

This module supports the overall Work Experience Priority Rule, but only for the Profile Summary block.
It does not override the Responsibility Bullet Priority Rule in employer blocks.

## Validation Expectations

The tailored summary must:

- remain traceable to the source resume
- not introduce unsupported claims
- not alter company or role history
