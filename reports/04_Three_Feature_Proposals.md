# Three Feature Proposals

**Frigga Cloud Labs | Product Management Intern Assessment**  
**Candidate:** Angara Venkata Seshank Shyam

The three proposals are selected from the directional RICE backlog: Context Trust Panel (4.25), Diff Impact-to-Test Map (4.00), and Provider Health & Recovery Centre (3.00). Scores are estimates, not measured results.

---

## Proposal A — Context Trust Panel

### Overview and problem

Developers need to know whether a CodeZero answer is supported by the organisation graph snapshot, current local checkout, or both. Public materials already distinguish indexed/default-branch context from working-tree context, but the relevant status is spread across index commands, Git state and answer references.

**Hypothesis:** Some users cannot confidently answer “Which exact repository snapshot and local files informed this answer?” without asking follow-up questions or leaving the workflow. This requires validation.

### Personas and pain points

- Feature developer: unclear index freshness and branch divergence.
- Reviewer/tech lead: needs an evidence trail before approving a plan.
- Platform engineer: needs parser/index coverage and failure diagnosis.
- Privacy-conscious developer: needs clarity about metadata handling.

### Proposed solution

Provide a repository-level Context Health card and per-answer evidence badges. Show indexed branch, commit SHA, completion time, indexing state and coverage warnings; show local branch, HEAD and dirty state separately; annotate each answer reference with its context source.

### Workflow

1. Open Files and select a repository.
2. Open Context Health and inspect the graph snapshot.
3. Compare it with local branch/HEAD/dirty state.
4. Ask a codebase question.
5. Inspect source labels on each file/symbol reference.
6. Refresh or follow diagnostics when context is stale/incomplete; otherwise proceed with informed caution.

### Functional capabilities

- Repository/index snapshot metadata.
- Local Git branch, HEAD and dirty state.
- Clear index/local/both provenance labels.
- Stale, unavailable, incomplete and unknown states.
- Deep links to indexing diagnostics and relevant files.
- Empty state when no repository is indexed.

### Technical considerations and dependencies

The extension reads local Git metadata. The backend provides graph/index metadata. The retrieval/context resolver annotates each answer reference at the point it is assembled; the UI must not infer provenance from a path name after the fact. Dependencies include the index metadata API, Git adapter, retrieval citation contract, organisation identity and access control.

### Risks and mitigations

- **Stale status:** timestamp and commit identity should be authoritative; display last-known values as stale.
- **Partial clone/detached HEAD:** show unavailable with a reason instead of guessing.
- **False confidence:** state that provenance is not an accuracy guarantee.
- **Privacy:** do not upload source code, diffs, credentials or environment variables.
- **API evolution:** unknown states must degrade safely.

### Benefits and success metrics

Potential benefits include faster verification and fewer repeated prompts. Proposed metrics: median time to verify context; proportion of answers with visible provenance; stale-context reports; user trust rating. Baseline and numeric targets require discovery.

### Feasibility

Medium. A metadata-first MVP avoids new code parsing but requires backend/API and chat citation changes plus consistency tests.

---

## Proposal B — Diff Impact-to-Test Map

### Overview and problem

Git Tree exposes diffs and Code Graph exposes relationships, but developers still need to connect changed symbols to affected modules and likely regression tests. The proposal joins those existing capabilities into a pre-flight review.

### Personas and pain points

- Feature developer: manually navigates between diff and graph.
- QA engineer: uncertain which tests exercise changed behaviour.
- Reviewer/tech lead: needs a concise change-risk summary.

### Proposed solution

From a selected working-tree or commit diff, extract changed files/symbols, traverse relevant graph relationships, rank candidate tests and label evidence as direct, inferred or unknown. Begin with Python.

### Workflow

1. Select a diff in Git Tree.
2. Run impact analysis.
3. Inspect changed symbols and dependent graph neighbourhood.
4. Review candidate tests with evidence links and confidence.
5. Open candidate tests or ask a test-writing helper.
6. Attach the map to a plan or PR review.

### Functional capabilities

- Diff ingestion and changed-symbol extraction.
- Configurable dependency traversal depth.
- Candidate test discovery/ranking.
- Direct versus inferred relation labels.
- Missing-link and stale-index warnings.
- Exportable review summary.

### Technical considerations and dependencies

Use the existing diff view, symbol graph and parser metadata. Resolve changed symbols against the current checkout and index snapshot. Associate tests through references/imports, test metadata and conservative naming heuristics. Dependencies: Git Tree diff API, Code Graph, parser/index service, test-file metadata and file deep links.

### Risks and mitigations

Dynamic dispatch, reflection, generated code and cross-language relationships may hide impact. False positives may overwhelm developers; false negatives may create false assurance. The UI must say “candidate tests”, show evidence and never imply complete coverage. Stale graph conditions must be visible.

### Benefits and success metrics

Potential benefits: less test-selection time and earlier visibility into change risk. Proposed metrics: time to identify relevant tests, proportion of changes with verified test links, reviewer usefulness rating and escaped regression trend.

### Feasibility

Medium-high. A Python-only MVP with confidence labels is feasible; broaden language support only after measured quality.

---

## Proposal C — Provider Health & Recovery Centre

### Overview and problem

CodeZero depends on a configured coding provider/CLI or OpenRouter path. PATH differences between a terminal and VS Code, unavailable/outdated CLI, expired authentication or organisation access can prevent the first successful agent turn.

### Personas and pain points

- First-time user: does not know which prerequisite is missing.
- Developer switching machines/providers: local environment differs.
- Support engineer: needs a reproducible, sanitised diagnostic report.

### Proposed solution

A Health workspace runs non-destructive checks and displays provider discovery, executable path, version, authentication state, organisation state and connection readiness. Offer safe guided fixes and re-checks.

### Workflow

1. Open Health.
2. Run diagnostics.
3. Inspect each prerequisite and its status.
4. Choose a suggested fix (PATH, provider install/update, sign-in, organisation).
5. Re-run checks.
6. Send a harmless test prompt after readiness is confirmed.

### Functional capabilities

- Provider executable discovery.
- Version compatibility checks.
- Authentication-status check without credential access.
- VS Code PATH/environment visibility.
- Frigga organisation and OpenRouter status.
- Sanitised diagnostic export.

### Technical considerations and dependencies

The extension executes allowlisted local availability/version checks. Credentials remain in the provider's existing secure store/keychain. Log sanitisation must occur before display/export. Dependencies: supported-provider adapters, VS Code environment, Frigga identity and CodeZero diagnostics channel.

### Risks and mitigations

- CLI output may contain tokens or account details: redact by default and never collect credentials.
- Provider behaviour changes: version adapters and explicit unknown status.
- OS differences: platform-specific check implementations.
- False repair advice: show diagnosis and allow user-controlled actions.

### Benefits and success metrics

Potential benefits: higher setup completion and fewer support tickets. Proposed metrics: time to first successful chat, setup completion, recovery success and support contacts per activation.

### Feasibility

Medium. Build a shared check framework and sanitisation first, then add provider-specific adapters.

---

## Shared delivery principles

1. Respect CodeZero's local-first agent and source-file boundaries.
2. Keep unknown distinct from healthy, failed and not applicable.
3. Show evidence/confidence, not only a green status.
4. Use feature flags and staged rollout.
5. Measure task outcomes with privacy-preserving events.
6. Treat all success metrics as proposed until baselines exist.

## Sources

- CodeZero product and guide index: https://www.frigga.cloud/docs/code0
- How CodeZero works: https://www.frigga.cloud/docs/code0/how-code0-works
- Code Graph: https://www.frigga.cloud/docs/code0/code-graph
- Feature Mapping: https://www.frigga.cloud/docs/code0/feature-mapping
- Execution modes: https://www.frigga.cloud/docs/code0/execution-modes
- Git Tree: https://www.frigga.cloud/docs/code0/git-tree
- FAQ: https://www.frigga.cloud/faq
- Marketplace: https://marketplace.visualstudio.com/items?itemName=frigga.code0
