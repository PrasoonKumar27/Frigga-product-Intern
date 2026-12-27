# Frigga Cloud — Product Management Intern Challenge
## Product: Code0 (CodeZero) VS Code Extension (`frigga.code0`)

**Candidate:** Prasoon Kumar  
**Role:** Product Management Intern, Frigga Cloud  
**Reference Repository:** [`fastapi/full-stack-fastapi-template`](https://github.com/fastapi/full-stack-fastapi-template)  
**Product Evaluated:** [Code0 (CodeZero) — VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=frigga.code0)

---

## Submission Contents

| # | Deliverable | File | Description |
|---|---|---|---|
| 1 | **Product Experience Report** | [`01-product-experience-report.md`](./01-product-experience-report.md) | Developer-perspective exploration of Code0 on `fastapi/full-stack-fastapi-template`: strengths, friction points, and evaluation against developer workflows. |
| 2 | **Opportunities & Prioritization** | [`02-opportunities-and-prioritization.md`](./02-opportunities-and-prioritization.md) | 12 grounded product improvement opportunities with root problems, RICE scoring, Impact vs. Effort prioritization matrix, and phased roadmap. |
| 3 | **Feature Proposal 1 (Flagship)** | [`03-proposals/proposal-1-change-impact-simulator.md`](./03-proposals/proposal-1-change-impact-simulator.md) | **Change Preview: Diff-Aware Blast-Radius Simulator** — predicting breakage across routes, schemas, generated OpenAPI clients, and cross-repo consumers before commit. |
| 4 | **Feature Proposal 2** | [`03-proposals/proposal-2-context-pack-inspector.md`](./03-proposals/proposal-2-context-pack-inspector.md) | **Context Pack Inspector & Token Debugger** — making Code0's agent context selection transparent, auditable, and tunable per repository. |
| 5 | **Feature Proposal 3** | [`03-proposals/proposal-3-guided-architecture-tours.md`](./03-proposals/proposal-3-guided-architecture-tours.md) | **Guided Architecture Tours** — converting static Code Graphs and Function flows into interactive, git-pinned onboarding walkthroughs for humans. |
| 6 | **Complete PRD (Proposal #1)** | [`04-prd-change-impact-simulator.md`](./04-prd-change-impact-simulator.md) | Full Product Requirements Document with personas, user stories, FR/NFR specs, Mermaid user journey & workflow diagrams, UI wireframes, milestones, metrics, and acceptance criteria. |
| 7 | **Code0 Usage Reflection** | [`05-code0-usage-reflection.md`](./05-code0-usage-reflection.md) | 5 structured Code0 exploration examples documenting goal, what Code0 helps with, independent verification steps, and live-session fill-in prompts. |
| 8 | **Print-Ready Consolidated Submission** | [`submission.html`](./submission.html) | Single styled HTML document combining all deliverables — open in any browser and press **Cmd+P → Save as PDF** for a polished PDF submission. |

---

## Executive Summary

**Code0 (CodeZero)** occupies a compelling, differentiated position in the AI coding ecosystem: rather than trying to replace coding agents like Claude Code, OpenAI Codex, GitHub Copilot CLI, or Cursor, it acts as a **local-first architectural context layer** inside VS Code — indexing cross-repository graphs, function execution flows, git history, and two-phase task approvals.

Exploring this architecture against a realistic full-stack codebase ([`fastapi/full-stack-fastapi-template`](https://github.com/fastapi/full-stack-fastapi-template), which combines Python/FastAPI, SQLModel/Alembic, React/TypeScript, an OpenAPI-generated SDK, Docker Compose, and GitHub Actions) highlights a clear strategic theme:

> **Code0 is very strong at mapping *what exists today*. Its biggest opportunity is helping developers and agents reason about *what breaks tomorrow*, *why the agent saw specific context*, and *where a human should start reading*.**

### Before Final Submission (Quick Checklist for Prasoon)
1. Install `frigga.code0` in VS Code and clone `https://github.com/fastapi/full-stack-fastapi-template`.
2. Walk through the 5 scenarios in [`05-code0-usage-reflection.md`](./05-code0-usage-reflection.md) and replace the `[Insert live observation]` markers with your exact observations, latency/timing notes, and screenshots.
3. Open [`submission.html`](./submission.html) in Chrome/Safari → **Print → Save as PDF** (or copy sections into Google Docs) before submitting.

---

## Evaluation Rubric Alignment

| Evaluation Criterion | Weight | Where Addressed |
|---|---|---|
| Product understanding | 15% | `01-product-experience-report.md`, `05-code0-usage-reflection.md` |
| Problem identification & research | 15% | `01-product-experience-report.md`, `02-opportunities-and-prioritization.md` |
| Feature innovation & originality | 20% | `02-opportunities-and-prioritization.md`, `03-proposals/*` |
| Developer usefulness & user impact | 15% | `03-proposals/*`, `04-prd-change-impact-simulator.md` |
| Product documentation | 15% | Complete PRD, diagrams, wireframes, `submission.html` |
| Technical feasibility | 10% | Technical considerations & architecture in `03-proposals/*` and `04-prd-change-impact-simulator.md` |
| Roadmap & prioritization | 10% | RICE scoring, Impact vs. Effort matrix, and 3-phase roadmap in `02-opportunities-and-prioritization.md` |
