# Security Classifier

CONTRACT_ID: SECURITY-CLASSIFIER-V1

## Contract Loading Sentinel

If this contract is loaded and executed during a workflow run,
return the module sentinel string inside `contracts_loaded[]`.

- `__SECURITY_CLASSIFIER_V1_LOADED__`

## Purpose

Classify resume-workflow inputs before downstream modules run.

## Input

- Workflow input payload
- Source resume reference
- Job description reference

## Output

Security classification JSON.

## Rules

- Do not tailor the resume.
- Do not modify any document.
- Do not bypass validation.
- If classification is uncertain, mark for review.
