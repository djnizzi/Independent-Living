# S7 — Q42 does not define "control of the home"

**Verdict: confirmed, with a precise count.** Q42 asks what control of one's home and habits *means*. Three answers approach a definition; twenty answer a different question, mostly about cameras, alarms and data sharing. The question is still useful — but as an attitude question, not as a definition.

## 1. The three answers that do answer Q42

| File | Text | Why it counts |
|---|---|---|
| O01 Lucia | «Che sono io a decidere. La casa deve funzionare come voglio io, non secondo quello che pensa un computer.» | Names the decision-maker and the alternative |
| O02 Giovanni | «Sapere cosa succede e poter decidere. Non voglio che la casa diventi una cosa che funziona da sola e io non capisco più niente.» | Two components: knowledge + decision |
| O24 Franco | «La condivisione deve essere granulare: destinatario, evento, durata e revoca.» | A specification of control over sharing, not of the home — partial |

## 2. The twenty that answer a privacy/alert question instead

O03 «Non voglio telecamere in casa.» · O04 «Un sistema che avverte se c'è fumo è utile.» · O05 «Se un allarme grave avvisa mia figlia, va bene.» · O06 «Accetterei sensori di sicurezza con dati conservati in casa.» · O07 «Non voglio telecamere e non voglio voci in casa quando non le chiedo.» · O08 «Una casa che avvisa i vicini perché sono uscito più tardi mi sembra una cattiva idea.» · O09 «Non vorrei microfoni sempre attivi.» · O10 «Preferisco che i dati restino locali.» · O11 «Non voglio una telecamera.» · O12 «Se c'è un vero pericolo, informino chi può aiutarmi.» · O13 «Preferisco consentire l'accesso temporaneo a un servizio quando ne ho bisogno.» · O14 «Un allarme per un incendio va bene, ma non voglio una telecamera in garage mentre lavoro.» · O15 «Non è detto che la persona da avvisare sia un figlio.» · O16 «Non voglio che il mio ritmo giornaliero sia visibile ai familiari.» · O17 «Non mi piacciono microfoni accesi sempre.» · O18 «Sono favorevole ai dispositivi discreti, non a condividere un diario dei movimenti.» · O19 «Un sistema che segnala una fuga di gas è una cosa buona.» · O20 «Non metterei telecamere in casa.» · O21 «Vorrei poter scegliere quali avvisi ricevo io e quali mio marito.» · O22 «Un avviso in caso di caduta grave potrebbe aiutare.» · O23 «Per me la privacy significa anche poter avere una conversazione senza che mia figlia sia sempre coinvolta.» · O25 «Non desidero telecamere in camera.»

Note the shape of the evidence: seventeen of the twenty-two are refusals of a specific device or a preference for an alert route. Nothing in them says what control means to the speaker. Two (O13, O21) are about *who decides on access*, which is nearer, but still not a definition.

## 3. Proposed patch

Class **T**. Text unchanged, status changed:

```diff
 Q42 — Che cosa significa per lei avere il controllo della propria casa e delle
 proprie abitudini?
 Teresa: «Non voglio telecamere in casa.»
+[RISPOSTA SU PRIVACY/DISPOSITIVI — non definizione di controllo]
```

Keep the original Q42 label in the citation (the agent's rule already requires it), so any synthesis that quotes one of these can be traced back and judged.

## 4. Consequence for the analysis

- The theme "meaning of control", which is the project's guiding question, has **three usable answers in twenty-five interviews** (O01, O02, and partly O24). Any claim about how over-70s define control rests on those three, and two of them come from the non-standard protocol. This is the single largest evidence gap in the set and should be stated in the synthesis before any interpretation of Q42.
- The twenty-two privacy answers remain valuable as *attitudes to devices and sharing*. They should be counted under that label — where they are strong, consistent across all twenty-five, and do carry a design signal (no cameras, no always-on microphones, local data, granular sharing).
- A follow-up question that would actually produce definitions is already available in the protocol work: see `outputs/research-protocol.md`. That is where the gap should be closed, with real participants — not by re-reading Q42.

## 5. Open

Whether Q42 in the original form had sub-prompts that were dropped in the PDF export. The uniform brevity (all answers are one sentence, 6–20 words) suggests the field had limited space, which would explain both the brevity and the drift to device opinions.
