# Resume Workflow

CONTRACT_ID: RESUME-WORKFLOW-V1

## Contract Loading Sentinel

If this contract is loaded and executed during a workflow run,
return the module sentinel string inside `contracts_loaded[]`.

- `__RESUME_WORKFLOW_V1_LOADED__`

## Purpose

Canonical orchestration contract for the resume workflow.

## Approved Module List

- `SECURITY-CLASSIFIER.md`
- `EXTRACTION-CONTRACT.md`
- `RESUME-LOADER.md`
- `RESUME-BLOCK-EXTRACTOR.md`
- `RESUME-ANALYSIS.md`
- `TAILORING-PLAN.md`
- `BULLET-SELECTION.md`
- `SUMMARY-SCORER.md`
- `BULLET-REWRITER.md`
- `CHANGE-VALIDATOR.md`
- `BULLET-MATCHER.md`
- `RESUME-DIFF.md`
- `UPDATE-PLANNER.md`
- `DOCX-UPDATER.md`

## Mandatory Execution Order

1. `SECURITY-CLASSIFIER.md`
2. `EXTRACTION-CONTRACT.md`
3. `RESUME-LOADER.md`
4. `RESUME-BLOCK-EXTRACTOR.md`
5. `RESUME-ANALYSIS.md`
6. `TAILORING-PLAN.md`
7. `BULLET-SELECTION.md`
8. `SUMMARY-SCORER.md`
9. `BULLET-REWRITER.md`
10. `CHANGE-VALIDATOR.md`
11. `BULLET-MATCHER.md`
12. `RESUME-DIFF.md`
13. `UPDATE-PLANNER.md`
14. `DOCX-UPDATER.md`

## Required Module Inputs

- `SECURITY-CLASSIFIER.md`: workflow input payload, source resume reference, job description reference
- `EXTRACTION-CONTRACT.md`: job description text, optional role constraints
- `RESUME-LOADER.md`: explicit resume path or workspace default
- `RESUME-BLOCK-EXTRACTOR.md`: loaded source resume
- `RESUME-ANALYSIS.md`: source resume, extracted job requirements, tailoring context, block inventory
- `TAILORING-PLAN.md`: job extraction output, resume analysis output, block inventory, loaded source resume
- `BULLET-SELECTION.md`: source resume, job requirements, tailoring plan, block inventory
- `SUMMARY-SCORER.md`: source resume, job requirements, block inventory, profile summary block
- `BULLET-REWRITER.md`: profile summary selection, employer selections, block context, job requirements, tailoring plan, resume block contract
- `CHANGE-VALIDATOR.md`: rewrite output, job requirements when available
- `BULLET-MATCHER.md`: resume text, rewrite output, block-local item data
- `RESUME-DIFF.md`: original resume, rewritten bullets, tailoring plan, validation results
- `UPDATE-PLANNER.md`: resume diff, bullet matcher result, change validator result
- `DOCX-UPDATER.md`: original DOCX, approved update plan, planner version, normalized items, patch operations

## Required Module Outputs

- `SECURITY-CLASSIFIER.md`: classification result JSON
- `EXTRACTION-CONTRACT.md`: extracted job-requirements JSON
- `RESUME-LOADER.md`: loaded resume path and load status
- `RESUME-BLOCK-EXTRACTOR.md`: block inventory JSON
- `RESUME-ANALYSIS.md`: analysis JSON only
- `TAILORING-PLAN.md`: tailoring plan JSON only
- `BULLET-SELECTION.md`: selection JSON only
- `SUMMARY-SCORER.md`: summary scoring JSON only
- `BULLET-REWRITER.md`: rewrite JSON only
- `CHANGE-VALIDATOR.md`: validation JSON only
- `BULLET-MATCHER.md`: match JSON only
- `RESUME-DIFF.md`: diff JSON only
- `UPDATE-PLANNER.md`: update-plan JSON only
- `DOCX-UPDATER.md`: updater execution JSON only

## Workflow Success Conditions

- Required inputs are present for every approved module
- Modules execute in the mandatory order
- Each loaded module appends its sentinel to `contracts_loaded[]`
- `modules_executed[]` records every module that ran
- `modules_skipped[]` records every module that did not run
- `workflow_complete` is `true`
- The workflow report is emitted at completion

## Workflow Failure Conditions

- A required module is missing
- A required module is skipped without explicit recording
- A module output does not match its contract
- A module cannot satisfy its required input contract
- A module fails to emit its sentinel when loaded
- The runtime report is omitted
- `workflow_complete` is `false`

## Runtime Execution Report

This section executes AFTER `DOCX-UPDATER.md` completes.

It gathers outputs already produced by each workflow stage.

It must never infer, estimate, or invent information.

If a value is unavailable, output:

`NOT_AVAILABLE`

instead of guessing.

### Required Report

```json
{
 "workflow_run_id": "",
 "contracts_loaded": [],
 "modules_executed": [],
 "modules_skipped": [],

 "selection": {
 "responsibility_bullets_available": 0,
 "responsibility_bullets_selected": 0,
 "summary_bullets_selected": 0
 },

 "rewrites": [
 {
 "bullet_id": "",
 "original_text": "",
 "ats_density_score": 0,
 "improvement_opportunity_score": 0,
 "selection_action": "",
 "rewritten_text": "",
 "quality_score": 0
 }
 ],

 "validator": {
 "accepted": 0,
 "rejected": 0
 },

 "docx": {
 "patches_attempted": 0,
 "patches_applied": 0,
 "patches_failed": 0
 },

 "draft": {
 "created": false,
 "draft_id": ""
 }
}
```

### Runtime Rules

The report must copy values produced by previous modules.

It must never recalculate:

* `ATS_DENSITY_SCORE`
* `IMPROVEMENT_OPPORTUNITY_SCORE`
* `quality_score`

It must never rerun:

* `BULLET-SELECTION.md`
* `BULLET-REWRITER.md`
* `CHANGE-VALIDATOR.md`

It is a reporting layer only.

### Audit

At the end report:

1. Every section added.
2. Any workflow behavior changed (should be `NONE`).
3. Confirm that this feature only reports existing outputs and never creates new decisions.
