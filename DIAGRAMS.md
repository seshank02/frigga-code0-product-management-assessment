# Conceptual Diagrams

These are original, assessment-level diagrams reconstructed from public documentation and the proposed PRD. They are not internal Frigga architecture diagrams.

## Publicly described CodeZero model

```mermaid
flowchart LR
  A[Developer local repository] --> B[CodeZero VS Code extension]
  B --> C[Local structural parsing and indexing]
  C --> D[Organisation graph metadata]
  B --> E[Configured coding provider / CLI]
  B --> F[Code Graph, Functions, Chat, Git Tree]
  F --> G[Understand]
  G --> H[Plan and review]
  H --> I[Approved build / task execution]
  I --> J[Developer verifies local changes]
```

## FastAPI conceptual module map

```mermaid
flowchart TD
  A[ASGI application / FastAPI] --> B[Router / APIRoute]
  B --> C[Request handler]
  C --> D[Parameter extraction]
  C --> E[Dependency graph]
  D --> F[Validated endpoint arguments]
  E --> F
  F --> G[Endpoint function]
  G --> H[Response validation / serialization]
  H --> I[HTTP response]
  B --> J[OpenAPI route metadata]
  E --> K[Dependency tests]
  D --> L[Parameter tests]
  H --> M[Response tests]
```

## Proposed Context Trust Panel metadata flow

```mermaid
sequenceDiagram
  participant User
  participant Extension
  participant LocalGit
  participant Index
  participant Chat
  User->>Extension: Open Context Health
  Extension->>LocalGit: Read branch, HEAD, dirty state
  LocalGit-->>Extension: Local checkout metadata
  Extension->>Index: Read snapshot/status/coverage
  Index-->>Extension: Indexed ref, SHA, time, state
  Extension-->>User: Show local and indexed state separately
  User->>Chat: Ask repository question
  Chat-->>Extension: Answer with evidence-source metadata
  Extension-->>User: Render Index / Local / Both labels
```

The exact internal API calls and implementation are proposed, not verified.
