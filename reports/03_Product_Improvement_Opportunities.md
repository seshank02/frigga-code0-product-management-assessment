# Product Improvement Opportunities

**Frigga Cloud Labs | Code0 Product Management Intern Assessment**  
**Candidate:** Angara Venkata Seshank Shyam

## Evidence boundary

These are proposed improvements to extend documented Code0 functionality. They are not claims that users requested these features or that a usability study measured the problems. The scores are directional estimates for prioritisation, not analytics.

## RICE method

`RICE = Reach × Impact × Confidence ÷ Effort`

- Reach: relative user reach on a 1–5 planning scale.
- Impact: expected workflow improvement on a 0.5–3 relative scale.
- Confidence: estimated confidence from 0.50 to 0.95.
- Effort: estimated engineering person-weeks.

Scores should be recalibrated after customer interviews, product telemetry and engineering sizing.

## Ranked backlog

| Rank | Opportunity | Reach | Impact | Confidence | Effort (weeks) | RICE | Problem and proposed improvement |
|---:|---|---:|---:|---:|---:|---:|---|
| 1 | Context Trust Panel | 5 | 3.0 | 0.85 | 3.0 | 4.25 | Users must reconcile the indexed default-branch snapshot and local checkout state. Consolidate snapshot SHA/time, index health, coverage, branch/HEAD/dirty state and answer-level source provenance. |
| 2 | Diff Impact-to-Test Map | 5 | 3.0 | 0.80 | 3.0 | 4.00 | Git diffs and dependency graph are separate. Connect changed symbols to dependents and candidate tests with direct/inferred labels and confidence. |
| 3 | Provider Health & Recovery Centre | 4 | 2.5 | 0.90 | 3.0 | 3.00 | PATH, CLI version, authentication and organisation state can block agent turns. Add safe diagnostics and guided recovery without exposing credentials. |
| 4 | Graph Focus & Saved Views | 3 | 1.5 | 0.85 | 1.5 | 2.55 | Large graphs can be difficult to navigate. Add repo/service/edge filters, depth controls and saved views. |
| 5 | Session Budget Forecast | 3 | 2.0 | 0.85 | 2.0 | 2.55 | Token and activity views may not answer team planning questions. Add usage trends and configurable warning thresholds while avoiding false provider-cost precision. |
| 6 | Plan Diff Preview | 4 | 2.0 | 0.80 | 2.5 | 2.56 | Approval is meaningful only if users understand intended changes. Show expected file touch-set, command scope and likely risk before approval. |
| 7 | Index Exclusion & Privacy Audit | 3 | 2.0 | 0.80 | 2.0 | 2.40 | Teams need confidence about which repositories and structural metadata enter the organisation graph. Add visible inclusion/exclusion policy and audit summary. |
| 8 | Agent Handoff Timeline | 3 | 1.5 | 0.80 | 2.0 | 1.80 | Delegated helpers can make the sequence of evidence and decisions hard to follow. Present a compact lead/helper timeline with outputs and handoff status. |
| 9 | First-Run Guided Sample | 4 | 1.5 | 0.75 | 2.5 | 1.80 | New users must configure identity, provider and repositories before getting value. Add a guided sample journey with a clear first-use milestone. |
| 10 | Git Operation Safety Preview | 3 | 2.0 | 0.75 | 2.5 | 1.80 | Git Tree offers powerful local operations. Add preflight summaries, recovery guidance and explicit risk levels for destructive or conflict-prone actions. |
| 11 | Explainable Feature Map Coverage | 3 | 1.5 | 0.70 | 2.0 | 1.58 | Feature Mapping may appear complete despite parser gaps. Show mapped files, known gaps, inferred links and last index revision. |
| 12 | Search/Answer Evidence Export | 2 | 1.5 | 0.70 | 2.0 | 1.05 | Reviewers may want a durable source trail. Export approved reference metadata and source links, without source contents or secrets. |

## Why the top three

### 1. Context Trust Panel

The public materials distinguish the organisation graph's default-branch snapshot from current working-tree state and describe answer source distinctions. The proposal is a cohesive presentation of existing context metadata, not a new indexing or chat system. It supports a foundational trust decision before every later workflow.

### 2. Diff Impact-to-Test Map

Developers can inspect a diff and inspect graph relationships, but connecting a changed symbol to candidate tests still requires manual inference. A Python-first MVP could traverse known graph relations and rank test candidates, clearly distinguishing direct links from heuristics. It must never claim complete test coverage.

### 3. Provider Health & Recovery Centre

Public setup/troubleshooting materials already discuss provider CLI discovery, PATH, authentication and organisation prerequisites. A self-service health view can consolidate these checks. Diagnostics must redact tokens and secret-bearing CLI output.

## Prioritisation cautions

- RICE is not a substitute for discovery or engineering estimation.
- A high score does not prove demand or return on investment.
- Unknown must remain distinct from healthy, unsupported and not applicable.
- Success metrics should be baselined before launch; proposed targets are not observed results.

## Sources

- CodeZero guides: https://www.frigga.cloud/docs/code0
- CodeZero FAQ: https://www.frigga.cloud/faq
- Code Graph: https://www.frigga.cloud/docs/code0/code-graph
- Feature Mapping: https://www.frigga.cloud/docs/code0/feature-mapping
- Chat: https://www.frigga.cloud/docs/code0/chat
- Git Tree: https://www.frigga.cloud/docs/code0/git-tree
- Marketplace: https://marketplace.visualstudio.com/items?itemName=frigga.code0
