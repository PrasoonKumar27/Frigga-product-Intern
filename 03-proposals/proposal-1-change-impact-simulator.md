# Feature Proposal 1 (Flagship): Change Preview — Diff-Aware Blast-Radius Simulator

**Opportunity ID:** O1  
**Strategic Theme:** Move Code0 from *passive code visualization* to *proactive change safety*  
**Selected for Complete PRD:** Yes → [`../04-prd-change-impact-simulator.md`](../04-prd-change-impact-simulator.md)

---

## 1. Problem Statement
In modern full-stack and microservice repositories, a seemingly small edit — renaming a field in `backend/app/models/item.py`, modifying a FastAPI response model in `api/routes/items.py`, or altering a JWT helper in `core/security.py` — can silently break downstream routes, auto-generated TypeScript clients (`frontend/src/client/`), React UI hooks, Pytest suites, or sibling repositories.

Today, Code0's Code Graph and Function Explorer help developers understand **what currently connects**, but they do not answer the single question engineers ask right before running an AI agent or committing code: **"What breaks if I change *this*?"**

---

## 2. Target Users
- **Primary:** Full-stack & backend software engineers making non-trivial changes across APIs, models, and shared utilities (with or without AI coding agents).
- **Secondary:** Tech Leads / Staff Engineers reviewing high-risk AI-generated task plans before approving execution.
- **Secondary:** AI Coding Agents (Claude Code, Codex, Copilot CLI, Cursor) consuming structured Code0 context before editing files.

---

## 3. Proposed Solution
**Change Preview** adds a **diff-aware Blast-Radius Simulator** directly into Code0's existing VS Code surfaces:
1. **Symbol / Diff Selection:** Triggered from an uncommitted Git diff, a highlighted symbol/file, or automatically during **Tasks Phase-1 Plan Approval**.
2. **Impact Classification Engine:** Traverses Code0's local Code Graph + Function Explorer + optional OpenAPI/contract edges (up to configurable hop depth `N`) and classifies impacted nodes into 4 risk tiers:
   - **Breaking (Red):** Signature/schema removal or incompatible type change affecting direct callers or generated SDK consumers.
   - **Behavioral (Amber):** Internal logic change in a shared dependency (e.g., `core/security.py` used by 12 routes).
   - **Generated / Stale (Purple):** Downstream codegen artifacts out of sync (e.g., `frontend/src/client/` needing `./scripts/generate-client.sh`).
   - **Test Coverage (Blue):** Related test files (`backend/app/tests/`) mapped to affected routes/functions.
3. **One-Click "Send Impact Contract to Agent":** Exports a compact, structured JSON/Markdown summary of impacted nodes (instead of dumping entire files) directly into Code0 Chat or the active BYO Agent CLI turn.

---

## 4. User Workflow
1. Developer modifies (or asks an agent to plan a change to) `ItemPublic` in `backend/app/models/`.
2. Developer clicks **Preview Blast Radius** in the editor CodeLens, Git Tree diff, or Tasks approval bar.
3. Code0 renders a focused **Impact Subgraph** (only impacted nodes — no 500-node hairball!) paired with a grouped checklist: *Breaking Callers*, *Stale Generated Clients*, *Tests to Re-run*, and *Cross-Repo Consumers*.
4. If an agent task is pending approval, Code0 warns: *"3 frontend files call the generated client for this endpoint — include `./scripts/generate-client.sh` in the plan?"*
5. Developer clicks **Approve with Impact Contract** (or exports checklist to the agent prompt), ensuring edits stay complete and minimal.

---

## 5. Expected Benefits
- **Fewer silent regressions** from missed downstream callers, especially across backend ↔ frontend contract boundaries.
- **Higher confidence delegating edits to AI agents** via concrete pre-execution blast-radius guardrails.
- **Lower token usage & faster review cycles** because agents receive a pruned *Impact Contract* instead of grepping the whole workspace.
- **Stronger product differentiation** vs. standalone IDE chat tools that lack a structured local Code Graph.

---

## 6. Technical Considerations & Dependencies
- **Local-First Graph Traversal:** Must run entirely on the existing local Code0 index using incremental AST diffing (no source code leaves the machine).
- **Contract Edge Adapters:** MVP supports TypeScript/Python AST edges; Phase 1.1 adds an OpenAPI JSON parser plugin (`openapi.json` → `frontend/src/client/`) to catch codegen hops accurately.
- **Confidence Labels:** Clearly tag edges as *Static AST (High)*, *OpenAPI/Contract (Medium-High)*, or *Heuristic/Dynamic (Low)* so developers never mistake a guess for certainty.
- **Performance Budget:** Single-repo blast-radius preview for `<50` changed lines should compute in `<1.5s` (p95) using cached adjacency lists.
- **Dependencies:** Existing Code0 local graph index, Function Explorer call graph, Git diff reader, Tasks two-phase approval hook, and agent prompt injector.
