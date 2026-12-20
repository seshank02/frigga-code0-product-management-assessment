# Product Experience Report — CodeZero (Code0)

**Frigga Cloud Labs | Product Management Intern Assessment**  
**Candidate:** Angara Venkata Seshank Shyam  
**Research cut-off:** 20 December 2026

## Executive summary

CodeZero is a VS Code-based AI engineering workspace focused on repository understanding and controlled implementation. Its public workflow is Understand → Plan → Build. Its proposition combines a local checkout, an organisation-level structural graph, feature-level tracing, codebase chat, Git history and approval-oriented plan/task execution through a coding provider already configured by the developer.

## Scope and evidence standard

This is a documentation-led product review, not a completed hands-on usability study. Public Frigga product pages, guides/FAQ and the Visual Studio Marketplace listing were reviewed. The candidate previously reported installing the extension and opening the FastAPI folder, but the evidence available for this assessment does not include an authenticated Code0 session, completed indexing result, Code Graph trace, chat transcript or genuine extension screenshot.

The report distinguishes verified public capabilities, company claims, UX hypotheses and proposed features. No feature usage, output quality or user-research result is invented.

## Product purpose and target users

CodeZero aims to reduce the time developers and coding agents spend reconstructing system context before modifying code. Public positioning is most relevant to:
- Feature developers investigating unfamiliar code.
- Senior engineers and tech leads reviewing change impact and plans.
- Platform and multi-repository engineers maintaining shared architecture knowledge.
- QA engineers identifying candidate regression tests.
- Engineering managers reviewing shared task and session activity.

## How the product works

Public Marketplace and FAQ materials describe repository parsing/indexing and agent turns as local operations. A structural catalogue can include symbols, file paths, line locations, imports, routes and dependency relationships; structural metadata is used by the organisation graph. The public description says source files remain on the developer's machine. The coding provider uses a CLI/account configured by the developer; CodeZero states that it does not replace those credentials or proxy prompts. These are product-published descriptions, not an independent security audit.

## Installation and setup journey

1. Install CodeZero from the VS Code Marketplace or supplied VSIX and open it from the Activity Bar.
2. Use VS Code 1.90 or newer, sign in to a Frigga account and choose an organisation.
3. Ensure a supported coding provider is installed/configured, or use the documented OpenRouter path.
4. In Files, add the local repository using the plus action or the “Code Zero: Add a Repository to Your Team’s Graph” command. The documented scan-root setting is code0.repoScanRoots.
5. Check “Code Zero: Show Indexing Status”. Public FAQ describes the organisation index as a default/main-branch snapshot.
6. Explore Code Graph, Functions/Feature Mapping, Chat and Git Tree. For larger work, request a plan, inspect clarification questions and allowed commands, approve intentionally, then execute using an appropriate mode.

## Existing capabilities documented publicly

| Capability | Publicly described purpose | Important boundary |
|---|---|---|
| Code Graph | Organisation-wide structural view of repositories, services, modules, files, data and relationships; inspect incoming/outgoing edges. | Only repositories added to the organisation graph are in scope. |
| Functions / Feature Mapping | Trace a named functional area across files/components, with agent-assisted feature naming. | Requires a supported agent for naming; quality depends on index/parser coverage. |
| Context-aware Chat | Search text, find symbols/references, read files across repositories and query dependencies; distinguish index snapshot from working-tree context. | Not a replacement for the coding agent; conversation is repository-scoped. |
| Git Tree | Visual history, branches, tags, stashes, diffs, blame, file history and common Git operations. | Operates on the local checkout and configured Git credentials. |
| Plans and Tasks | Break larger work into phases/tasks/subtasks, ask clarification questions, define allowed commands and share tasks with an organisation. | Approval and branch selection remain user responsibilities. |
| Execution modes | Normal, Auto, Planned and Coffee modes control planning/confirmation intensity. | Coffee is bounded by an approved plan and answered questions; restricted actions remain restricted. |
| Agent team | Lead agent can delegate read-only review tasks to specialist helpers such as PR Reviewer, Security Reviewer, Git Helper, Bug Hunter and Test Writer. Up to three parallel helpers are described. | Helpers report; the lead executes changes within approved scope. |
| Session Usage | Reports activity such as daily tokens, prompts, tool calls and working time over a selectable period. | Token counts should not be treated as an exact third-party bill. |

## Navigation and workflow

| Area | Developer question | Suggested first action |
|---|---|---|
| Files | Which repositories have I added? | Confirm checkout and index status. |
| Code Graph | How does this module connect to the system? | Select a node and inspect incoming/outgoing edges. |
| Functions | Which files implement this feature? | Trace a named functional area. |
| Chat | Where does this behaviour live? | Ask a bounded question requesting evidence. |
| Tasks | What will the agent change and what has been approved? | Review questions, scope, commands and target branch. |
| Git Tree | What changed and what is my branch state? | Inspect working tree, history and diff. |

## Strengths and UX hypotheses

**Strengths:** cross-repository structural context, feature-level tracing, provider flexibility, a visible Git workflow and approval-oriented execution are coherent differentiators.

**Potential friction requiring user validation:** graph usefulness depends on repository scope, index freshness and parser coverage; provider CLI/PATH/authentication can complicate setup; multiple areas and modes may create first-run cognitive load; Git operations need clear previews and recovery; users may need a simpler explanation of exactly which structural metadata is transmitted.

## Product improvement themes

1. Make index snapshot, timestamp, parser coverage, current branch/HEAD and answer provenance inspectable together.
2. Turn CLI/PATH/auth/index errors into a self-service health and recovery flow.
3. Connect changed symbols to dependent modules and candidate tests.
4. Improve auditability, previews and recovery around Git and task execution.
5. Add guided first-run adoption with a measurable first useful answer.

## Privacy interpretation

“Source files stay local” does not mean “no data leaves the device”: public descriptions say structural metadata is sent to Frigga's graph service. Teams should review data classification, retention, access controls and repository exclusions before indexing sensitive code.

## Assessment boundary

No live CodeZero indexing run, graph exploration, Functions trace, agent prompt, plan approval, Git Tree operation or agent-team delegation is claimed as completed. The five planned experiments and their pending state are documented in Deliverable 06.

## References

1. CodeZero product page: https://www.frigga.cloud/codezero
2. CodeZero guides: https://www.frigga.cloud/docs/code0
3. How CodeZero works: https://www.frigga.cloud/docs/code0/how-code0-works
4. Install and connect: https://www.frigga.cloud/docs/code0/install-and-connect
5. Code Graph: https://www.frigga.cloud/docs/code0/code-graph
6. Feature Mapping: https://www.frigga.cloud/docs/code0/feature-mapping
7. Chat: https://www.frigga.cloud/docs/code0/chat
8. Execution modes: https://www.frigga.cloud/docs/code0/execution-modes
9. Coffee Mode: https://www.frigga.cloud/docs/code0/coffee-mode
10. Git Tree: https://www.frigga.cloud/docs/code0/git-tree
11. Multi-repository: https://www.frigga.cloud/docs/code0/multi-repository
12. CodeZero FAQ: https://www.frigga.cloud/faq
13. VS Code Marketplace: https://marketplace.visualstudio.com/items?itemName=frigga.code0

---

*Public capability descriptions reflect vendor documentation current at the stated research cut-off; no hands-on validation or security audit is implied.*
