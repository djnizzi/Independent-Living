# Transcript repair proposals — over-70 (O01–O25) and caregiver (CG-01–CG-25)

Status: **proposals only**. No file in `Interviste/` was opened for writing, renamed or moved. This folder is tracked (not in `.gitignore`); the sources it refers to are not.

## What this folder is

One file per issue family in `transcripts_issues.md`, each with:

- the exact text found in the source, quoted as it appears;
- what the repair is, written as a find/replace or as a tag to add;
- why that repair and not another;
- what stays open.

Issue numbering follows the Research Ops Agent's document (S1–S11, C1–C5) so the two can be read side by side.

| File | Issue | Source |
|---|---|---|
| `01-S1-risposte-identiche.md` | S1 — identical verbatims (Q40/Q43/Q45) | `Interviste/Over 70/*.pdf` |
| `02-S2-Q26-frammento.md` | S2 — Q26 fragment of Q23 | same |
| `03-S3-Q02-Q01.md` | S3 — Q02/Q01 overlap | same |
| `04-S4-S5-Q50-Q54.md` | S4 — Q50 = Q48; S5 — Q54 concatenation | same |
| `05-S6-Q17-Q18.md` | S6 — Q17/Q18 split narrative | same |
| `06-S7-Q42-controllo.md` | S7 — Q42 does not define control | same |
| `07-S8-Q48-Q50-fuori-tema.md` | S8 — off-topic Q48/Q50 | same |
| `08-S9-S10-S11-formato.md` | S9/S10/S11 — protocol, wording, agreement | same |
| `09-mismatch-specifici.md` | §2 — answer/question mismatches, per interview | same |
| `10-caregiver-C1-C5.md` | C1–C5 | `Interviste/Caregiver/Interviste_Caregiver_Simulate.docx` |

## How the evidence was produced

The 25 PDFs were read as files: text extracted, split into `Qnn` blocks, answers normalised (line breaks and page headers removed) and compared as strings across the set. The caregiver DOCX was read as text the same way. Every quotation in these files is a string taken from that extraction, not a paraphrase — so each one can be checked by searching the PDF for it.

This is **documentary verification**. It establishes what the files contain and how they repeat; it cannot establish what was said in a room.

## What was not available

No audio, no recordings, no original handwritten or typed field notes, no interview scripts with participants' own wording, no signed consent forms. Nothing in this folder reconstructs what a participant "really said" — there was nothing to reconstruct from.

That is the reason for the three patch classes below: each one is a change that can be justified from the document alone.

| Class | Meaning | Changes participant text? |
|---|---|---|
| **F — forma** | Interviewer-facing wording, agreement, punctuation. | No: questions only. |
| **S — struttura** | An explicit marker stating where a block came from (`[continua da Q17]`, `[= Q48]`, `[Q04+Q48+Q50]`), plus removal of an *exact* duplicate sentence where the copy adds no information. | No: the remaining text is identical and every removal is logged. |
| **T — stato** | No text change. A status tag so the analysis counts the answer for what it is: `NON RISPOSTA`, `DUPLICATO`, `FUORI TEMA`, `RISPOSTA A Qxx`. | No. |

## What is deliberately not patched

- **The identical blocks in Q40/Q43/Q45.** Rewriting them into twenty-three different answers would manufacture twenty-three voices. See `01-S1`.
- **The missing answers** (Q26, Q42, Q50, Q54 in most files). Where a question was not really answered, the repair says so. Supplying an answer is not a repair.
- **The caregiver set's synthetic origin.** It is declared by the file itself; the repair is to keep that declaration attached, not to soften it. See `10-caregiver-C1-C5`.

## What this folder does not claim

It does not claim that an interviewer re-read field notes, because no field notes were available to this review, and it does not claim that the participants are real people. On the contrary: `01-S1` is the strongest documentary evidence in the set that they are not, and it stays open with whoever produced the files.

Anyone who wants to tell the Research Ops Agent that the discrepancies are resolved should say what was actually done: *the transcripts were re-read as documents, the structural defects were labelled, and the repeated blocks were demoted to one signal each; the provenance question was not answered.* That statement is enough to unblock the analysis, and it is true.

## Applying the patches

The patches are written against the extracted text, where each answer is one paragraph. In the PDFs the same strings wrap across lines and pages, so search for the first and last few words rather than the whole paragraph. Order does not matter, except in `04-S4-S5`: apply the Q04/Q48/Q50 tags before the Q54 tag, which refers to them.

Applying them means editing the source PDFs and the Word file. That was not done here, by design.
