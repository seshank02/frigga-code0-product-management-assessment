# Local Code0 Validation Checklist

This checklist must be completed in the candidate's own VS Code session. Do not fill in expected output as if it were observed.

## Environment record

- Date/time:
- OS and version:
- VS Code version:
- Code0 extension version:
- FastAPI checkout branch and commit:
- Agent/provider/model (if configured):
- Frigga organisation:
- Indexing state and duration:

## Experiment log template — repeat for each scenario

- Objective:
- Exact prompt sent:
- Exact Code0 response/output:
- What worked as expected:
- What failed or was confusing:
- Independent verification performed:
- Outcome: Pass / Partial / Fail / Not run
- Genuine screenshot filenames:
- Product improvement discovered:

## Required scenarios

1. Repository orientation: explain top-level architecture; verify cited paths.
2. Cross-file dependency trace: trace request routing, parameter/dependency resolution and endpoint/response path; verify symbols.
3. Function discovery: locate a function/class; inspect callers/callees and whether graph navigation is complete/current.
4. Change planning: request a bounded, non-destructive docs/test plan; inspect tasks, assumptions and approval gates. Do not apply unintended changes.
5. Test/debug workflow: request relevant test path/command; run it locally and record actual command/output.

## Screenshot hygiene

Capture the real VS Code and Code0 UI. Ensure no API keys, tokens, private repo names, unrelated notifications or confidential files are exposed. Do not edit mockups to look like live screenshots.

## Current validation state

All five scenarios remain **NOT RUN** pending the candidate's local Code0 session. The candidate previously showed screenshots of GitHub settings/install permissions only; these are not evidence of Code0 experiments.
