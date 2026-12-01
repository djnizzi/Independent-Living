# S2 — Q26 is a fragment of the Q23 answer

**Verdict: confirmed in 23/23 files, with a different mechanism than "copied from the end of Q23".** Q26 is not a copy of Q23's ending: it is a continuation written in reported speech, with its subject and antecedent left in Q23. The question it is supposed to answer — *how should relatives behave when they want to make sure you are well* — is answered in only a handful of files.

## 1. The mechanism

Q26 answers open with a connector or a pronoun whose referent is in Q23 and never restated. The verb is third-person singular about the relative, not first-person about the participant: «Apprezzo quando **mi offre** un passaggio» (O03), «**Le dico** spesso che deve pensare anche alla sua famiglia» (O12), «**Gli voglio** bene, ma quando **cambia** una cosa in casa senza dirmelo…» (O14). This is the shape of an interviewer's note taken *after* the Q23 answer, not of an answer given to a new question.

## 2. Files where Q26 has no antecedent in its own text

| File | Q26 as it appears | Missing referent |
|---|---|---|
| O03 | «Apprezzo quando mi offre un passaggio, meno quando mi dice di cambiare casa.» | who offers / who says |
| O05 | «A volte è bello, altre volte fanno tutto troppo in fretta e non capisco che cosa hanno cambiato.» | "è bello" — what; "fanno" — who |
| O06 | «Il rapporto è reciproco, cosa che considero importante.» | which relationship |
| O10 | «Non ha accesso ai miei dispositivi, per scelta.» | who |
| O12 | «Le dico spesso che deve pensare anche alla sua famiglia.» | who |
| O13 | «A volte la condivido, altre volte no: dipende dal percorso.» | "la" — what is shared |
| O14 | «Gli voglio bene, ma quando cambia una cosa in casa senza dirmelo mi arrabbio: poi non so più usarla.» | who |
| O16 | «È gentile, ma se rispondo "sono stanca" telefona subito a mio marito.» | who |
| O17 | «Non vogliamo dargli un lavoro in più con allarmi continui.» | who |
| O18 | «Le dico sempre: aiutami quando te lo chiedo, non prima.» | who |
| O19 | «Apprezzo la buona intenzione, ma non voglio che cambi i comandi senza avvisare.» | who |
| O20 | «Ci vediamo quando ci va, e così funziona.» | who |
| O21 | «Non voglio che ogni difficoltà pratica diventi un rapporto da mandare alla famiglia.» | which difficulty |
| O22 | «A volte insiste perché venda la casa; per me significherebbe lasciare anche i cani e le abitudini.» | who |
| O24 | «Non vorrei che il sistema ne inventasse uno perché abbiamo quasi ottant'anni.» | "ne" / "uno" — what |
| O25 | «A volte dimentica di dirmi che arriva qualcuno, e io mi sento presa alla sprovvista.» | who |

Files not listed (O04, O07, O08, O09, O11, O15, O23) open with a subject, but the answer still describes the relationship rather than the requested behaviour:

- O04 «Non ci controlla; spesso sono io che le chiedo consigli sulle applicazioni.»
- O07 «Ci sentiamo due o tre volte la settimana; non mi piacerebbe che pensassero di sapere tutto di noi da una macchina.»
- O09 «È bravo con i dispositivi ma spesso parla più veloce di quanto io riesca a seguire.»
- O15 «Alcuni parenti danno per scontato che serva una persona più giovane a decidere per noi, cosa che non condividiamo.»

## 3. Proposed patch

Class **T** + **S**. No rewriting, no invented antecedent — the missing subject stays missing, and the file records that it is missing.

```diff
 Q26 — Come preferisce che i familiari si comportino quando vogliono assicurarsi
 che lei stia bene?
 Teresa: «Apprezzo quando mi offre un passaggio, meno quando mi dice di cambiare casa.»
+[CONTINUA DA Q23 · risposta a Q26 non autonoma] · [NON RISPOSTA]
```

For the seven files that do answer the question content (O04, O07, O08, O09, O11, O15, O23), the tag is shorter:

```diff
+[RISPOSTA A Q26, senza soggetto esplicito]
```

## 4. Consequence for the analysis

Q26 must not be read as evidence about caregiver behaviour: it is a continuation of Q23 (relationship with the relative). Where a synthesis needs a statement on *how relatives should check in*, the usable material is Q26 in O01 and O02 only, which have their own wording and no fragment:

- O01 «Una telefonata fa piacere. Però non vorrei che diventasse un controllo. Mia figlia qualche volta mi scrive e se non rispondo dopo mezz'ora mi richiama. Magari sono semplicemente fuori o ho lasciato il telefono nella borsa.»
- O02 «Mia figlia mi telefona quasi tutte le mattine. A me fa piacere. Se non rispondo richiama più tardi, perché sa che magari sono fuori.»

That is a two-person basis, from the non-standard protocol, and should be labelled as such rather than generalised.

## 5. Open

Whether the original interview forms have the Q23 answer written next to Q26 — i.e. whether the fragment was produced by the form's layout. Only the form (or the person who filled it) can say. The patch does not depend on the answer: it records the dependency either way.
