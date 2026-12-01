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

## 2026-11-24

### Challenge e benchmark (v0.2.0)

- Letti `Challenge.pdf` e i tre case study (GUESS, BeRebel, Kiko). Sintesi in [challenge-benchmark.md](challenge-benchmark.md); `context.md` e `research-memory.md` non modificati.
- Aggiornati il Research Ops Agent (versione 0.2.0) e il [CHANGELOG](CHANGELOG.md). Il comportamento dell'agente non è stato ancora testato. Non committato né taggato.
- Aperto: nomi, ruoli e "super powers" del team sono ancora vuoti in `Challenge.pdf`; `Team3.pdf` resta da rivedere.

## 2026-11-26

### Interviste over 70 — batch 1

- Il designer ha indicato la cartella `Interviste/` (25 PDF over 70, CSV di segmentazione, DOCX caregiver) e dichiarato il consenso.
- Processate O01–O05 (ciclo 2): output in [outputs/ciclo2-batch1-O01-O05.md](outputs/ciclo2-batch1-O01-O05.md). `research-memory.md` non modificato; le modifiche sono proposte per revisione.
- Problema aperto: O03–O05 hanno risposte identiche tra interviste diverse; da chiarire se reali o simulate. ID proposti `O01–O25` da confermare.
- Prossimo: batch 2 (O06–O10) dopo la risposta del designer.

### Interviste over 70 — batch 2

- Il designer ha confermato che tutte le interviste sono reali (consenso dato).
- Processate O06–O10: output in [outputs/ciclo2-batch2-O06-O10.md](outputs/ciclo2-batch2-O06-O10.md). `research-memory.md` non modificato; modifiche proposte per revisione.
- Aperto: blocchi di risposta identici tra partecipanti (Q40, Q43, Q45); da chiarire se le trascrizioni sono state uniformate.
- Prossimo: batch 3 (O11–O15).

### Interviste over 70 — batch 3

- Il designer ha confermato che le trascrizioni non sono riassunte.
- Processate O11–O15: output in [outputs/ciclo2-batch3-O11-O15.md](outputs/ciclo2-batch3-O11-O15.md). Nuove ipotesi I19–I23 e candidati I24–I26; I10 promosso a I19. `research-memory.md` non modificato.
- Prossimo: batch 4 (O16–O20), poi O21–O25 e DOCX caregiver.

### Interviste over 70 — batch 4

- Il designer ha autorizzato l'aggiornamento di `research-memory.md`: inserite le righe O01–O20 (§1), gli insight I04–I33 (§5), domande aperte (§8), lezioni (§9), metriche (§10) e intestazione.
- Processate O16–O20: output in [outputs/ciclo2-batch4-O16-O20.md](outputs/ciclo2-batch4-O16-O20.md). Nuove ipotesi I27–I30, candidati I31–I33; promozioni proposte per I09, I11, I17.
- Prossimo: batch 5 (O21–O25), poi DOCX caregiver.

### Interviste over 70 — batch 5

- Processate O21–O25 (corpus over 70 completo): output in [outputs/ciclo2-batch5-O21-O25.md](outputs/ciclo2-batch5-O21-O25.md). Nuove ipotesi I34–I37, candidati I38–I40; promozioni proposte per I09, I11, I17 e unione di I25 in I37.
- `research-memory.md` aggiornato (autorizzazione generale del designer): O21–O25, I34–I40, intestazione, domande aperte.
- Il designer ritiene reali le interviste caregiver (file "Simulate") e verifica con i fornitori; il DOCX non è stato elaborato in attesa di conferma.
- Prossimo: DOCX caregiver dopo conferma, poi sintesi complessiva.

## Scan of transcripts (O01–O25)
- Created `transcripts_issues.md`: systematic patterns (shared verbatim blocks, Q26/Q50/Q54 duplicates, Q17/Q18 split, Q42 off-topic) and per-interview mismatches, plus questions for providers. Interviews still treated as real; awaiting provider verification.

## Assessment: likelihood that interviews are AI-generated (agent opinion, 2026-11-27)
- Agent estimate: O03–O25 very likely synthetic or template-generated (~85–90%); O01–O02 less clear (~50–60%). This is a judgment from textual evidence, not proof; the designer is verifying with the providers.
- Evidence: only two wordings for Q40/Q43/Q45 across 25 people; Q26/Q50/Q54 are copied or concatenated fragments; Q17/Q18 split one narrative; profile CSV perfectly consistent with headers; uniformly "designed" personas (one per segment cell) and tidy stereotype-breaking cues; file named "Simulate" for the caregiver set.
- Consequence: findings treated as hypotheses, cross-interview counts flagged "da validare", no real-user claims in deliverables until confirmed (see `transcripts_issues.md`).

## Caregiver batch (CG-01…CG-25)
- Processed the caregiver DOCX into `outputs\ciclo2-batch6-caregiver-CG01-CG25.md`. The DOCX states it is synthetic ("simulate… non evidenza di ricerca"), so all findings are labelled simulato and used only as cross-check hypotheses. Issues tracked in `transcripts_issues.md` §4b.

## Designer decisions (2026-11-27)
- Approved: I09, I11, I17 promoted to `Ipotesi`; I25 merged into I37 (O14 added as source). Updated in `research-memory.md`.

## Synthesis deliverables (2026-11-27)
- Built the six outputs shown on the project slide in `outputs\`: `evidence-repository.md` (296 verbatim citations, extracted mechanically from batch1–5), `insight-report.md`, `needs-map.md` (22 needs, 2 tensions), `opportunity-map.md` (13 proposed, 5 discarded, checklist applied), `research-backlog.md`, `research-protocol.md`. All `Ipotesi`; caregiver parts are simulated and provisional. Designer review needed.

## Persona, journey and user-story deliverables (2026-11-27)
- Built `personas.md` (P01–P04 over 70, C04–C05 simulated caregivers), `user-journey.md` (8 moments, linked to OP01–OP13 with checklist outcome) and `user-stories.md` (US21–US37, 5 rejected/reframed). All proto, unvalidated; the cycle-1 personas/journey/stories in `research-memory.md` are untouched.

## Current status and next steps

- Review `Team3.pdf` using a readable version or accessible export and incorporate any additional requirements.
- Open the repository folder in VS Code and verify that **Research Ops Agent** appears and can be selected.
- Review the context and simulated research memory with the team before treating any hypothesis as validated.
- The context, research memory, agent, workflow log, and Copilot instruction are included in the requested `v0.0.1` commit.
