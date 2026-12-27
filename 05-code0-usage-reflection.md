# 05 — Code0 Usage Reflection & Live Exploration Log

**Product Used:** Code0 / CodeZero (`frigga.code0`) VS Code Extension  
**Marketplace Link:** https://marketplace.visualstudio.com/items?itemName=frigga.code0  
**Target Repository:** [`fastapi/full-stack-fastapi-template`](https://github.com/fastapi/full-stack-fastapi-template)

> **Important Note on Honesty & Verification:**  
> Before submitting, open `fastapi/full-stack-fastapi-template` in VS Code with **`frigga.code0`** installed and complete each of the 5 structured scenarios below. Fill in the **`[Record live observation]`** lines with your exact timing, UI labels, agent model used, and screenshots — never fabricate measurements!

---

## Example 1: Mapping Full-Stack Repository Topology (Code Graph View)

- **What I was trying to accomplish:** Get a high-level architectural map of `fastapi/full-stack-fastapi-template` before reading individual files — distinguishing the Python backend, React frontend, Alembic migrations, and CI/Docker files.
- **What Code0 helps with:** Code0's **Code Graph** module-vs-file filtering separates high-level modules (`backend/app/api/`, `backend/app/core/`, `backend/app/models/`, `frontend/src/routes/`, `frontend/src/components/`) without drowning the viewport in every leaf file.
- **What I independently verified:** Manually inspected the cloned repository tree (`backend/app/`, `frontend/src/`, `frontend/tests/`, `packages/react-email/`, `scripts/`) to confirm that:
  1. `backend/app/api/main.py` aggregates the 5 route modules (`items.py`, `login.py`, `private.py`, `users.py`, `utils.py`), with shared dependency helpers in `backend/app/api/deps.py` and data operations in `backend/app/crud.py`.
  2. `packages/react-email/` holds standalone TSX email templates (`new_account.tsx`, `reset_password.tsx`, `test_email.tsx`).
  3. `scripts/generate-client.sh` executes `app.main.app.openapi()` → `frontend/openapi.json` → `bun run --filter frontend generate-client` → `bun run lint` — an implicit cross-language boundary with zero direct Python→TS imports.
- **Key Product Insight:** Module-level graph filtering speeds up orientation, *but* config/infra files (`compose.yml`, `.env`) and codegen scripts need first-class edges (**Opportunities O4, O6**).
- **Live Session Notes:** `[Record live observation: indexing time, screenshot of module-level Code Graph, any missed folder/link]`

---

## Example 2: Tracing End-to-End Authentication & JWT Flow (Function Explorer)

- **What I was trying to accomplish:** Trace how a user login request authenticates and protects downstream routes from frontend to backend.
- **What Code0 helps with:** Using the **Functions** tab to inspect routing and call relationships inside `backend/app/api/routes/login.py` and `backend/app/core/security.py`, reducing manual grep jumping across files.
- **What I independently verified:** Opened `backend/app/core/security.py`, `backend/app/core/config.py`, `backend/app/core/db.py`, and `frontend/src/hooks/` directly in VS Code to verify password hashing, JWT creation/verification, session dependency injection, and frontend auth state handling.
- **Key Product Insight:** Tracing *within* Python works cleanly, but a new developer still has to manually stitch the **React → generated SDK → FastAPI** sequence together — motivating **Guided Architecture Tours (O3)**.
- **Live Session Notes:** `[Record live observation: which hops Code0 surfaced automatically vs. which hops required manual jump-to-definition]`

---

## Example 3: Planning a Schema Change with Grounded Chat & Tasks Approval

- **What I was trying to accomplish:** Simulate a common full-stack change — *"Add a new optional `category` field to `Item` and expose it in the API and UI"* — using Code0's **Grounded Chat** and **Tasks** (two-phase approval).
- **What Code0 helps with:** Grounded Chat scopes context around relevant `Item` models and routes with token guardrails, and the two-phase approval workflow lets me review the plan *before* files are modified.
- **What I independently verified:** Checked every layer actually required for a complete, non-breaking schema change in this repo:
  1. `backend/app/models/` (SQLModel table + Pydantic request/response schemas)
  2. `backend/app/alembic/` (new DB migration script)
  3. `backend/app/api/routes/` (endpoint input/output handling)
  4. `scripts/generate-client.sh` → `frontend/src/client/` (regenerated TS client)
  5. `frontend/src/routes/` & `components/` (UI form + table display)
  6. `backend/app/tests/` (Pytest) **and** `frontend/tests/items.spec.ts` (Playwright E2E test)
- **Key Product Insight:** Directly inspired **Feature Proposal #1 (Change Preview: Blast-Radius Simulator)** — surfacing missed Alembic migrations, generated OpenAPI clients, and test files *right inside* the Phase-1 Tasks approval gate.
- **Live Session Notes:** `[Record live observation: agent/model used (OpenRouter / Claude Code / Copilot), which of the 6 layers the initial plan included vs. missed, token count shown]`

---

## Example 4: Auditing Context Selection & Token Efficiency (Chat / BYO Agent)

- **What I was trying to accomplish:** Understand which exact files Code0 pulled into context when asking a focused backend question: *"Where is database connectivity verified before FastAPI starts serving requests?"*
- **What Code0 helps with:** Narrowing the search space to startup modules (`backend/app/backend_pre_start.py`, `backend/app/initial_data.py`, `backend/app/core/db.py`) instead of asking the LLM to scan the entire repository.
- **What I independently verified:** Checked `backend/app/backend_pre_start.py` and `compose.yml` startup ordering directly to confirm retry/health-check behavior and database initialization flow.
- **Key Product Insight:** When developers can't inspect *why* a file was included or trimmed by token guardrails, they can't tune agent accuracy — directly motivating **Feature Proposal #2 (Context Pack Inspector & Token Debugger)**.
- **Live Session Notes:** `[Record live observation: whether Chat cited backend_pre_start.py, approximate latency, any noisy files pulled into context]`

---

## Example 5: Understanding Branch Activity & Recent Changes (Git Tree View)

- **What I was trying to accomplish:** Review repository evolution and recent feature/fix work without leaving VS Code or switching to a separate Git client.
- **What Code0 helps with:** Code0's **Git Tree** prefix clustering and branch lane layout make multi-branch history visually cleaner than a plain `git log`.
- **What I independently verified:** Cross-checked the branch graph and recent commit files in VS Code's built-in terminal (`git log --oneline -n 15`) to validate commit order and changed paths.
- **Key Product Insight:** Connecting Git history *directly* to architectural impact — e.g., alerting when a commit shifts a tour anchor (**O3**) or introduces a new cross-layer dependency (**O7: PR Architecture Diff Digest**) — multiplies the value of the Git Tree beyond read-only browsing.
- **Live Session Notes:** `[Record live observation: clarity of branch lanes, speed of loading history, any UI polish friction]`

---

## Overall Reflection

Code0 gets the **most important strategic bet right**: owning the *local-first context layer* underneath existing AI coding agents instead of locking users into another proprietary LLM wrapper. Every high-value friction point discovered during exploration points toward the same next chapter:

1. **Predict impact** before edits happen (**O1: Blast-Radius Simulator** — Full PRD).
2. **Explain context** inside every agent turn (**O2: Context Pack Inspector**).
3. **Guide humans** through complex graphs (**O3: Guided Architecture Tours**).
