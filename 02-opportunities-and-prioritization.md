# 02 — Product Improvement Opportunities & Prioritization

To ground feature ideas in real developer pain rather than feature bloat, I started with **common challenges developers face in unfamiliar or large codebases** (cross-referencing Stack Overflow/JetBrains-style developer workflow bottlenecks with `fastapi/full-stack-fastapi-template`) and translated them into **12 distinct product opportunities** tailored to Code0's local-first architecture.

---

## 1. Core Developer Challenges in Unfamiliar & Large Codebases

1. **Change anxiety / unknown blast radius:** Engineers hesitate to refactor or let AI agents edit shared models, APIs, or auth helpers because they cannot quickly see downstream breakage.
2. **Invisible cross-boundary contracts:** REST/OpenAPI schemas, generated SDKs, message queues, and DB migrations hide real coupling from traditional import graphs.
3. **Opaque AI context & wasted tokens:** Developers don't know *why* an AI agent missed a critical file or stuffed 40k tokens of boilerplate into a turn.
4. **Onboarding overload ("Graph Hairball"):** Seeing 300 nodes helps architects but overwhelms new hires who just need a step-by-step path for one feature.
5. **Verification gap:** Finding *which* tests prove a change is safe takes almost as long as writing the change.
6. **Stale documentation & architectural drift:** Static diagrams and wiki pages drift silently after merges.
7. **Config & environment fragmentation:** `.env` variables, Docker Compose services, and CI/CD triggers break apps in ways pure AST analysis misses.

---

## 2. 12 Product Improvement Opportunities for Code0

| ID | Opportunity | Actual Problem It Solves | Target User | Builds On (Existing Code0) |
|---|---|---|---|---|
| **O1** | **Change Preview: Diff-Aware Blast-Radius Simulator** ⭐ | Developers & AI agents cannot see what downstream routes, generated SDKs, UI hooks, tests, or repos will break *before* committing a proposed change. | Mid/Senior Devs, Tech Leads, AI Agent Users | Code Graph + Functions + Tasks (approval gate) |
| **O2** | **Context Pack Inspector & Token Budget Debugger** ⭐ | Agent turns act as a black box: developers can't audit *why* files were included/excluded, spot missing implicit deps, or prevent wasted token spend. | Heavy AI Agent Users (Claude Code, Codex, Copilot) | Grounded Chat + Token Guardrails |
| **O3** | **Guided Architecture Tours ("Repo Maps for Humans")** ⭐ | Unfamiliar developers hit graph overload and still don't know *what order* to read files to understand an end-to-end feature (e.g., Auth/JWT). | New Hires, Interns, OSS Contributors | Functions + Code Graph + Git Tree |
| **O4** | **OpenAPI / Schema & Codegen Edge Bridge** | Generated clients (like `frontend/src/client/` from FastAPI `openapi.json`), GraphQL, and gRPC create blind spots in static import graphs. | Full-Stack & Microservice Teams | Cross-Repo Code Graph |
| **O5** | **Test-Impact Mapper ("Run What This Touches")** | After editing a route or model, engineers waste time running the entire test suite or guessing which Pytest/Playwright spec covers the change. | All Developers, CI-conscious Teams | Functions + Code Graph + Tasks |
| **O6** | **Config, `.env` & Infra Dependency Overlay** | Bugs often originate in mismatched `.env` keys (`config.py`), Docker Compose services, or CI workflows hidden from code-only graphs. | Full-Stack, Backend, DevOps Devs | Code Graph (pairs cleanly with Vörr AI) |
| **O7** | **PR Architecture Diff Digest** | Code reviews focus on line-by-line diffs and miss structural regressions (new circular deps, cross-layer imports, or unauthorized auth bypasses). | Tech Leads, PR Reviewers | Git Tree + Code Graph |
| **O8** | **Commit-Linked Stale-Doc & Diagram Alerts** | READMEs and architecture docs silently go out of date when underlying modules or routes change. | Staff Devs, Tech Leads, Docs Maintainers | Git Tree + Code Graph |
| **O9** | **Agent Execution Replay & Failure Postmortem** | When a BYO coding agent (Claude/Codex/Cursor) gets stuck or edits the wrong module, developers can't inspect the decision trace inside Code0. | AI-First Engineering Teams | Tasks + BYO Agent CLI bridge |
| **O10** | **Graph Query Language & Saved Perspectives** | Large monorepos make interactive clicking slow; power users want filterable queries (e.g., `calls:security.verify_token AND layer:routes`). | Senior/Staff Devs, Architects | Code Graph + Functions |
| **O11** | **Dead Code & Unused Route Confidence View** | Teams hesitate to delete legacy endpoints or utilities because they aren't sure whether another repo or dynamic call still references them. | Maintenance & Platform Engineers | Cross-Repo Code Graph |
| **O12** | **Interactive Local First-Run / Health-Check Map** | New devs get blocked setting up DB migrations, seed scripts (`initial_data.py`), and pre-start checks before writing a single line of code. | New Hires, Interns, OSS Contributors | Tasks + Config Overlay |

> ⭐ = Selected for the **Top 3 Feature Proposals** (see `03-proposals/`).

---

## 3. Prioritization Framework (RICE Scoring)

Scoring scale (relative to Code0's active VS Code developer base; **1–10** for Reach/Confidence normalization, **0.5–3.0** for Impact, **person-months** for Effort):

$$\text{RICE Score} = \frac{\text{Reach} \times \text{Impact} \times \text{Confidence}}{\text{Effort}}$$

| Rank | ID | Opportunity | Reach (1–10) | Impact (0.5–3) | Confidence (%) | Effort (PM) | **RICE** | Selected? |
|---|---|---|---|---|---|---|---|---|
| **1** | **O2** | Context Pack Inspector & Token Debugger | 9 | 2.5 | 90% | 1.5 | **13.5** | ✅ Proposal #2 |
| **2** | **O1** | Change Preview: Blast-Radius Simulator | 9 | 3.0 | 85% | 2.0 | **11.5** | ✅ **Proposal #1 (Full PRD)** |
| **3** | **O3** | Guided Architecture Tours | 8 | 2.0 | 85% | 1.5 | **9.1** | ✅ Proposal #3 |
| **4** | **O5** | Test-Impact Mapper | 8 | 2.0 | 80% | 1.5 | **8.5** | Phase 2 |
| **5** | **O4** | OpenAPI / Schema & Codegen Edge Bridge | 7 | 2.5 | 85% | 2.0 | **7.4** | Phase 1 (feeder into O1) |
| **6** | **O7** | PR Architecture Diff Digest | 7 | 2.0 | 80% | 2.0 | **5.6** | Phase 2 |
| **7** | **O6** | Config, `.env` & Infra Dependency Overlay | 7 | 2.0 | 75% | 2.0 | **5.3** | Phase 2 |
| **8** | **O8** | Commit-Linked Stale-Doc Alerts | 6 | 1.5 | 75% | 1.5 | **4.5** | Phase 3 |
| **9** | **O10** | Graph Query Language & Saved Perspectives | 5 | 2.0 | 80% | 2.0 | **4.0** | Phase 3 |
| **10** | **O9** | Agent Execution Replay & Postmortem | 6 | 2.0 | 65% | 2.5 | **3.1** | Phase 3 |
| **11** | **O12** | Local First-Run / Health-Check Map | 5 | 1.5 | 70% | 2.0 | **2.6** | Phase 3 |
| **12** | **O11** | Dead Code & Unused Route Confidence View | 4 | 1.5 | 70% | 2.5 | **1.7** | Backlog |

### Why **O1 (Blast-Radius Simulator)** Was Chosen for the Complete PRD (Ahead of O2)
Although **O2** has a slightly higher quick-win RICE score because its UI effort is lower, **O1** delivers **highest strategic impact (3.0/3.0)** and creates a defensible moat for Code0: it directly upgrades the **two-phase Tasks approval gate**, turns the Code Graph from a *passive visualization* into an *active pre-commit safety net*, and differentiates Code0 sharply from every generic IDE chat extension.

---

## 4. Impact vs. Effort Matrix

```mermaid
flowchart TB
    subgraph Q1["HIGH IMPACT · LOW EFFORT (Quick Wins — Do First)"]
        O2["O2: Context Pack Inspector"]
        O3["O3: Guided Architecture Tours"]
        O5["O5: Test-Impact Mapper"]
    end
    subgraph Q2["HIGH IMPACT · MEDIUM-HIGH EFFORT (Strategic Bets)"]
        O1["O1: Blast-Radius Simulator ★ PRD"]
        O4["O4: OpenAPI / Codegen Bridge"]
        O7["O7: PR Architecture Diff Digest"]
    end
    subgraph Q3["MOD. IMPACT · LOW-MOD. EFFORT (Fill-Ins)"]
        O8["O8: Stale-Doc Alerts"]
        O6["O6: Config & .env Overlay"]
        O12["O12: First-Run Health Map"]
    end
    subgraph Q4["LOWER REACH / HIGHER EFFORT (Later / Backlog)"]
        O10["O10: Graph Query Language"]
        O9["O9: Agent Replay Postmortem"]
        O11["O11: Dead Code Confidence"]
    end
```

---

## 5. Recommended 3-Phase Roadmap

| Phase | Horizon | Theme | Opportunities Included | Key Outcome |
|---|---|---|---|---|
| **Phase 1: Trust & Control** | Months 1–2 | Make AI context transparent & safe | **O2** (Context Pack Inspector), **O1 MVP** (Single-repo Blast-Radius Simulator), **O4 subset** (OpenAPI edge parser) | Higher developer trust in agent edits; fewer wasted tokens & broken contract edits |
| **Phase 2: Team Velocity** | Months 3–4 | Close review & onboarding loops | **O3** (Guided Architecture Tours), **O5** (Test-Impact Mapper), **O1 v2** (Cross-repo blast radius), **O7** (PR Arch Diff) | Faster onboarding & safer PR reviews across multi-repo teams |
| **Phase 3: Platform Depth** | Months 5–6 | Full-system awareness (bridge to Vörr AI) | **O6** (Config/Infra Overlay), **O8** (Stale-Doc Alerts), **O10** (Saved Graph Queries), **O9** (Agent Replay) | Unified source-to-runtime intelligence inside Code0 |
