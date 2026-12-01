# S8 — Q48 and Q50 answered with statements, not with the requested content

**Verdict: partly confirmed.** Q48 asks what to keep unchanged; Q50 asks in which situation help would be most useful. A number of answers give a design or service statement instead. But the two questions fail differently, and the count in the original note mixes them.

## 1. Q48 — answers that are not "what to keep unchanged"

| File | Q48 | What it is |
|---|---|---|
| O09 | «Vorrei che l'accessibilità fosse normale, non un'etichetta per anziani.» | Normative statement |
| O10 | «Mi interessa che questi prodotti siano interoperabili e durino anni.» | Product requirement |
| O16 | «Vorrei servizi che aiutino nei giorni difficili senza trasformare ogni variazione in una segnalazione.» | Service requirement |
| O19 | «In futuro vorrei oggetti robusti e riparabili.» | Product requirement |
| O23 | «Vorrei che si parlasse di scelta e non solo di sicurezza.» | Discourse statement |
| O24 | «Vorrei vedere prodotti progettati per persone, non fasce d'età.» | Product statement |

The other seventeen name something concrete to preserve (the neighbourhood, cooking, the garden, going out for bread, sewing, the animals). So Q48 is **usable in 17/23 files** and should not be discarded as a question — only those six answers need retagging.

## 2. Q50 — answers that name no situation

| File | Q50 | Status |
|---|---|---|
| O04 | «Non cerco una casa che faccia tutto al mio posto.» | Negation of a product, no situation |
| O05 | «La casa dovrebbe adattarsi, non escludermi dalle attività.» | Principle, no situation |
| O07 | «Per noi il luogo conta quanto la comodità.» | Value statement |
| O09 | «Lo stesso avviso visivo aiuterebbe anche quando c'è rumore.» | Refers to a device mentioned earlier ("lo stesso"), no situation of its own |
| O10 | «Una casa diventa fragile se dipende da un fornitore che sparisce.» | Risk statement |
| O11 | «Spesso le barriere stanno nei siti più che nelle persone.» | Observation |
| O12 | «Non tutto si risolve mettendo un apparecchio in salotto.» | Negation |
| O19 | «Una buona tecnologia dovrebbe restare utile anche senza mio nipote.» | Principle |
| O22 | «La sfida è essere aiutato negli imprevisti senza perdere le attività che mi piacciono.» | Framing of the problem |
| O23 | «Il fatto di avere bisogno di aiuto non annulla le preferenze.» | Principle |
| O24 | «L'età non dice quali funzioni userò.» | Principle |
| O25 | «Anche aprire una finestra può fare la differenza in una giornata.» | Example, but not a situation where help is needed |

Twelve of twenty-three, plus the nine duplicates from `04-S4-S5`. That leaves **two files** (O03, O08) where Q50 names a concrete situation, and O03's is outside the home («sono i servizi che a volte diventano complicati da raggiungere»). O01 and O02 also give situations (verifying windows/oven while out; needing help without the phone).

This is the most serious coverage finding after Q42: **the question "where would help be most useful" is answered with a situation in 4 files out of 25.**

## 3. Proposed patch

Class **T**, no text change:

```diff
 Q50 — Se potesse ricevere un aiuto concreto […]
 Luciano: «Una casa diventa fragile se dipende da un fornitore che sparisce.»
+[NON UNA SITUAZIONE — riusare come requisito di servizio, non come scenario d'uso]
```

For Q48:

```diff
+[ENUNCIATO NORMATIVO, non "cosa mantenere"] · [risposta a Q40/Q48 come requisito]
```

## 4. Consequence for the analysis

- Scenario material for journeys and opportunity mapping exists in 4–6 files, not 25. Building a journey from these answers means building it from O01, O02, O03, O08 and the two or three partial situations in O05, O16 — and saying so.
- The twelve Q50 statements are not waste: they are requirements (interoperability, local data, repairability, no single vendor, help that does not replace existing local networks). They belong in the requirements list, not in the scenario list. Filing them there is the repair.
- The mismatch is systematic enough to have a likely cause: Q50 is the second-to-last question before the closing, and in the standard protocol it follows Q48 without a transition. Where an answer is a maxim rather than an episode, the interview probably ended with a summary statement rather than a new question. That is an inference, and is labelled as one.

## 5. Note on the agent's original line

The original note lists O03, O07–O11, O19, O24 "and others" for this issue. The precise sets are the two tables above: six files for Q48, twelve for Q50. O03 is not off-topic for Q48 — «Mi piacerebbe continuare a frequentare il quartiere» answers the question; it is off-topic for Q50.
