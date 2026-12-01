# S9 / S10 / S11 — two protocols, two wordings, one agreement defect

Three related items, all documented rather than rewritten. Only S11 produces an actual text patch.

## S9 — two different protocols, documented as such

| | O01, O02 | O03–O25 |
|---|---|---|
| Questions | 32 and 41 | 24 (identical IDs) |
| Follow-ups | present: `Approfondimento — <domanda>` | none |
| Header | «Lucia — 73 anni», then «Scheda partecipante» | «Intervista 03 — Teresa, 71 anni», then «TEAM 03 · INDEPENDENT LIVING / DISCOVERY · OVER 70» |
| Age field | «Età / 73 anni — fascia 70–74» | «Fascia d'età / 71 anni · 70–74» |
| Functional field | «Nessuna limitazione significativa riferita» | «Nessuna difficoltà significativa» |
| Living context | «Vive con il marito» | «Con la moglie» |
| Last question | Q55 | Q54 |

The two files are also the only ones with an interviewer follow-up, a genuine Q54, and unique answers throughout. They are a **different instrument**, not two deeper interviews from the same round.

Patch, class **S** (metadata only, one line in the header block):

```diff
 TEAM 03 · INDEPENDENT LIVING / DISCOVERY · OVER 70
+[PROTOCOLLO P1 — 32/41 domande, con approfondimenti · fuori dalla matrice O03–O25]
```

and for O03–O25:

```diff
+[PROTOCOLLO P2 — 24 domande, senza approfondimenti]
```

There is nothing to correct in the content; the defect is that the set is treated as homogeneous when it is not. Any comparison of "depth" between O01/O02 and the rest is a comparison of instruments.

**Also worth recording:** the segmentation matrix covers O03–O25 only, so the profile fields of O01 and O02 cannot be checked against anything. They are the two files with the richest material, and the two with the least verification.

## S10 — question wording differs between protocols (no patch)

Verified strings:

| Question | O01 / O02 | O03–O25 |
|---|---|---|
| Q02 | «Mi racconta com'è stata la sua giornata di ieri?» | «Mi racconta com'è stata una sua giornata recente, dal risveglio alla sera?» |
| Q17 | «Quanto si sente tranquilla e sicura quando si trova nella sua abitazione?» | «Quanto si sente tranquillo e sicuro quando si trova nella sua abitazione? Da cosa dipende questa sensazione?» |

The O03–O25 wording is the better one — it asks for the dependency and avoids pinning the answer to "yesterday". The problem is downstream: every answer to the revised question still begins with «Ieri…», the framing of the older wording. That is consistent with answers written against a script that was later edited, and it is worth one line in the method notes, not a patch: "recent day" includes yesterday, so the answers remain valid answers.

## S11 — masculine agreement in the question text (text patch)

This is the one item here that changes text, and it changes **only interviewer wording**, never a participant's words.

Verified: in O03–O25 the question text is masculine for all 23 participants, including the twelve women (O03 Teresa, O05 Fatima, O07 Rosa, O09 Anna Maria, O11 Elisa, O13 Silvana, O15 Giulia, O16 Nadia, O18 Beatrice, O21 Mirella, O23 Claudia, O25 Olimpia). In O01 — a woman — the same question is correctly «tranquilla e sicura», and O02's Q49 is «preparato» for a man. The template was written for one gender and never adapted in the standard protocol.

Affected strings, class **F**:

```diff
-Q17 — Quanto si sente tranquillo e sicuro quando si trova nella sua abitazione?
+Q17 — Quanto si sente al sicuro quando si trova nella sua abitazione?
 Da cosa dipende questa sensazione?
```

```diff
-Q20 — Se avesse bisogno di aiuto urgente mentre è da solo in casa, cosa farebbe?
+Q20 — Se avesse bisogno di aiuto urgente mentre è in casa da sola, cosa farebbe?
```

Neutral form for Q17 is recommended over «tranquilla e sicura», because it needs no per-file branching and will not break again if the file is reused. For Q20, «da sola» must be per-file (the twelve women above; «da solo» is already correct for the twelve men).

Leave alone: «restare bloccato» inside the shared Q40 block. It belongs to a participant answer, not to the interviewer, and correcting it would erase the evidence in `01-S1`. That asymmetry is deliberate.

## Order and consequence

1. S11 (text) — safe to apply to all 23 PDFs; affects the interviewer's line only.
2. S9 (metadata) — one line per file.
3. S10 — nothing.

None of the three changes any analysis result. S11 matters because a reader who sees a feminine name over a masculine question has to work out whether the transcript was edited; after the patch the question reads as written for the person in front of the interviewer.
