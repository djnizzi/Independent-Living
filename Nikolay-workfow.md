# Nikolay's workflow

This is the ongoing project workflow log. The Copilot assistant acts as orchestrator: record project discussions, decisions, completed work, open questions, and next steps here. Keep entries factual and identify limitations; do not record credentials, private interview data, or sensitive personal information.

The research evidence and its validation status belong in [research-memory.md](research-memory.md); the stable project brief belongs in [context.md](context.md).

## 2026-11-23

### Repository setup

- Created the `Independent Living` subfolder and initialized a Git repository on `main`.
- Added a README containing only the title "Independent Living" and pushed the initial commit to [GitHub](https://github.com/djnizzi/Independent-Living).

### Sources and project context

- Confirmed Figma MCP access and inspected the **Cover** page.
- Read the available text metadata from [01. Brainstorming Azzurra](https://www.figma.com/design/XPH6H7C0SX9qvFE0pZPRye/Independent-Living----Eng?node-id=9-3): the challenge, research approach, example prompts, service directions, consent, and measurement guidance.
- Read `Independent_Living_Research_Kit.docx`: the research cycle, simulated interviews, proto-personas, journey, user stories, shared memory, agent prompt, and metrics.
- Attempted to read `Team3.pdf`, but its contents could not be reliably extracted or rendered. **The PDF has not been reviewed**; its requirements remain to be checked.
- Created [context.md](context.md) and [research-memory.md](research-memory.md). The initial interviews and personas are simulated and must not be presented as real research.

### Research Ops Agent

- Created the [Research Ops Agent](.github/agents/research-ops-agent.agent.md) as a Copilot custom agent. Its role is to support the UX team with evidence-linked research, while the designer validates insights.
- Explained how to activate it: open the `Independent Living` folder as the VS Code workspace, start a Copilot chat, and select **Research Ops Agent** from the Agent dropdown. Check **Chat: Open Customizations** if it is missing. Activation has not yet been verified.

### Orchestration and workflow tracking

- The user requested that the Copilot assistant act as orchestrator and keep this file updated with project discussions and work.
- Created this log and a repository-wide Copilot instruction to prompt future sessions to maintain it.
- The user requested a commit and push tagged `v0.0.1` for the project setup files.

### Agent revision requested

- Claude examined `v0.0.1` and proposed improvements; the designer asked Copilot to implement them after review and confirmation.
- The designer approved the proposed changes, separate agent/project versioning, a `v0.1.0` Git tag, the citation-checker conventions, and this workflow update.
- The designer retained ownership of insight validation and the metrics baseline. `context.md` and `research-memory.md` must not be modified without permission.
- Implemented the eight logical changes in the requested order, including synthetic adversarial fixtures and citation-checker tests. The checker tests use only synthetic fixture material; the three agent-behavior scenarios still need to be run and reviewed with the designer.

## Interviewers' repairs (2026-12-01)
- Designer reported the discrepancies; the interviewers' team returned `transcript-repairs\` (10 files + README): tags only, no source edited, provenance explicitly **not** resolved (no audio/field notes/consent forms). I read all files and checked them against `transcripts_issues.md`.
- Corrections to my register: denominator 23 not 25; Q50 = Q48 in 9 files (O14 added); Q01 carries the Q02 sentence (8 files); new shared block Q18 O16 = O24; Q42 gives 3 usable definitions; Q50 gives a situation in ~4 files.
- Applied: `transcripts_issues.md` §7; `evidence-repository.md` Qualità column re-tagged (43 rows, quotes untouched); caveats in insight-report, needs-map, user-journey, user-stories; `research-memory.md` counting rules.
- Not applied: no change to the PDFs/DOCX; B01–B02 (provider/provenance) remain open. A statement that the discrepancies are "resolved" would be inaccurate: structural defects are labelled, provenance is open.

### 2026-12-01 – Punti 3–5 (priorità, Team3.pdf, controllo coerenza)
- Opportunity Map §3: motivazione delle priorità riallineata ai bisogni ri-valutati; OP09 segnalata (N12 e N13 Media). Note aggiunte a journey e stories.
- `Team3.pdf` (Onboarding) letto: brief e metriche (tempo protocollo→sintesi, insight tracciabili, revisioni umane) coincidono con `context.md`; nessuna modifica.
- Controllo coerenza: nessun ID OP/N orfano, nessun mojibake nei file `.md`. `check_citations.py` non applicabile (richiede fonti `ID.md`).
- CHANGELOG v0.2.0: evidenza compilata con i limiti. `metrics\log.md` resta vuoto: tempi non misurati. Nessun tag (non è un repo git).

## FigJam experiment: handoff vs direct (2026-12-02)

- Designer asked to try both approaches and compare outputs with the team. Same sources (`context.md`, `research-memory.md`, `outputs/*`), same four artifacts (personas, journey, needs map, insight overview), all evidence shown together, no extra simulated/real badges (designer decision); source IDs and source status text were kept.
- Both were built in the designer's board [Independent Living UX Research](https://www.figma.com/board/idxpXfqtQaTOFO4h7Z1Bmd/Independent-Living-UX-Research), in separate sections. Approach A: Research Ops wrote `outputs/handoff-figjam.md` (about 2 min), then a general-purpose publisher read only that file (section `6:454`, 12600×3400, about 3.5 min, 6 `use_figma` calls). Approach B: Research Ops built directly with the Figma MCP (section `4:2`, 9770×1595, about 3.7 min, about 14 calls).
- Content comparison: both rendered 6 personas (P01–P04, C04, C05), 8 journey stages, 15 needs, 8 insights. A also has a "pain point" row and tension stickies; B has no pain-point row (not separated in the source) and uses 6 insight themes.
- Shared limits: shapes, not native FigJam tables; text heights estimated by hand; dense text; cycle-1 simulated personas left out (ID clash with the cycle-2 P01–P04).
- Rule tension: showing simulated and real material together without badges conflicts with the agent's own marking rule; the agent kept the original textual status only. Decision recorded as the designer's.
- Not verified: visual quality was not judged by Copilot (screenshots too small); B's Personas section was not re-read after a text fix. A leftover draft file from B ("Independent Living - Approach B (direct)", partial Personas) was not deleted.
- The new handoff file `outputs/handoff-figjam.md` is not yet committed.
- Designer's first impression (not a decision): Approach A looked better at first glance; the team will discuss and decide.

## Current status and next steps

- Team compares the A and B sections in the board and decides the approach.
- `context.md` was updated at the designer's request (2026-11-24): the PDF is now listed as reviewed and a "Client brief" section records the client, challenge, optional-caregiver constraint, asset, metrics, and designer role. `research-memory.md` was not changed.
- Run scenarios T1–T3 with the Research Ops Agent and review the results with the designer.
- Review the context and simulated research memory with the team before treating any hypothesis as validated.
- The context, research memory, agent, workflow log, and Copilot instruction are included in the requested `v0.0.1` commit.
