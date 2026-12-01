# User Journey – Independent Living (Ciclo 2)

Percorso della relazione persona anziana – caregiver, costruito dagli insight Over 70 (batch 1–5). Le emozioni sono **inferite** dalle citazioni, non dichiarate in forma di scala; il lato caregiver è simulato e provvisorio. È un'ipotesi di design, non un resoconto validato.

Prima di ogni opportunità si applica la checklist dell'agente (Chi decide / Cosa vede il caregiver / Reversibile e spiegabile / Alternativa meno intrusiva). Il dettaglio è in `opportunity-map.md`; qui si indica l'esito.

Personas di riferimento: P01–P04, C04–C05 (`personas.md`).

## Journey: «Una giornata e un imprevisto»

| # | Momento | Persona anziana: azioni ed emozioni (inferite) | Caregiver (simulato) | Evidenze | Opportunità | Esito checklist |
|---|---|---|---|---|---|---|
| 1 | **Mattina, routine** | Si muove a casa, usa luci e dispositivi che conosce; vuole che nulla sia cambiato. Emozione: calma, abitudine. | Non coinvolto; nessun resoconto continuo. | I04, I19, I28 | OP09 Nessuna modifica senza annuncio | Valida |
| 2 | **Giorno, casa e uscite** | Controlla lo stato di gas, forno, frigorifero, finestre; esce e ha il telefono non sempre con sé. Emozione: attenzione, a volte ansia per un guasto. | Non coinvolto. | I08, I21, I29 | OP02 Riepilogo «tutto a posto» a richiesta; OP03 Sensori di guasto | Valida |
| 3 | **Momento a rischio (doccia, orto, ricarica)** | Il telefono è in un'altra stanza; non può chiamare. Emozione: vulnerabilità, timore di non essere sentita/o. | Ignaro; vorrebbe saperlo solo se serve. | I09, I34, I31 | OP06 Pulsante fisico; OP07 Assistente vocale locale | Valida / Valida con gap |
| 4 | **Sera, solitudine e rete** | Chiama vicini o amici; accetta aiuto umano più volentieri che messaggi. Emozione: bisogno di compagnia, orgoglio. | Preoccupato se non risponde; rischio di chiamate insistenti (T3). | I17, I23, I11 | OP10 Contatti umani scelti | Valida con gap (consenso dei terzi) |
| 5 | **Notte, alzarsi al buio** | Va in bagno; teme di cadere, rifiuta camere e wearable. Emozione: timore, voglia di non disturbare. | Dorme; vorrebbe essere svegliato solo se serve (T2). | I16, I06, I14 | OP01 Luce soffusa sul percorso; OP05 Avviso gradato | Valida / Valida con gap (T2) |
| 6 | **Imprevisto (caduta, malore)** | Non riesce ad alzarsi. Emozione: paura. Vuole essere chiesto prima («serve aiuto?») e poi avvisare chi ha scelto. | Riceve l'avviso e risponde; non deve essere l'unico destinatario (T1). | I04, I14, I20, I27 | OP05 Avviso gradato; OP04 Patto di condivisione | Valida con gap (T1, T2) |
| 7 | **Dopo l'evento** | Può sentirsi ridotta/o a «persona fragile»; vuole essere consultata/o, non solo informata/o. Emozione: irritazione, perdita di controllo. | Può esagerare con proposte (vendere casa, device); «propone, non decide». | I37, I15, I40 | OP08 Registro azioni e modalità manuale; OP04 Patto | Valida / Valida con gap |
| 8 | **Aggiornamento o novità** | Un aggiornamento cambia routine o impostazioni. Emozione: smarrimento, sfiducia. | Può modificare le impostazioni da remoto (OP-X5, scartata). | I19, I28, I10 | OP09 Annuncio e ripristino | Valida |

## Punti di svolta
- **Momenti 3 e 6:** il telefono non è a portata; la chiamata d'aiuto non deve dipendere da esso.
- **Momento 5:** l'avviso notturno è il punto in cui T1 (chi) e T2 (quando) si scontrano.
- **Momento 7:** l'ordine «prima la persona, poi gli altri» è la regola comune.

## Idee scartate in questo percorso
OP-X1 (app attività senza consenso), OP-X2 (telecamere/microfoni sempre attivi), OP-X3 (inattività anomala automatica), OP-X4 (GPS imposto), OP-X5 (accesso del caregiver senza visibilità): motivi in `opportunity-map.md` §2.

## Gap
- Nessun caregiver reale: la colonna caregiver è una proiezione.
- Le emozioni non sono misurate: da raccogliere con domande dirette nel prossimo ciclo (`research-protocol.md`).
- Nessuna fonte per l'ora e la frequenza degli eventi: non si afferma che gli eventi 3, 5 e 6 siano frequenti.
- Riparazioni dei trascritti (2026-12-01): le situazioni d'uso (Q50) sono dichiarate in ~4 file su 25 e gli episodi (Q18) in 12; i momenti 3, 5 e 6 poggiano su Q17+Q18 in coppia e su O01/O02, più che su un campione ampio. I momenti 1 e 8 (OP09) poggiano su N12, ora Media (ri-valutazione 2026-12-01). Le riparazioni non risolvono la provenienza dei dati.
