# Feature Proposal 3: Guided Architecture Tours ("Repo Maps for Humans")

**Opportunity ID:** O3  
**Strategic Theme:** Bridge the gap between *machine-readable graphs* and *human learning paths*

---

## 1. Problem Statement
When a new engineer, intern, or open-source contributor opens an unfamiliar codebase in Code0, the Code Graph gives them a 30,000-foot map — yet **a map without an itinerary still causes decision paralysis**. On a repo like `fastapi/full-stack-fastapi-template`, a new developer doesn't want to explore 80 nodes randomly; they want a 5-minute guided walkthrough answering:
- *"How does a user login request travel from React to PostgreSQL and back?"*
- *"If I add a new CRUD feature, which exact files do I touch in order?"*

Static onboarding docs rot within weeks, and recording Loom videos is expensive to maintain.

---

## 2. Target Users
- **Primary:** Newly hired engineers, interns, and developers rotating onto an unfamiliar team or microservice.
- **Secondary:** Senior engineers / tech leads who repeatedly onboard teammates and want living, git-tracked walkthroughs.

---

## 3. Proposed Solution
**Guided Architecture Tours** turns Code0's existing Function Explorer, Code Graph, and Git Tree into interactive, step-by-step walkthroughs stored right inside `.code0/tours/*.tour.json`:
1. **Auto-Generated Starter Tours:** On first workspace index, Code0 proposes 3 starter tours derived from entrypoints, routes, and auth middleware (e.g., *App Startup & Wiring*, *Auth / JWT Flow*, *Primary CRUD Request Path*).
2. **Synchronized Dual View:** Stepping through a tour highlights the **exact node on the Code Graph** AND jumps the editor cursor to the corresponding **code snippet** with a concise 2–3 sentence explanation and *"Next hop →"* button.
3. **Commit-Pinned Drift Detection:** Each tour step stores a lightweight symbol/AST anchor + last-verified Git commit SHA. If the underlying function moves or changes significantly, Code0 flags the step as *"Needs refresh (changed in commit `a4f92c`)"* instead of silently pointing at the wrong line.
4. **Team Sharing:** Tours live as plain JSON in `.code0/tours/` so teams commit, review, and update them right alongside code PRs.

---

## 4. User Workflow
1. New intern opens `fastapi/full-stack-fastapi-template` in VS Code with Code0 installed.
2. Code0's Welcome / Functions sidebar shows **"Recommended Tours (3)"** → intern clicks *"Trace Auth & JWT Login Flow"*.
3. Code0 steps through 6 anchored hops: `frontend/src/routes/login.tsx` → `hooks/useAuth.ts` → `client/` API call → `backend/app/api/routes/login.py` → `core/security.py` → `core/db.py`.
4. Step 4 shows an amber badge: *"Updated 3 days ago in PR #142 — click to verify."*
5. Intern finishes the walkthrough in 5 minutes with a verified mental model and optional *"Ask Chat about this tour"* button.

---

## 5. Expected Benefits
- **Faster time-to-first-PR** for new hires and cross-team contributors.
- **Lower senior-engineer interruption cost** during onboarding sprints.
- **Self-maintaining documentation:** AST anchors + Git drift badges eliminate silent doc rot.
- **Natural viral team adoption:** One senior engineer commits a `.code0/tours/` file, and every teammate opening the repo discovers Code0 value immediately.

---

## 6. Technical Considerations & Dependencies
- **AST-First Anchoring:** Anchor steps by `file_path + symbol_name + AST hash` rather than raw line numbers so whitespace edits don't break tours.
- **Local-First Synthesis:** Starter tour generation uses Code0's existing local route/call graph deterministically first; optional LLM summarization uses the user's configured BYO model (OpenRouter / local CLI) only on explicit user click.
- **Interoperability:** Keep `.code0/tours/*.json` schema simple and optionally importable/exportable from VS Code's popular CodeTour format to lower migration friction.
- **Dependencies:** Function Explorer routing graph, Code Graph node highlighting API, Git Tree commit hash lookup.
