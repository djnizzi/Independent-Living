# Changelog

## v0.2.0 — 2026-11-24

- **Cosa:** aggiunto `challenge-benchmark.md` (regole del contest, 5 fasi, deliverable, criteri, case study GUESS, BeRebel, Kiko) e sezione "Challenge e benchmark" nell'agente; l'agente legge il nuovo file, rispetta il divieto di dati reali in strumenti di terzi e confronta le metriche con la baseline prima/dopo.
- **Perché:** allineare l'agente ai criteri di valutazione (impatto misurato, spendibilità, capacità critica) e al livello di riferimento dei case study.
- **Problema osservato:** l'agente non conosceva il contesto del contest né il livello di riferimento.
- **Evidenza dal test:** ciclo 2 su 25 interviste over 70 e 1 DOCX caregiver simulato (2026-11/12). Prodotti: 6 deliverable di sintesi + personas, journey, storie (`outputs\`); 296 citazioni letterali; insight I04–I40; 4 correzioni di confidenza dopo le riparazioni (es. N12 Alta→Media). Criteri `Team3.pdf`: insight tracciabili alla fonte = sì (colonna Qualità); revisioni umane = non misurate; tempo protocollo→sintesi = non misurato (`metrics\log.md` vuoto). Limiti: provenienza dei dati non risolta (B01–B02), caregiver solo simulati, benchmark GUESS/BeRebel/Kiko non confrontabile senza metriche proprie. Da compilare dal designer: tempi e baseline manuale.

## v0.1.0 — 2026-11-23

- **Cosa:** introdotti versione e data dell'agente, registro delle metriche e baseline manuale.
- **Perché:** rendere confrontabili i cicli e tracciabili le modifiche.
- **Problema osservato:** mancava un registro dedicato per tempi e revisioni.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** modalità di risposta completa e breve, dichiarata in apertura.
- **Perché:** proporzionare la risposta al compito.
- **Problema osservato:** sei sezioni fisse anche per domande piccole possono aumentare le revisioni.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** estratti letterali brevi accanto ai riferimenti e trattamento esplicito delle fonti senza righe.
- **Perché:** consentire il controllo delle citazioni senza confondere estratto e parafrasi.
- **Problema osservato:** il divieto di inventare righe era solo dichiarativo.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** massimo cinque ipotesi prioritarie, con possibili evidenze di smentita e candidati separati.
- **Perché:** concentrare la revisione sulle ipotesi più supportate e falsificabili.
- **Problema osservato:** un numero non limitato di insight può aumentare le revisioni.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** campo di allineamento e documentazione delle tensioni con due citazioni.
- **Perché:** mantenere visibili prospettive diverse senza risolverle automaticamente.
- **Problema osservato:** lo schema precedente non rendeva esplicite le contraddizioni.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** checklist preventiva per le azioni nei journey e nelle user stories.
- **Perché:** valutare autonomia, consenso, reversibilità e alternative prima di proporre la soluzione.
- **Problema osservato:** il controllo era formulato prevalentemente come filtro successivo.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** checker locale delle citazioni e documentazione del formato verificabile.
- **Perché:** misurare la tracciabilità e rilevare righe o estratti non corrispondenti.
- **Problema osservato:** la correttezza dei riferimenti non era controllabile automaticamente.
- **Evidenza dal test:** da compilare dal designer.

- **Cosa:** tre fixture avversariali, aspettative dell'agente e test automatici del checker.
- **Perché:** verificare assenza di prove, tensioni, consenso e correttezza dei controlli senza dati reali.
- **Problema osservato:** mancavano casi ripetibili per rilevare errori prevedibili.
- **Evidenza dal test:** da compilare dal designer.

## v0.0.1 — 2026-11-23

- **Cosa:** contesto, memoria condivisa e Research Ops Agent iniziale.
- **Perché:** organizzare la ricerca mantenendo il designer responsabile della validazione.
- **Problema osservato:** assenza di un punto di partenza condiviso e di una memoria di ricerca.
- **Evidenza dal test:** da compilare dal designer.
