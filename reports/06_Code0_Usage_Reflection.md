# Code0 Usage Reflection — Five Experiment Evidence Log

**Product:** CodeZero / Code0  
**Candidate:** Angara Venkata Seshank Shyam  
**Repository selected:** https://github.com/fastapi/fastapi  
**Status:** NOT RUN — awaiting genuine evidence from the candidate's local VS Code session.

## 1. Evidence status

This log is a prepared experiment plan, not a record of completed Code0 sessions. Earlier setup discussion indicates the candidate installed the CodeZero extension and opened an extracted FastAPI folder, but available evidence does not establish successful Frigga sign-in, repository registration, indexing, graph exploration, agent execution or task approval.

No CodeZero output, response, screenshot, failure or success is fabricated below. Replace pending fields only with what is genuinely observed.

## 2. Environment record

| Field | Actual value |
|---|---|
| Date/time of live test | Not recorded |
| Operating system | Not verified |
| VS Code version | Not verified |
| CodeZero extension version | Not verified |
| FastAPI branch/commit in local checkout | Not verified |
| Frigga organisation | Not verified |
| Agent/provider/model | Not verified |
| Index status and duration | Not verified |
| Screenshots | None supplied for this log |

## 3. Experiment 1 — Repository orientation

- **What I wanted to accomplish:** Understand FastAPI's top-level architecture and locate core package and test areas.
- **Exact prompt to use:** “Explain the FastAPI repository architecture. Identify the top-level package, routing, dependency, OpenAPI and test areas. Give exact file paths and symbols, and distinguish direct relationships from inferred relationships.”
- **What Code0 provided:** NOT RUN — no response captured.
- **What worked well:** Not assessed.
- **Limitations experienced:** Not assessed.
- **Independent verification plan:** Compare all returned paths with the pinned public revision and open each file locally.
- **Potential product opportunity:** Repository onboarding summary with source citations and index revision.
- **Required evidence:** CodeZero Files/repository view, indexing completion/status and response with source references.

## 4. Experiment 2 — Cross-file request/dependency trace

- **What I wanted to accomplish:** Trace a query-parameter request through routing, dependency construction/solving and endpoint invocation.
- **Exact prompt to use:** “Trace a GET request that uses a query parameter from route registration through parameter extraction/validation to endpoint invocation and response serialization. List exact files, functions and call order. Mark inferred edges.”
- **What Code0 provided:** NOT RUN — no response captured.
- **What worked well:** Not assessed.
- **Limitations experienced:** Not assessed.
- **Independent verification plan:** Inspect `fastapi/routing.py` and `fastapi/dependencies/utils.py` at pinned commit `48f3584d8bf2326e26b5ccd4fc26156a49e6937b`; compare function names and call sites.
- **Potential product opportunity:** Show evidence/confidence for each graph edge and trace step.
- **Required evidence:** Code Graph/Functions trace and actual Code0 response.

## 5. Experiment 3 — Function discovery and OpenAPI impact

- **What I wanted to accomplish:** Identify relevant modules/tests for parameter metadata or schema behaviour.
- **Exact prompt to use:** “If query-parameter metadata changes, which functions, OpenAPI modules and tests should I inspect? Separate directly referenced symbols from inferred impact, and identify gaps.”
- **What Code0 provided:** NOT RUN — no response captured.
- **What worked well:** Not assessed.
- **Limitations experienced:** Not assessed.
- **Independent verification plan:** Compare suggestions against `fastapi/params.py`, `fastapi/param_functions.py`, OpenAPI code and relevant tests at the pinned revision. Run a test only in the local checkout.
- **Potential product opportunity:** Diff-to-test impact view with direct/inferred evidence labels.
- **Required evidence:** Functions trace/graph selection and response.

## 6. Experiment 4 — Indexed context versus local branch

- **What I wanted to accomplish:** Determine whether CodeZero clearly distinguishes the default-branch index from a different local branch and dirty working tree.
- **Exact prompt to use:** “Which repository snapshot is being used for this answer? Show indexed ref/commit separately from current local branch, HEAD and uncommitted state. State anything unavailable rather than guessing.”
- **What Code0 provided:** NOT RUN — no response captured.
- **What worked well:** Not assessed.
- **Limitations experienced:** Not assessed.
- **Independent verification plan:** Compare index metadata with `git rev-parse HEAD`, `git branch --show-current` and `git status --short`.
- **Potential product opportunity:** Context Trust Panel with visible snapshot identity and checkout divergence.
- **Required evidence:** Index status, local Git state and a chat answer with context-source labels.

## 7. Experiment 5 — Relevant regression tests

- **What I wanted to accomplish:** Identify a small, defensible test set for a routing/dependency change.
- **Exact prompt to use:** “For a hypothetical change to query parameter extraction or nested dependency resolution, identify candidate regression tests. Explain why each test is relevant, label direct versus inferred links, and list important uncovered areas.”
- **What Code0 provided:** NOT RUN — no response captured.
- **What worked well:** Not assessed.
- **Limitations experienced:** Not assessed.
- **Independent verification plan:** Inspect `tests/test_query.py`, `tests/test_parameter_extraction.py` and `tests/test_dependency_cache.py`; run the selected tests locally and record real command/output.
- **Potential product opportunity:** Diff Impact-to-Test Map with transparent mapping rationale and explicit unknown/gap states.
- **Required evidence:** Actual Code0 candidate-test list plus independently executed pytest result.

## 8. Safe experiment procedure

1. Record VS Code and CodeZero extension versions and current provider configuration. Never capture keys/tokens.
2. Open the FastAPI checkout; record branch, commit and working-tree state.
3. Confirm Frigga sign-in/organisation and add the repository in CodeZero Files.
4. Wait for indexing and capture the actual indexing state.
5. Run the five prompts above one by one.
6. Save each exact prompt and response.
7. Independently open every cited path/symbol and run only safe, relevant tests.
8. Capture genuine VS Code screenshots. Ensure no secrets, private paths, account tokens or unrelated notifications are visible.
9. Record each outcome as Pass, Partial, Fail or Not run. Do not edit mockups to look like product screenshots.

## 9. Reflection conclusion

Public product materials present a coherent Understand → Plan → Build workflow: Code Graph and Functions support system understanding; Chat supports investigation; Plans/Tasks support controlled execution; Git Tree exposes repository history/state. Whether these workflows provide precise, fresh and verifiable evidence in the selected FastAPI checkout remains untested in this assessment. The Context Trust Panel is the leading product proposal because provenance and freshness influence confidence in every downstream workflow.

## References

- CodeZero guides: https://www.frigga.cloud/docs/code0
- Code Graph: https://www.frigga.cloud/docs/code0/code-graph
- Feature Mapping: https://www.frigga.cloud/docs/code0/feature-mapping
- Chat: https://www.frigga.cloud/docs/code0/chat
- Git Tree: https://www.frigga.cloud/docs/code0/git-tree
- FastAPI pinned source revision: https://github.com/fastapi/fastapi/commit/48f3584d8bf2326e26b5ccd4fc26156a49e6937b

**Do not submit this log as five completed experiments. It is an honest pending-evidence log until the actual CodeZero session results are inserted.**
