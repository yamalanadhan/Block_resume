# Resume Loader

CONTRACT_ID: RESUME-LOADER-V1

## Contract Loading Sentinel

If this contract is loaded and executed during a workflow run,
return the module sentinel string inside `contracts_loaded[]`.

- `__RESUME_LOADER_V1_LOADED__`

## Purpose

Locate and validate the source resume before any resume analysis occurs.

## Rules

1. Only use a real resume file.
2. Never use test fixtures as fallback.
3. If resume cannot be found:
   - stop workflow
   - return error
4. Accept only:
   - .docx
   - .pdf (future)
5. Return the exact path used.

## Search Order

1. Explicit resume path provided by workflow input.
2. /home/nadhan/Downloads/Nadhan_Resume_Master.docx

## MASTER RESUME RULE

The master resume is:

/home/nadhan/Downloads/Nadhan_Resume_Master.docx

Every tailoring run must start from this file.

Files under:

/home/nadhan/.openclaw/workspace/job-agent/output/

are generated artifacts only.

Files under:

/home/nadhan/.openclaw/workspace/job-agent/data/

must never be preferred over the master resume.

The Resume Loader must never use a previously tailored resume as input.

The output resume must never become the source resume for future runs.

If the master resume cannot be located:

STOP.

Do not fall back to a generated resume.

## Output

Success:

{
  "resume_found": true,
  "resume_path": "",
  "resume_type": "docx",
  "resume_loaded": true
}

Failure:

{
  "resume_found": false,
  "resume_loaded": false,
  "action": "STOP"
}
