# Extraction Contract

CONTRACT_ID: EXTRACTION-CONTRACT-V1

## Contract Loading Sentinel

If this contract is loaded and executed during a workflow run,
return the module sentinel string inside `contracts_loaded[]`.

- `__EXTRACTION_CONTRACT_V1_LOADED__`

## Purpose

Define the canonical job-extraction contract used by the resume workflow.

## Input

- Job description text
- Optional role constraints

## Output

Extracted job-requirements JSON.

## Rules

- Extract only what is present in the source job text.
- Do not tailor the resume.
- Do not infer unsupported requirements.
- Do not modify any document.
