# Research Protocol – Independent Living (Ciclo 3, proposta)

Piano di ricerca, obiettivi e tracce delle interviste, aggiornabile nel tempo. **Proposta del Research Ops Agent**: il designer la rivede prima dell'uso.

- Versione: 0.1 (bozza) – 2026-11-27
- Deriva da: `research-backlog.md`, `needs-map.md`, `insight-report.md`.
- Brief: autonomia senza sensazione di controllo per persone over 70 e per chi le assiste (`context.md`).

## 1. Obiettivi

1. Verificare le ipotesi di priorità P1 del backlog (H01, H02, H03, H09) con **caregiver reali** e con **coppie appaiate** (anziano–caregiver).
2. Sciogliere le tensioni T1 (destinatari degli avvisi) e T2 (soglia di avviso).
3. Confermare o smentire i candidati con 1–2 fonti (I26, I31–I33, I38–I40).
4. Raccogliere i dati in modo da permettere citazioni verificabili.

## 2. Campione

| Gruppo | N minimo | Criteri |
|---|---|---|
| Over 70 con un caregiver coinvolto | 6–8 (coppie) | Mix di competenza digitale, abitazione e contesto (urbano/rurale) |
| Caregiver delle stesse persone | 6–8 | Mix di relazione (figlio/a, coniuge, nipote, altri) e prossimità |
| Caregiver professionali | 3–4 | Badante, OSS, infermiere |
| Over 70 senza caregiver | 3–4 | Per I23, I38, I40 |

Reclutamento e liberatorie: consenso informato scritto, possibilità di anonimato, nessun dato clinico non necessario; non si fanno diagnosi o raccomandazioni cliniche.

## 3. Metodi

| Metodo | Scopo | Durata |
|---|---|---|
| Intervista semi-strutturata (traccia §4) | Esplorare esperienze e bisogni | 45–60 min |
| Reazione a scenari (§5) | Misurare accettazione di soluzioni | incluso |
| Card sorting «chi riceve cosa» | Sciogliere T1 | 10–15 min |
| Mappa della casa con punti di rischio | H04 | 10 min |
| Prototipo a bassa fedeltà: pulsante fisico vs voce locale | H05 | 15 min |

## 4. Traccia dell'intervista

La traccia Over 70 attuale ha fino a 54 domande (Qxx); i temi seguenti sono desunti dalle risposte e **vanno confrontati con la traccia originale**.

| Tema | Domande indicative (Qxx) | Ipotesi collegate |
|---|---|---|
| Definizione di autonomia | Q04 | I07, I15 |
| Episodi recenti e incidenti non riferiti | Q09, Q18 | I08, I11 |
| Raggiungibilità del telefono | Q20 | I09, I34 |
| Decisioni dei familiari | Q23 | I37, I11 |
| Notifiche e canali | Q13 | I12, I36 |
| Abitudini e routine | Q32, Q37 | I19, I22 |
| Fiducia nell'automazione | Q39–Q40 | I05, I38 |
| Condivisione e soglie | Q42–Q45 | I04, I06, I20 |
| Chiusura: cosa aggiungere | Q50 | trasversale |

Traccia caregiver (D1–D18): ruolo e storia (D1–D2), carico (D3–D5), coordinamento (D6–D7), monitoraggio e preoccupazioni (D8–D10), strumenti (D11–D13), dilemma sicurezza/libertà (D14–D15), chiusura (D16–D18).

**Domande da aggiungere** (dal backlog): quali eventi giustificano un avviso notturno e chi decide la soglia; chi installa e gestisce la tecnologia; chi vede cosa nelle impostazioni; come si è negoziato il rapporto di fiducia; cosa succede quando il caregiver non può esserci.

## 5. Scenari di reazione

Riutilizzare i quattro scenari già in uso (luci notturne; avviso solo se anomalo; assistente vocale; app di attività) e aggiungere: (5) pulsante fisico; (6) patto di condivisione; (7) registro delle azioni del sistema. Per ciascuno chiedere: cosa farebbe, chi lo deciderebbe, come lo spegnerebbe.

## 6. Qualità dei dati (lezioni dal ciclo 2)

- Trascritti integrali, non riassunti, con **numeri di riga stabili**.
- Domande e risposte in coppie univoche; vietato copiare risposte da altri partecipanti.
- Registrare audio con consenso; conservare la trascrizione originale e la versione pulita.
- Raccogliere la matrice di segmentazione per tutti i partecipanti, compresi i primi.
- Ogni intervista ha un solo protocollo; le varianti sono documentate.
- Etichettare sempre l'origine: `Reale` o `Simulato`.

## 7. Analisi e aggiornamento

1. Il Research Ops Agent trascrive le citazioni in `evidence-repository.md` con `[ID – profilo – Qxx]`.
2. Aggiorna insight, needs map e opportunity map; propone i cambi di stato (`Candidato → Ipotesi`); solo il designer valida.
3. Ricalcola conteggi e confidenza contando una voce per risposta identica.
4. Aggiorna `research-memory.md` con revisione del designer; registra solo misure reali in `metrics/log.md`.

## 8. Criteri di successo del ciclo

- Almeno 3 coppie reali con T1 e T2 discusse.
- Nessun insight promosso senza almeno 3 voci indipendenti.
- Tutte le citazioni riconducibili a una riga del trascritto.

## 9. Rischi

| Rischio | Mitigazione |
|---|---|
| Dati sintetici o duplicati | Verifica dei fornitori (B01–B02); controllo dei blocchi condivisi |
| Pressione implicita sul partecipante anziano | Intervista separata per anziano e caregiver; consenso esplicito alla condivisione |
| Dati personali nei trascritti | Pseudonimizzazione; accesso limitato |
