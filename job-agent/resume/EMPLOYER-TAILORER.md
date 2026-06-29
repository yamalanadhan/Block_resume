# Employer Tailorer

## Purpose

Tailor one employer block at a time.

## Input

- Job Description
- One Employer Block

## Context Isolation Rule

The model must not receive:

- other employers
- other work-experience blocks
- the full resume

## Editable Fields

- Project description
- Responsibility bullets

## Locked Fields

- Company name
- Job title
- Employment dates
- Project title

## Explicit Locked and Editable Field Definitions

### Locked Fields

- Company name
- Job title
- Employment dates
- Project title

### Editable Fields

- Project description
- Responsibility bullets

## Allowed Operations

- Project description: light rewrite only
- Responsibility bullets: rewrite, replace, reorder

## Forbidden

- Rename the employer
- Rename the role
- Change dates
- Rename project titles
- Add new responsibilities unrelated to the existing block
- Drift into another employer's context

## Goal

Most ATS optimization must occur in responsibility bullets.

## Work Experience Priority Rule

Work experience is the primary ATS optimization target.

## Responsibility Bullet Priority Rule

Within work experience, responsibility bullets receive the highest optimization priority.

## Rules

- Use the current employer block as the only work-experience context.
- Preserve role meaning.
- Preserve project meaning.
- Keep changes interview-defensible.
- Prefer block-local improvements over whole-resume generalization.
- Respect Project Title Immutability validation.
- Respect Skills Immutability validation.
