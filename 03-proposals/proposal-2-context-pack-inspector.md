# Feature Proposal 2: Context Pack Inspector & Token Budget Debugger

**Opportunity ID:** O2  
**Strategic Theme:** Make Code0's AI context layer *transparent, auditable, and tunable*

---

## 1. Problem Statement
Code0's core promise is giving coding agents (Claude Code, Codex, Copilot CLI, Cursor, or OpenRouter models) *better, grounded architectural context* while enforcing token guardrails. However, when an agent produces an incomplete or hallucinated answer — for example, forgetting JWT validation in `backend/app/core/security.py` or missing `frontend/src/client/` — developers currently have no easy way to answer:
- *Which exact files and symbols did Code0 pass to the agent?*
- *Why was a noisy file included (and consuming 30% of the token budget)?*
- *Why was a critical file excluded?*

Without observability, developers lose trust in automated context injection and fall back to manually `@`-mentioning files — erasing Code0's main productivity advantage.

---

## 2. Target Users
- **Primary:** Power users running local coding agent CLIs (Claude Code, Codex, Copilot CLI) through Code0 who care about output accuracy and API token cost.
- **Secondary:** Tech Leads / Platform Engineers who want consistent, repo-wide context rules checked into Git for their whole team.

---

## 3. Proposed Solution
A collapsible **Context Pack Inspector** panel inside Code0's Chat / Agent view displaying the exact payload assembled for each turn:
1. **Token Budget Bar:** Visual stacked bar showing tokens allocated to *User Prompt*, *Graph Structure*, *Matched Functions*, *Pinned Files*, and *Headroom Remaining*.
2. **Evidence Table with Inclusion Reasons:** Lists every included file/symbol with its token count and reason tag (`AST-caller`, `Route-hop`, `Git co-change`, `User pinned`).
3. **Exclusion & Blind-Spot Warnings:** Flags high-proximity nodes dropped due to token cap (e.g., *"Dropped `core/security.py` (1,420 tokens) — token guardrail reached"*) or skipped generated folders (`frontend/src/client/`).
4. **One-Click Controls & Repo Rules:** Pin, exclude, or adjust depth (`1-hop` vs `2-hop`) and immediately **Re-run Turn**. Users can save recurring overrides to `.code0/context-rules.json` (git-committable for team consistency).

---

## 4. User Workflow
1. Developer asks Code0 Chat: *"Add rate limiting to the login endpoint."*
2. Agent responds — developer notices the suggestion skips existing config constants in `core/config.py`.
3. Developer expands **Context Pack (11.4k / 16k tokens)**.
4. Inspector shows `backend/app/tests/` consumed 4.2k tokens while `core/config.py` was **trimmed due to budget**.
5. Developer clicks **Exclude `tests/`** + **Pin `core/config.py`** → **Re-run Turn** (optionally clicks *Save rule to repo*).

---

## 5. Expected Benefits
- **Faster debugging of bad AI answers** (distinguishing *missing context* from *model reasoning error*).
- **Measurable token savings (15–35% target)** by trimming irrelevant boilerplate or test fixtures on planning turns.
- **Higher repeat adoption** of Code0's context layer vs. manual file selection.
- **Zero-friction team standardization** via version-controlled `.code0/context-rules.json`.

---

## 6. Technical Considerations & Dependencies
- **Metadata Only, Local Storage:** Log context-pack manifests locally inside VS Code workspace state (no remote telemetry of source file contents).
- **Exact Tokenizer Alignment:** Use fast local token estimation (e.g., `tiktoken` / character-ratio fallback per selected model family) with clear `~approx` indicator when driving external CLIs that manage their own prompt envelopes.
- **Graceful Degradation for BYO CLIs:** For tools like Claude Code / Copilot CLI where Code0 supplies a context preamble rather than controlling the full turn, show *"Code0-Injected Context"* vs *"Agent-Native Reads (not controlled by Code0)"*.
- **Dependencies:** Grounded Chat context builder, token guardrail module, workspace config loader.
