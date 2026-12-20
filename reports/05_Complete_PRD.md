# Product Requirements Document — Context Trust Panel

**Product:** CodeZero (Code0), VS Code extension  
**Company:** Frigga Cloud Labs  
**Candidate:** Angara Venkata Seshank Shyam  
**Document status:** Proposed feature PRD for product/engineering review  
**Version:** 1.0 — 20 December 2026

## 1. Executive summary

Context Trust Panel (CTP) makes repository context provenance visible and actionable. At repository level it displays the organisation graph's indexed snapshot and health alongside the user's current local checkout state. At answer level it labels whether each evidence reference came from the index snapshot, local working tree or both. When sources differ, the index is incomplete or status is unavailable, the product explains the discrepancy and offers safe next steps.

CTP is a proposed UX/metadata feature. It is not an existing CodeZero capability or an implementation. Its purpose is to make existing context distinctions inspectable without changing the local-first agent model.

## 2. Background and current state

Public CodeZero materials describe indexing the default/main branch of repositories added to the organisation graph. Structural metadata supports cross-repository Code Graph and related context tools. The current branch and uncommitted changes are read from the working tree; chat distinguishes index-snapshot context and local-checkout context. A “Show Indexing Status” command is documented.

The opportunity is to consolidate these separate pieces into one mental model. This problem statement is a hypothesis to validate through user interviews and observation; no user-research finding is claimed.

## 3. Problem statement

When developers receive a codebase-aware answer, they must decide whether the evidence reflects the code they are about to edit. Today, the index snapshot, local Git state, parser/index status and per-answer references may need to be mentally combined. The user may be uncertain about snapshot freshness, branch divergence, dirty files or incomplete parser coverage.

**Problem hypothesis:** Some users cannot answer “Which exact repository snapshot and local files informed this answer?” confidently without leaving the active workflow or prompting again.

## 4. Product vision

Every CodeZero answer should include a clear, inspectable explanation of the code context it used.

### Objectives

- Expose indexed snapshot identity: repository, ref/branch, commit SHA, indexed time and status.
- Expose local checkout state: branch, HEAD SHA and dirty state.
- Label evidence sources consistently on answer references.
- Explain mismatch and incomplete-index conditions in plain language.
- Reduce context-related rework and increase confidence without sending source code to Frigga for this feature.

### Non-goals

- Replace Code Graph, Functions, Chat, Git Tree or the current indexing-status command.
- Upload source files, diffs, credentials, environment variables or raw terminal output.
- Guarantee that a fresh index makes an AI answer correct.
- Automatically switch branches, commit, rewrite history or push code.
- Implement a full change-impact/test-selection engine; that is a separate proposal.

## 5. Target personas

| Persona | Need | Critical question |
|---|---|---|
| Feature developer | Know whether an answer matches the code they will edit | Is this answer using my current branch or the main-branch index? |
| Reviewer / tech lead | Assess provenance before approving work | Can I see the commit and local changes behind this evidence? |
| Platform engineer | Diagnose graph coverage and index health | Which repositories/ref/parser state are represented? |
| Privacy-conscious developer | Understand metadata sharing | Which local details are transmitted and which remain on-device? |

## 6. User stories

1. As a developer, I want to see the indexed commit/time so I can judge whether the graph reflects recent changes.
2. As a developer, I want to see local branch/HEAD/dirty state so I can distinguish index context from local work.
3. As a chat user, I want each file/symbol reference labelled by source so I can verify evidence.
4. As a tech lead, I want a plain-language warning when a plan relies on stale or incomplete context.
5. As a platform engineer, I want parser coverage and indexing failures explained without exposing raw logs.
6. As a privacy-conscious user, I want local checks to run without sending source content to Frigga.

## 7. Functional requirements

| ID | Requirement | Priority | Acceptance evidence |
|---|---|---|---|
| FR-01 | Display indexed repository/ref/branch/commit SHA | P0 | Values match index service metadata |
| FR-02 | Display index start/completion time and state | P0 | Stale/unavailable distinguished |
| FR-03 | Display local branch, HEAD and dirty state | P0 | Values match local Git status |
| FR-04 | Clearly separate index snapshot from local checkout | P0 | Usability test users correctly explain both |
| FR-05 | Annotate each answer reference as Index, Local or Both | P0 | Source labels match retrieval trace |
| FR-06 | Show coverage/parser warnings only when supplied by trusted index metadata | P1 | No unsupported inferred percentage |
| FR-07 | Explain stale/mismatch/unavailable states with safe next actions | P1 | Warning text includes reason and safe action |
| FR-08 | Deep-link to indexing status and referenced files | P1 | Navigation opens expected destination |
| FR-09 | Provide useful empty state when no repository/index exists | P1 | User can navigate to add a repository |
| FR-10 | Preserve last-known state while refreshing asynchronously | P2 | UI remains usable during network delay |

### State model

- **Healthy:** index metadata reports successful completion and no known stale condition.
- **Stale:** authoritative metadata says indexed snapshot is older/different according to the freshness rule.
- **Incomplete:** indexer reports parser or coverage limitations.
- **Unavailable:** service/check cannot currently provide a value.
- **Unknown:** value is not supplied or cannot safely be interpreted.
- **Not applicable:** the specific field does not apply (for example no local Git repository).

Unknown must never be silently rendered as Healthy.

## 8. Non-functional requirements

- **Privacy:** no source contents, diff bodies, tokens, secrets or environment variables transmitted by CTP.
- **Security:** enforce existing repository/organisation access controls; do not leak metadata across organisations.
- **Performance:** render cached/last-known values promptly; fetch fresh status asynchronously. Numeric targets must be set after baseline measurements.
- **Reliability:** network failure must not hide available local Git state.
- **Accessibility:** keyboard operable; status meaning not conveyed by colour alone; screen-reader labels include the status reason.
- **Compatibility:** support the product's documented VS Code compatibility range; unknown future API states degrade to Unknown.
- **Observability:** collect privacy-preserving status/error events without source content.

## 9. Detailed user journey

1. User opens Files and selects a repository.
2. CTP loads cached status and displays “Refreshing” while checking the backend and local Git adapter.
3. User compares the indexed branch/commit/time with local branch/HEAD/dirty state.
4. User opens Chat and asks a repository question.
5. Each evidence reference is labelled Index, Local or Both.
6. If the index is stale or incomplete, a banner explains the condition and links to indexing diagnostics.
7. User decides whether to refresh/re-index, inspect a local file or proceed with the stated limitation.

## 10. Workflow diagram

```mermaid
flowchart TD
  A[Select repository] --> B[Load cached context state]
  B --> C[Refresh index metadata]
  B --> D[Read local Git state]
  C --> E[Merge status for display]
  D --> E
  E --> F{State known and aligned?}
  F -->|Yes| G[Show Context Health]
  F -->|No| H[Show warning and reason]
  G --> I[Ask CodeZero Chat]
  H --> I
  I --> J[Annotate each evidence reference]
  J --> K[User verifies source and decides next action]
```

## 11. System interaction diagram

```mermaid
sequenceDiagram
  participant U as Developer
  participant VS as CodeZero VS Code Extension
  participant G as Local Git Adapter
  participant I as Frigga Index Metadata API
  participant C as Chat Context Resolver
  U->>VS: Open Context Health
  VS->>G: Read branch, HEAD, dirty state
  G-->>VS: Local checkout metadata
  VS->>I: Request index snapshot metadata
  I-->>VS: Ref, SHA, timestamps, state, coverage
  VS-->>U: Separate local and indexed state
  U->>VS: Ask codebase question
  VS->>C: Submit context request
  C-->>VS: Answer plus evidence origin per reference
  VS-->>U: Render answer with Index / Local / Both labels
```

These diagrams are proposal-level interactions. They do not assert the existence of these exact internal APIs.

## 12. Text wireframes

### A. Main Context Health dashboard

```text
+---------------------------------------------------------------+
| CODEZERO / FILES / fastapi                          [Refresh]  |
+---------------------------------------------------------------+
| CONTEXT HEALTH     [Status: Needs review]                     |
|                                                               |
| INDEX SNAPSHOT                 LOCAL CHECKOUT                  |
| Branch: master                 Branch: feature/query-fix       |
| Commit: 48f3584                 HEAD: 8c2d...                   |
| Indexed: 20 Dec, 13:32 UTC      Working tree: 2 modified files  |
| State: Complete                Remote comparison: Unknown      |
| Coverage: Reported by indexer  Local source: Available          |
|                                                               |
| WARNING: Local checkout differs from indexed snapshot.        |
| [Inspect changed files] [Open indexing status]                 |
+---------------------------------------------------------------+
| LAST ANSWER                                                   |
| 3 references: 2 Index | 1 Local                                |
| [Open answer provenance]                                      |
+---------------------------------------------------------------+
```

Sample values are illustrative, not actual FastAPI index data.

### B. Answer provenance

```text
+---------------------------------------------------------------+
| CHAT ANSWER                                                   |
| “The request parameter is extracted before the endpoint...”  |
|                                                               |
| EVIDENCE                                                      |
| [INDEX] fastapi/routing.py — solve_dependencies              |
| [LOCAL] tests/test_query.py — test_query_int                  |
| [INDEX] fastapi/dependencies/utils.py — get_dependant         |
|                                                               |
| Context note: 2 references use indexed snapshot;              |
| 1 reference uses current local checkout.                      |
| [Inspect context details]                                      |
+---------------------------------------------------------------+
```

### C. Empty state

```text
+---------------------------------------------------------------+
| NO USABLE INDEX                                                |
|                                                               |
| This repository has not completed indexing, or its status     |
| could not be retrieved.                                       |
|                                                               |
| Local Git state: Available                                    |
| Index state: Unknown                                          |
|                                                               |
| [Add repository to graph] [Retry status]                       |
+---------------------------------------------------------------+
```

## 13. Edge cases

- No repository selected: show empty state; no implicit repo inference.
- No Git metadata: local state is Not applicable, not Healthy.
- Detached HEAD: display exact SHA and label branch unavailable.
- Shallow clone: do not infer ahead/behind if merge-base is unavailable.
- Dirty working tree: show dirty state without uploading a diff.
- Index API timeout: show cached values as last known/stale and preserve local status.
- Unsupported parser: show coverage warning only if backend reports it.
- Permission revoked: clear sensitive cached metadata according to product policy and show access error.
- Repository renamed/moved: resolve stable repository identity before updating display.
- Concurrent indexing: show the latest completed snapshot and current indexing state separately.
- Partial references: annotate each reference individually; do not generalise one source label to the entire answer.
- Unknown future enum: degrade to Unknown and preserve raw-safe diagnostic code.

## 14. Technical considerations and dependencies

- Index metadata contract: repository ID, indexed ref, commit SHA, indexing start/completion times, state, parser version and coverage/warning summary.
- Local Git adapter: branch, HEAD SHA and dirty flag; optional ahead/behind only when merge-base can be resolved.
- Context provenance: attach evidence origin when the retrieval result is assembled, not later by guessing from a file path.
- UI: merge backend snapshot and local checkout asynchronously; preserve last-known state with freshness timestamp.
- Privacy: transmit only metadata required for status; never send source, diff, credentials or environment values for this feature.
- API compatibility: version fields and enums; unknown values fall back safely.
- Dependencies: index service metadata, Git provider, chat reference schema, identity/organisation access control and VS Code deep links.

## 15. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Users interpret Healthy as answer correctness | Explicitly state provenance is not a correctness guarantee |
| Backend and local metadata are briefly inconsistent | Show timestamps and refresh state for each source |
| Git metadata unavailable | Use Unknown/Not applicable with reason |
| Privacy leak through diagnostics | Allowlist fields and redact before export |
| API changes break panel | Version contract; degrade unknown values safely |
| Too much status detail | Progressive disclosure: compact card plus detail panel |

## 16. Success metrics

These are proposed measures; baselines and numeric goals are not yet measured.

- Median time for a user to verify which source an answer used.
- Percentage of answer references with complete provenance.
- Rate of context-related repeated prompts.
- Rate of stale-context reports/support issues.
- User confidence rating after source verification.
- Status correctness against controlled QA fixtures.

## 17. Implementation milestones

| Milestone | Indicative scope | Exit criteria |
|---|---|---|
| Discovery (1–2 weeks) | User interviews, current-state inventory, metadata/API review | Problem and data contract validated |
| Prototype (1–2 weeks) | Clickable health card and answer provenance states | Users distinguish index from local state |
| MVP (3–4 weeks) | Snapshot metadata, local Git status and per-reference tags | Correctness tests pass; no source content uploaded |
| Beta (2 weeks) | Feature flag, privacy review, opt-in instrumentation | No unresolved high-severity privacy issue; usability target met |
| Release | Rollout and documentation | Support/quality review accepted |

Estimates are planning assumptions and require engineering sizing.

## 18. Acceptance criteria

1. Given a completed index, Context Health displays repository, indexed branch/ref, commit and completion time.
2. Given a dirty local checkout, the panel displays local branch/HEAD and dirty state separately from index snapshot.
3. Given an answer with mixed evidence, every reference has the correct Index, Local or Both label.
4. Given an unavailable index service, local Git state remains visible and index state is Unavailable, not Healthy.
5. Given detached HEAD or shallow clone, unavailable comparisons have a reason.
6. Given unsupported parser/coverage, caveat appears only when trusted indexer metadata supplies it.
7. Given no indexed repository, a clear empty state explains the next safe action.
8. CTP does not transmit source files, diffs, provider credentials or secrets.
9. All controls are keyboard accessible and status meaning is not colour-only.
10. Unknown future API states render as Unknown without crashing.

## 19. Future improvements

- Per-repository freshness policies and thresholds.
- Historical index health trends.
- Optional branch-aware indexing.
- Policy-approved provenance manifest for PR review.
- Integration with Diff Impact-to-Test Map after CTP's foundation is validated.

## References

- How CodeZero works: https://www.frigga.cloud/docs/code0/how-code0-works
- Install/connect and indexing: https://www.frigga.cloud/docs/code0/install-and-connect
- Code Graph: https://www.frigga.cloud/docs/code0/code-graph
- Chat: https://www.frigga.cloud/docs/code0/chat
- FAQ: https://www.frigga.cloud/faq
- Marketplace: https://marketplace.visualstudio.com/items?itemName=frigga.code0

*Proposed PRD; hypotheses, technical interfaces and success measures require product/engineering validation.*
