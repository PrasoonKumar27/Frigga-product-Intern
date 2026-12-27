# 01 — Product Experience Report: Code0 (CodeZero)

**Product:** Code0 / CodeZero (`frigga.code0`) by Frigga Cloud Labs  
**VS Code Marketplace:** https://marketplace.visualstudio.com/items?itemName=frigga.code0  
**Reference Repository:** [`fastapi/full-stack-fastapi-template`](https://github.com/fastapi/full-stack-fastapi-template)  
**Analysis Lens:** Full-stack developer & AI-assisted engineering workflow

---

## 1. Product Positioning & Architecture Overview

Code0 is an **AI-native engineering workspace extension for Visual Studio Code** that sits *underneath* existing coding agents rather than competing with them as another standalone chat box. Its core value proposition rests on four pillars:

1. **Cross-Repository Code Graph:** Indexes repositories into a unified system topology with module-vs-file filtering, surfacing dependencies across services, libraries, and repos without requiring every repo checked out locally.
2. **Function Explorer & Routing Maps:** Breaks down execution flows and routes so both humans and agents navigate verified code paths instead of guessing from filenames.
3. **Local-First Privacy & BYO Agent Flexibility:** Indexing, Git tree, and agent turns run locally on the developer's machine (source code does not leave the system). Developers can connect a free OpenRouter account or drive already-authenticated local CLIs (*Claude Code*, *OpenAI Codex*, *GitHub Copilot CLI*, *Cursor*).
4. **Integrated Workflow Views:** Dedicated Activity Bar views for **Code Graph**, **Functions**, **Grounded Chat** (with token guardrails), **Git Tree** (prefix clustering and branch lanes), and **Tasks** (two-phase approval workflow).

In the broader Frigga Cloud ecosystem, Code0 complements **Vörr AI** (which brings cloud/infrastructure observability into a live system map) to bridge source code context and runtime production context.

---

## 2. Why `fastapi/full-stack-fastapi-template` Is a Strong Stress Test

`fastapi/full-stack-fastapi-template` is a compact yet production-realistic monorepo maintained by FastAPI's creator (`tiangolo`). It exercises real-world complexity that breaks naive IDE tools and single-file AI prompts:

| Layer | Key Paths | Tech Stack | Stress Test for Code0 |
|---|---|---|---|
| **Backend API** | `backend/app/api/routes/`, `backend/app/main.py` | FastAPI, Pydantic v2 | Route registration, dependency injection (`Depends()`), router prefixes |
| **Core & Auth** | `backend/app/core/config.py`, `db.py`, `security.py` | JWT, bcrypt, env config | Cross-cutting security dependencies touched by almost every route |
| **Data & Migrations** | `backend/app/models/`, `backend/app/alembic/` | SQLModel, PostgreSQL, Alembic | Table schema vs. API schema separation and migration ordering |
| **Frontend SPA** | `frontend/src/routes/`, `components/`, `hooks/` | React, TypeScript, Vite, Tailwind, shadcn/ui | Component trees, custom hooks (`useAuth`), client-side routing |
| **Cross-Language Contract** | `scripts/generate-client.sh` → `frontend/src/client/` | OpenAPI JSON → TypeScript SDK | **Implicit generated boundary** — no direct Python→TS import statement! |
| **Tests & Infra** | `backend/app/tests/`, `compose.yml`, `.github/workflows/` | Pytest, Docker Compose, Traefik, GH Actions | Environment wiring, service startup (`backend_pre_start.py`), CI pipelines |

---

## 3. What Code0 Does Well (Strengths)

| Strength | Why It Matters to Developers |
|---|---|
| **Non-disruptive BYO-Agent layer** | Developers do not have to abandon Claude Code, Copilot CLI, Codex, or Cursor credentials. Lower switching cost drives faster adoption in teams with existing AI subscriptions. |
| **Local-first trust model** | Running indexing, Git history, and agent turns locally removes the #1 enterprise blocker (sending proprietary source code to a third-party SaaS indexer). |
| **Multi-granularity topology (Module vs. File)** | Switching between module-level and file-level views helps distinguish high-level architecture (`backend/app/api/` vs. `frontend/src/client/`) from implementation details. |
| **Two-phase approval in Tasks** | Separating *plan approval* from *execution* aligns with how senior engineers actually supervise AI agents, reducing destructive surprise edits. |
| **Context-grounded Chat with token guardrails** | Reduces the classic agent failure mode of blindly grepping directories and burning context window tokens before reaching relevant code. |
| **Git Tree prefix clustering & lanes** | Makes parallel feature/fix branch activity legible without jumping out to an external Git GUI. |

---

## 4. Where Developers Experience Friction (Gaps & Pain Points)

### Friction 1: Static Graph vs. Dynamic "What Breaks If I Change This?"
When a developer considers renaming a field in `backend/app/models/` or changing a response schema in `api/routes/users.py`, Code0 helps visualize *current* structure — but it does not simulate the **diff-aware blast radius** of a *proposed* edit before commit or agent execution.

### Friction 2: Implicit Cross-Language & Codegen Boundaries
In `fastapi/full-stack-fastapi-template`, the link between `backend/app/api/routes/items.py` and `frontend/src/routes/` passes through `./scripts/generate-client.sh` (OpenAPI JSON → TypeScript SDK in `frontend/src/client/`). Static import graphs alone miss **schema-level, REST, event, and codegen edges** unless developers manually bridge them.

### Friction 3: "Black Box" Context Pack Selection
When Code0 injects context into Chat or an external CLI agent, developers lack a clear debugger showing **which nodes/files were included, why each was chosen, how many tokens each consumed, and what was silently omitted** (e.g., `security.py` or `tests/`).

### Friction 4: Visual Graph Fatigue ("Hairball Problem") for Onboarding
A graph tells a developer *everything that connects*, not *what order to read things in*. New engineers or interns opening an unfamiliar repo need a narrative path (e.g., *"Follow Login → JWT → Protected Route → React `useAuth`"*) rather than exploring nodes freely.

### Friction 5: Disconnected Test & Verification Mapping
After viewing a function route or completing a Task, developers still have to manually figure out **which Pytest or Playwright tests cover the touched module** and verify whether an agent's change actually preserved behavior.

### Friction 6: Configuration, Environment & Infra Blind Spots
Real debugging in full-stack repos frequently hinges on `.env` keys (`core/config.py`), `compose.yml` service dependencies, and `backend_pre_start.py` / Traefik routing — artifacts often treated as second-class citizens outside the primary code graph.

### Friction 7: Stale Mental Models & Architecture Drift Over Time
Teams write markdown READMEs and diagrams once, and they rot within weeks. While Code0 has a live Git Tree and Code Graph, it doesn't yet surface **commit-linked "what changed architecturally since last release/sprint"** summaries.

---

## 5. Key Developer Workflow Takeaways

To evaluate Code0 fairly, I mapped how a developer performs four core tasks on `fastapi/full-stack-fastapi-template`:

| Core Workflow | How Code0 Helps Today | Primary Remaining Friction |
|---|---|---|
| **1. First-day repo orientation** | Module-level Code Graph + Function Explorer give faster structure than raw folder browsing | No guided reading sequence / task-oriented onboarding tour |
| **2. Tracing an end-to-end feature (Auth / Items)** | Traces Python routers & TS components within each language | Cross-layer OpenAPI codegen hop (`routes/` → `openapi.json` → `src/client/`) is implicit |
| **3. Planning & reviewing an AI agent change** | Grounded Chat + two-phase Tasks approval reduce blind edits | No pre-execution blast-radius diff or token/context inclusion debugger |
| **4. Debugging & validating a change** | Git Tree clarifies branch history and recent file clusters | No test-impact mapping or runtime/config (`.env`, Docker, Traefik) overlay |

> **Note on Live Session Verification:** This report combines Code0's documented public product architecture (`frigga.code0`) with structured analysis of `fastapi/full-stack-fastapi-template`. See [`05-code0-usage-reflection.md`](./05-code0-usage-reflection.md) for the 5-scenario live verification checklist to capture your hands-on VS Code screenshots, timings, and exact UI labels before sending your final submission.
