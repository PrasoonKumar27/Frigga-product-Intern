# 04 — Product Requirements Document (PRD)
## Change Preview: Diff-Aware Blast-Radius Simulator for Code0

| Field | Detail |
|---|---|
| **Document Owner** | Prasoon Kumar (Product Management Intern Candidate) |
| **Product** | Code0 / CodeZero (`frigga.code0`) — VS Code Extension |
| **Status** | Draft v1.0 (PM Challenge Submission) |
| **Target Release** | Phase 1 MVP (6–8 weeks) + Phase 1.1 Contract Edges (4 weeks) |
| **Reference Repo** | [`fastapi/full-stack-fastapi-template`](https://github.com/fastapi/full-stack-fastapi-template) |

---

## 1. Problem Statement & Objectives

### 1.1 Problem Statement
Modern software changes rarely stay inside a single file. Modifying a SQLModel schema, renaming a FastAPI route parameter, or altering a JWT utility propagates across API handlers, generated OpenAPI TypeScript clients (`frontend/src/client/`), React hooks, test suites, and sibling repositories.

When developers use Code0 with or without AI coding agents (Claude Code, Codex, Copilot CLI, Cursor), Code0 excels at showing **current static relationships** — but provides **no pre-execution or pre-commit answer to "what breaks if I change this?"**. As a result:
- Developers miss downstream callers and generated artifacts until CI fails or production breaks.
- AI coding agents edit the *requested* file accurately while leaving contract consumers out of sync.
- Senior reviewers hesitate to approve Phase-1 Task plans in Code0 without manually tracing dependencies.

### 1.2 Product Objectives (OKRs)
1. **Prevent silent regressions:** Give developers a fast, accurate, visual blast-radius summary before committing or executing an agent plan.
2. **Make AI agent edits contract-complete:** Feed a minimal, structured *Impact Contract* into Code0 Chat / BYO Agent CLI turns so agents update callers, generated clients, and tests in the same pass.
3. **Elevate Code0's moat:** Transform Code0's Code Graph from a *passive exploration view* into an *active pre-change safety net* embedded in VS Code.

### 1.3 Non-Goals (Out of Scope for v1)
- Replacing CI/CD pipelines, linters, or full type-checkers (`mypy`, `tsc`).
- Executing user tests automatically inside the simulator (delegated to Phase 2 *O5: Test-Impact Mapper*).
- Uploading proprietary source code to Frigga Cloud servers — everything remains **100% local-first**.

---

## 2. Target Personas & User Stories

### Persona A: **Maya — Full-Stack Engineer (Primary)**
- Works across FastAPI backend + React/TypeScript frontend daily using Claude Code or Copilot CLI.
- Pain: Changes a Pydantic response model and forgets to regenerate `frontend/src/client/` or update `hooks/useAuth.ts`.

### Persona B: **Arjun — Tech Lead / Reviewer (Secondary)**
- Reviews AI-generated PRs and approves Code0 **Tasks** plans across 3–5 interconnected services.
- Pain: Needs instant risk visibility on shared modules (like `core/security.py`) without reading every file.

### Persona C: **Dev — New Hire / Intern (Secondary)**
- Unfamiliar with repo conventions; anxious about accidentally breaking unrelated modules.
- Pain: Wants plain-English risk badges and a clear checklist of what to verify before opening a PR.

### User Stories

| ID | Persona | User Story | Priority |
|---|---|---|---|
| **US-1** | Maya | As a full-stack dev, I want to preview the blast radius of my uncommitted Git diff so I catch broken callers before pushing. | **P0** |
| **US-2** | Maya | As a full-stack dev, I want Code0 to warn me when a backend route/schema change makes a generated OpenAPI client (`frontend/src/client/`) stale. | **P0** |
| **US-3** | Arjun | As a tech lead, I want Code0's **Tasks Phase-1 Approval** screen to display a risk tier badge and impacted node list before an agent edits files. | **P0** |
| **US-4** | Maya | As an AI agent user, I want to inject a compact *Impact Contract* into my active Chat/CLI prompt so the agent updates impacted files in one turn without bloating tokens. | **P0** |
| **US-5** | Dev | As a new hire, I want every impacted edge labeled with its confidence level (`AST`, `OpenAPI`, `Heuristic`) and a jump-to-line link so I know what to inspect first. | **P1** |
| **US-6** | Arjun | As a tech lead, I want to configure blast-radius depth (`1–3 hops`) and ignored paths in `.code0/impact-rules.json` so noise stays low for my team. | **P1** |
| **US-7** | Arjun | As a multi-repo lead, I want cross-repository consumers highlighted when an exported API/endpoint changes. | **P2** |

---

## 3. Functional & Non-Functional Requirements

### 3.1 Functional Requirements (FR)

| ID | Requirement | Priority | Notes |
|---|---|---|---|
| **FR-1** | **Multi-Entry Trigger:** Users can invoke Change Preview from (a) uncommitted Git diff in Source Control/Git Tree, (b) editor right-click / CodeLens *"Preview Blast Radius"*, and (c) automatically inside **Tasks Phase-1 Plan Approval**. | **P0** | Zero extra setup required after workspace indexing |
| **FR-2** | **Diff-to-Symbol Mapping:** Parse modified lines/hunks into affected AST symbols (functions, classes, Pydantic/SQLModel schemas, exported TS types, FastAPI route decorators). | **P0** | Handles added, modified, and deleted symbols |
| **FR-3** | **4-Tier Risk Classification:** Classify every impacted downstream node into **Breaking (Red)**, **Behavioral (Amber)**, **Generated/Stale (Purple)**, or **Test Coverage (Blue)**. | **P0** | Sort highest risk first |
| **FR-4** | **Focused Impact Subgraph:** Render a pruned subgraph containing only the changed root node(s) and impacted downstream nodes (expandable per hop, default `depth = 2`). | **P0** | Prevents 500-node hairball rendering |
| **FR-5** | **Edge Confidence Labeling:** Tag every edge with provenance: `Static AST (High)`, `OpenAPI/Contract (Med-High)`, or `Heuristic (Low)`. | **P0** | Builds trust & prevents false alarms |
| **FR-6** | **Impact Contract Export (Agent Bridge):** Generate a token-efficient Markdown/JSON *Impact Contract* (symbol signatures + file paths + risk tier, `<1,500 tokens` default cap) with one-click **"Send to Chat / Agent"**. | **P0** | Works with OpenRouter + BYO CLIs (Claude Code, Codex, Copilot) |
| **FR-7** | **OpenAPI / Codegen Adapter (v1.1):** Detect OpenAPI schema diffs (`openapi.json`) and map endpoint changes to generated clients (`frontend/src/client/`), recommending regen commands (e.g., `./scripts/generate-client.sh`). | **P1** | Crucial for full-stack polyglot repos |
| **FR-8** | **Configurable Rules (`.code0/impact-rules.json`):** Support custom hop depth, ignored globs (e.g., `**/mocks/**`), and custom codegen triggers. | **P1** | Git-committable team config |
| **FR-9** | **Cross-Repo Consumer Alerts (v2):** Reuse Code0's cross-repo graph to surface impacted external repositories with *"Open repo / Notify owner"* link. | **P2** | Requires indexed sibling repos |

### 3.2 Non-Functional Requirements (NFR)

| Category | Requirement | Target / Threshold |
|---|---|---|
| **Performance** | Single-repo blast-radius computation for diffs `<50` lines | **< 1.5 s (p95)** on local cache |
| **Performance** | Subgraph UI render for up to 100 impacted nodes | **< 300 ms** at 60 fps |
| **Privacy & Security** | Local-first execution | **0 bytes** of source code sent off-device by the simulator |
| **Precision / Noise** | False-positive rate on `Breaking (Red)` alerts | **< 10%** across benchmark TS/Python repos |
| **Token Efficiency** | Exported *Impact Contract* size vs. raw file concatenation | **>= 70% token reduction** (default cap 1,500 tokens) |
| **Reliability** | Graceful fallback when a file has syntax errors during active editing | Show last valid AST snapshot + *"Partial parse"* badge |

---

## 4. User Journey & Workflow Diagrams

### 4.1 End-to-End Developer User Journey

```mermaid
flowchart LR
    A["1. Edit / Plan Change\n(e.g., ItemPublic model)"] --> B["2. Trigger Change Preview\n(CodeLens / Git Diff / Tasks)"]
    B --> C["3. Local Graph Engine\nParses AST diff + traverses\n2-hop edges & contracts"]
    C --> D["4. Review Impact Panel\nBreaking · Behavioral\nStale Codegen · Tests"]
    D --> E{"Action?"}
    E -- "Safe & Simple" --> F["Commit / Merge\nwith confidence"]
    E -- "Needs Downstream Edits" --> G["Send Impact Contract\nto Chat / BYO Agent CLI"]
    G --> H["Agent updates callers,\nregenerates client & tests"]
    H --> I["Re-run Preview\n(0 Breaking Warnings)"]
    I --> F
```

### 4.2 System Architecture & Data Flow (Local-First)

```mermaid
flowchart TB
    subgraph VSCode["VS Code Local Workspace (100% On-Device)"]
        Diff["Git Diff / AST Symbol Hook"]
        Index["Existing Code0 Local Graph Index\n(AST + Function Call Graph)"]
        Adapter["Contract Adapter (v1.1)\nOpenAPI JSON → TS Client"]
        Engine["Blast-Radius Engine\n(Risk Classifier + Hop BFS)"]
        UI["Change Preview Panel\n(Subgraph + Checklist)"]
        Tasks["Tasks Two-Phase Approval Gate"]
        Export["Impact Contract Builder\n(Token-capped JSON/MD)"]
    end

    Diff --> Engine
    Index --> Engine
    Adapter --> Engine
    Engine --> UI
    Engine --> Tasks
    UI --> Export
    Export --> Agent["BYO Coding Agent\n(Claude Code / Codex / Copilot / OpenRouter)"]
```

---

## 5. UI Wireframes

### 5.1 Change Preview Panel (Side-by-Side with Editor)

```text
+---------------------------------------------------------------------------------+
|  CODE0  >  CHANGE PREVIEW   [Target: Uncommitted Diff (2 files)]    [Depth: 2v] |
+---------------------------------------------------------------------------------+
|  SUMMARY:  [!] 2 Breaking   [*] 3 Behavioral   [~] 1 Stale Codegen   [T] 2 Tests|
|  Compute: 0.42s local  |  Confidence filter: [All v]  |  [Send Impact Contract] |
+------------------------------------+--------------------------------------------+
|  IMPACTED CHECKLIST                |  FOCUSED IMPACT SUBGRAPH (6 of 84 nodes)   |
|                                    |                                            |
|  [!] BREAKING (Red)                |         +------------------------+         |
|   > backend/app/api/routes/        |         | models/item.py         |         |
|     items.py :: read_items()       |         | (ItemPublic renamed)   |  ROOT   |
|     Edge: Static AST (High)        |         +-----------+------------+         |
|   > frontend/src/routes/           |                     |                      |
|     items.tsx :: ItemsTable()      |          +----------+----------+           |
|     Edge: OpenAPI Client (Med-Hi)  |          v                     v           |
|                                    |  +---------------+     +----------------+  |
|  [~] STALE CODEGEN (Purple)        |  | routes/       |     | tests/api/     |  |
|   > frontend/src/client/           |  | items.py [!]  |     | test_items [T] |  |
|     Suggested: ./scripts/          |  +-------+-------+     +----------------+  |
|     generate-client.sh             |          | OpenAPI                         |
|                                    |          v                                 |
|  [T] TESTS TO VERIFY (Blue)        |  +---------------+                         |
|   > backend/app/tests/api/         |  | src/client/   |                         |
|     routes/test_items.py           |  | [~] STALE     |                         |
|                                    |  +-------+-------+                         |
|  [*] BEHAVIORAL (Amber)            |          |                                 |
|   > backend/app/main.py            |          v                                 |
|                                    |  +---------------+                         |
|  [Export JSON] [Rules .code0]      |  | routes/       |                         |
|                                    |  | items.tsx [!] |                         |
+------------------------------------+--+---------------+-------------------------+
```

### 5.2 Integration Inside Code0 "Tasks" Two-Phase Approval Gate

```text
+---------------------------------------------------------------------------------+
|  TASK #14: Rename `title` -> `name` on ItemPublic schema       [PHASE 1: PLAN]  |
+---------------------------------------------------------------------------------+
|  Proposed Agent Plan (3 files):                                                 |
|    [x] Modify backend/app/models/item.py                                        |
|    [x] Modify backend/app/api/routes/items.py                                   |
|    [x] Modify backend/app/tests/api/routes/test_items.py                        |
|                                                                                 |
|  +--- [!] CODE0 BLAST-RADIUS ALERT ------------------------------------------+  |
|  |  Plan misses 2 impacted downstream artifacts:                             |  |
|  |   1. frontend/src/client/ (stale OpenAPI SDK — run generate-client.sh)    |  |
|  |   2. frontend/src/routes/items.tsx (reads `item.title`)                   |  |
|  |                                                                           |  |
|  |  [+ Add Missing Files to Plan]     [Inspect Subgraph]                     |  |
|  +---------------------------------------------------------------------------+  |
|                                                                                 |
|  [Reject Plan]          [Approve as-is]          [Approve with Impact Contract] |
+---------------------------------------------------------------------------------+
```

---

## 6. Implementation Milestones (10-Week Rollout)

| Milestone | Timeline | Deliverables | Exit Criteria |
|---|---|---|---|
| **M1: Design & Engine Spike** | Weeks 1–2 | AST diff-to-symbol mapper, local BFS traversal prototype, benchmark on `fastapi/full-stack-fastapi-template` + 2 OSS repos | `<1.5s` p95 compute on local cache |
| **M2: MVP Panel & Risk Tiers** | Weeks 3–5 | Change Preview VS Code WebView, 4-tier risk classification, CodeLens & Git diff triggers, confidence labels | Internal dogfooding complete; `<10%` false positives on Breaking |
| **M3: Agent & Tasks Bridge** | Weeks 6–7 | Tasks Phase-1 approval alert, *Impact Contract* exporter (JSON/MD `<1,500` tokens), beta rollout to 25–50 opted-in devs | `>= 60%` of beta users invoke Preview ≥1x/week |
| **M4: OpenAPI Adapter & GA (v1.1)** | Weeks 8–10 | `openapi.json` → TS client adapter, `.code0/impact-rules.json`, onboarding polish, public GA release | Metrics meet v1 targets below |

---

## 7. Success Metrics & KPIs

### North Star Metric
**Weekly Active Impact-Checked Changes** — % of Code0 Task plans and local commits preceded by a Change Preview check.

| Metric Type | Metric | Target (90 days post-GA) |
|---|---|---|
| **Adoption** | % of active Code0 users triggering Change Preview at least 2×/week | **>= 40%** |
| **Workflow Integration** | % of Tasks Phase-1 approvals using *Approve with Impact Contract* | **>= 50%** |
| **Quality / Value** | User-reported "caught a missed file/caller before commit" rate (in-app thumb pulse) | **>= 30% of sessions with Breaking/Stale alerts** |
| **Efficiency** | Median token reduction vs. full-file context dump on multi-file tasks | **>= 65% reduction** |
| **Trust / Noise** | Dismissed-as-false-positive rate on `Breaking (Red)` badges | **< 10%** |
| **Performance** | Local blast-radius compute latency (p95, `<50`-line diff) | **< 1.5 s** |

---

## 8. Acceptance Criteria (QA Sign-Off Checklist)

- [ ] **AC-1:** Modifying a function signature in a Python or TypeScript file and clicking **Preview Blast Radius** highlights all direct AST callers within `<1.5s` (p95).
- [ ] **AC-2:** Every impacted node displays one of the 4 risk badges (`Breaking`, `Behavioral`, `Stale Codegen`, `Test Coverage`) and an edge provenance label (`Static AST`, `OpenAPI/Contract`, `Heuristic`).
- [ ] **AC-3:** Selecting **Send Impact Contract** injects a Markdown/JSON summary `<1,500` tokens into Code0 Chat without dumping full unchanged file contents.
- [ ] **AC-4:** In `fastapi/full-stack-fastapi-template`, changing an `Item` response schema triggers a `Stale Codegen` warning referencing `frontend/src/client/` and `./scripts/generate-client.sh` (v1.1 adapter).
- [ ] **AC-5:** Inside **Tasks Phase-1 Plan Approval**, if a plan omits a `Breaking` downstream file, Code0 shows an inline warning with a working **+ Add Missing Files to Plan** button.
- [ ] **AC-6:** With network disconnected (offline mode), 100% of blast-radius computation and subgraph rendering continues to function with zero outbound requests containing source code.
- [ ] **AC-7:** Editing a file containing a temporary syntax error does not crash the panel; Code0 displays the last valid snapshot with a *"Partial parse — syntax error in current file"* badge.

---

## 9. Key Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| High false-positive rate causes alert fatigue | Medium | High | Separate `Static AST (High)` from `Heuristic (Low)` edges; default-collapse low-confidence edges; track dismiss rate. |
| Large monorepo indexing lag breaks `<1.5s` target | Medium | High | Incremental AST invalidation on changed files only + pre-built reverse adjacency index + hard default `depth = 2`. |
| Polyglot repos hide links behind codegen/REST | High | Medium | Ship explicit v1.1 OpenAPI adapter first (covers FastAPI, Express/Swagger, Spring); design pluggable adapter interface for GraphQL/gRPC later. |
| External CLI agents ignore injected contract | Medium | Medium | Format Impact Contract as concise, imperative checklist Markdown (proven reliable across Claude Code, Codex, and Copilot CLI). |
