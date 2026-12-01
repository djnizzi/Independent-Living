# Caregiver set — C1 to C5

Source: `Interviste/Caregiver/Interviste_Caregiver_Simulate.docx` (25 interviews, CG-01…CG-25, questions D1–D18 plus four scenarios).

## C1 — the file declares itself synthetic (H, and it governs everything else)

Line 3 of the document, before any interview:

> «ATTENZIONE: interviste simulate. Nomi, storie e risposte sono sintetici, generati per una demo. Non sono dati di persone reali e non vanno presentati come evidenza di ricerca.»

There is no repair that makes this compatible with treating the set as field evidence, and none should be attempted. The declaration is correct and stays.

What the repair can do is make the declaration impossible to lose:

```diff
 25 interviste ai caregiver
 Smart home e vita connessa per persone over 70: autonomia senza sensazione di controllo
 ATTENZIONE: interviste simulate. […]
+STATO: simulato · non evidenza di ricerca · uso ammesso: generazione di ipotesi e di domande
+FONTE: sintetica, dichiarata dall'autore del file · nessun partecipante reale
```

and, in every deliverable that draws on it, the label the agent already uses: `Simulato – da validare`.

Note the asymmetry the agent spotted: the over-70 PDFs contain no such declaration, and the caregiver file — the one that declares itself — is also the one with varied voices and no repeated verbatims. Whatever produced the two sets, it was not the same process, and the set that is honest about its origin is the one whose text behaves like individual interviews.

## C2 — coverage labels contradict the interviews

Three rows where the coverage table says one thing and the interview text says another.

| File | Coverage table | Text | Reading |
|---|---|---|---|
| CG-23 | «Unica» (single caregiver) | D6: «Nessuno. Mio nipote… abita a Milano e viene a Natale. Una volta al mese passa un'assistente del Comune… Il resto è mio.» | Both statements are true under different definitions: one *primary* caregiver, several *occasional* actors |
| CG-24 | «Condivisa» | D6: «Mio marito, che però è assente di fatto. L'infermiera che viene due volte a settimana. Una nipote di Mario che telefona. **Non c'è coordinamento, c'è un'abitudine.**» | "Shared" counts people, the answer counts coordination — and says there is none |
| CG-25 | «Unico» | D6: «Nessuno oltre a me. La vicina, Elda, ha le chiavi di casa. Una dottoressa di base molto presente.» | Same as CG-23: one primary, others with real access |

The defect is in the label, not the interview. Patch, class **S** — a legend defining the column, which is cheaper and more honest than re-scoring three rows:

```diff
 Quadro di copertura
+Legenda "Rete di supporto": UNICA/UNICO = un solo caregiver principale, anche se altri
+intervengono occasionalmente · CONDIVISA = due o più persone con ruoli ricorrenti.
+La colonna non misura il coordinamento: quello è descritto in D6/D7.
```

With that legend, all three rows are consistent and CG-24's "no coordination" becomes a finding rather than a contradiction — and a useful one, since it is the only interview in either set that says plainly that care is shared but uncoordinated.

## C3 — names reused across datasets (L)

- **Mirella** is CG-07 and also O21 in the over-70 set. Confirmed in both files, and the collision is worse than a shared first name: CG-07's Mirella is a 62-year-old caregiver for her mother Wanda; O21's Mirella is an 82-year-old participant caring for a husband. Two people, same name, opposite roles.
- The agent reports Pina, Cosimo, Bruna and Bruno recurring across CG-13…CG-16. Not re-checked here.

Patch, class **S**, in the caregiver file only (the over-70 PDFs are separate documents and renaming there would break the segmentation matrix):

```diff
+[NOMI RIUTILIZZATI — nessuna relazione con i partecipanti omonimi dell'insieme over 70]
```

Do **not** invent new names. Re-identification by code (`CG-07`, `O21`) is available and truthful; a new invented name adds a second fiction on top of the first.

## C4 — CG-17 asked for anonymity (L, with a rule attached)

From the interviewer's note in CG-17:

> «Tono cauto; richiesto più volte che l'intervista restasse anonima.»

The file is already pseudonymised (Oksana), but the combination of details is identifying: professional live-in carer, 40–65, the fall and femur fracture of the person she assists, the son who hired her through an acquaintance, the camera in the living room. That is enough to identify her within a small local network.

Rule, no text change: nothing from CG-17 goes into a deliverable in a form that includes the household, the city, or the hiring route. Where CG-17 is cited, cite the theme (fear of being blamed; «Se succede qualcosa, è sempre colpa della badante») and never the situation. Since the interview is declared synthetic, the anonymity request is itself part of the fiction — but the rule costs nothing and protects the file if the caregiver interviews are ever replaced with real ones.

## C5 — the two sets were produced differently (L, but analytically important)

Observed: the caregiver interviews have varied registers, dialect colouring, interruptions, contradictions and no repeated verbatim; the over-70 PDFs have three questions with two stock answers each and no follow-ups.

Consequence, and it is the one line that matters for the synthesis: the caregiver themes are **more internally credible** and **less evidentially usable**, because the file says they are invented. The over-70 themes are the reverse: presented as real, structurally templated.

## Handling for the agent (no change needed, restated)

- Caregiver findings: cross-check hypotheses only, labelled `simulato`, never counted as research evidence.
- Never merge caregiver counts with over-70 counts, in either direction.
- Keep the C1 disclaimer attached to any extract, in any format, including slides.
