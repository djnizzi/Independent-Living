# S1 — Identical verbatim answers (Q40, Q43, Q45)

**Verdict: confirmed, and worse than described.** It is not one repeated sentence: Q40, Q43 and Q45 each have two large variant blocks, and the blocks do not co-vary across participants. That rules out "a persona answering consistently" and points to per-question variant pools.

## 1. What is in the files

Counted over the 23 participants who have these questions (O03–O25; O01 and O02 use the longer protocol and are unique — see `08-S9-S10-S11-formato.md`).

### Q40 — what would make you trust a device that takes small decisions

| Variant | n | Participants | Text |
|---|---|---|---|
| A | 18 | 03,04,05,07,08,09,11,12,14,15,16,17,19,20,21,22,23,25 | «Dovrebbe essere chiaro cosa sta facendo e dovrebbe esistere un modo semplice per fermarlo o utilizzarlo a mano. Se qualcosa si guasta, non voglio restare bloccato.» |
| B | 5 | 06,10,13,18,24 | «Per fidarmi vorrei poter verificare le azioni, cambiare le impostazioni e tornare sempre al comando manuale. Non mi basterebbe una promessa di comodità.» |

### Q43 — devices that detect what happens at home

| Variant | n | Participants | Text |
|---|---|---|---|
| A | 14 | 04,05,06,08,10,12,13,15,16,18,21,22,23,24 | «Mi interesserebbe sapere esattamente quale informazione viene rilevata e per quale motivo. Non vorrei un resoconto continuo della mia giornata.» |
| B | 9 | 03,07,09,11,14,17,19,20,25 | «La presenza di telecamere o microfoni in casa mi darebbe fastidio. Preferirei dispositivi che rilevino soltanto un problema preciso.» |

### Q45 — when a system may alert a relative unasked

| Variant | n | Participants | Text |
|---|---|---|---|
| A | 12 | 03,04,05,07,10,12,14,16,18,19,22,23 | «Per un pericolo reale, come un incendio o un problema urgente, accetterei un avviso. Non per il semplice fatto di cambiare orario o abitudine.» |
| B | 11 | 06,08,09,11,13,15,17,20,21,24,25 | «Se non potessi chiedere aiuto in una situazione grave, allora sì. Altrimenti vorrei essere io a scegliere se e quando avvisare qualcuno.» |

The original note counted variant A of Q40 as 18/25 and the B wording as appearing in five files. Both figures hold. Note the denominator: 18/23, not 18/25.

## 2. The three questions do not agree per person

If one persona had answered all three, the memberships would nest. They do not:

| Participant | Q40 | Q43 | Q45 |
|---|---|---|---|
| O06 | B | A | B |
| O09 | A | B | B |
| O10 | B | A | A |
| O13 | B | A | B |
| O18 | B | A | A |
| O24 | B | A | B |
| O25 | A | B | B |

Four distinct combinations, with the Q40-B group (06,10,13,18,24) splitting three ways on Q43 and two ways on Q45. Twenty-three people do not land on four combinations of three interchangeable paragraphs; per-question variant pools do.

## 3. Why this is not a transcription artefact

Two documentary facts settle it, and both are checkable in the PDFs:

1. **The shared block was never adapted to the speaker.** Variant A of Q40 ends «non voglio restare bloccato» — masculine — in the mouths of the ten women who carry it: O03 Teresa, O05 Fatima, O07 Rosa, O09 Anna Maria, O11 Elisa, O15 Giulia, O16 Nadia, O21 Mirella, O23 Claudia, O25 Olimpia. A block that passed through a person dictating or transcribing it would have been adapted at least once.
2. **O01 and O02 have unique answers and correct agreement.** In O01 the same question is put to a woman as «Quanto si sente tranquilla e sicura…» and answered in her own voice. The template behaviour begins exactly where the 24-question protocol begins (Q40 with 18 duplicates) and is absent from the longer protocol used for the first two files.

Consequence for this repair: **I am not gender-correcting variant A.** Changing «bloccato» to «bloccata» per speaker would remove the clearest trace of where the text came from in order to make it read like twenty-three separate people. That is the one edit this dossier refuses.

## 4. Proposed patch

Class **T** (status) + **S** (structural pointer). Text unchanged. Insert one line after the answer in each of the 23 files:

```diff
 Q40 — Cosa dovrebbe succedere perché si fidasse di un dispositivo che prende
 piccole decisioni relative alla casa?
 Teresa: «Dovrebbe essere chiaro cosa sta facendo e dovrebbe esistere un modo
 semplice per fermarlo o utilizzarlo a mano. Se qualcosa si guasta, non voglio
 restare bloccato.»
+[BLOCCO CONDIVISO Q40-A — 18/23 · 06/10/13/18/24 hanno la variante B]
```

Same pattern for Q43 (`Q43-A` / `Q43-B`) and Q45 (`Q45-A` / `Q45-B`), with the memberships in the tables above.

Analysis rule that must accompany the patch, and that the agent already applies: **count each variant once, not once per participant.** With the tag in place, an automatic count can enforce it; without it, the count silently measures the template.

## 5. What this repair does not fix

The sentences stay identical, so any reader can still see the repetition — that is the point. What changes is that the repetition is *declared* instead of being averaged into "18 of 23 interviewees want a manual override". The correct sentence after the patch is: *"two stock answers cover this question; both express a manual-override preference; neither can be attributed to an individual participant."*

Whether the 23 participants exist, and whether anyone read these answers aloud in a room, cannot be decided from the files and is not decided here.
