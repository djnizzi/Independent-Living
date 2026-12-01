# Challenge e benchmark — Independent Living

Fonti: `Challenge.pdf` (regole del contest) e tre case study (`GUESS - Best Use of AI.pdf`, `BeRebel - Best Use of AI.pdf`, `Kiko - Milano2025.pdf`). Sintesi di riferimento; non sostituisce `context.md` né `research-memory.md`.

## AI-Augmented Design Challenge

- Sei team, sei brief. Presentazione al **Monthly di dicembre**. Il nostro è il Team 03, Independent Living.
- Obiettivo: costruire un **asset agentico riutilizzabile e misurabile**, vendibile a clienti e all'azienda.
- Ogni team integra l'AI in **tutte e 5 le fasi** e costruisce almeno **un agente riutilizzabile**:
  1. Discovery e analisi del problema
  2. Ideazione e design della soluzione
  3. Produzione
  4. Review e validazione
  5. Documentazione e storytelling
- Strumenti aziendali: GitHub Copilot, Copilot, Eng Code (ex Inlay), Figma Agent, Figma Make. Strumenti di terzi ammessi, anche in trial. L'asset finale deve **innestarsi su uno strumento aziendale**.
- **Nessun dato reale di clienti in strumenti di terzi.**
- Principio: l'output dell'AI è un punto di partenza da rivedere, correggere e integrare; conta la capacità critica di chi la governa.
- Deliverable: presentazione in 4 parti, con taglio "ecco cosa possiamo offrire ai clienti", non "guarda cosa abbiamo fatto con l'AI":
  1. Sintesi del problema
  2. Processo di design
  3. Concept di soluzione
  4. Asset agentico e AI Playbook

### Criteri di valutazione

1. Qualità della soluzione (valore utente e business)
2. Valore dell'asset agentico (funzionante, riutilizzabile, oltre la baseline)
3. Impatto misurato (prima/dopo quantitativo su tempo, qualità, costo)
4. Qualità dell'output (capacità critica sull'output AI)
5. Gestione dell'imprevisto
6. Spendibilità: ai clienti (lo proporrei domani a un cliente tipico?), all'azienda (si innesta su GitHub Copilot, Eng Code o Figma?), al team (si inserisce nel nostro workflow?)

Sotto la sufficienza: mockup più curati o task noti fatti più in fretta con un LLM sono solo baseline.

## Case study di benchmark

Filo comune: un problema reale, un flusso replicabile, un risultato misurato con un numero di business.

| Caso | Problema | Asset/flusso AI | Risultato misurato |
|---|---|---|---|
| **GUESS** (Best Use of AI) | Ogni indagine su un calo di KPI costava 2–4 h; copertura selettiva; reazione tardiva | Claude collegato a ContentSquare via MCP; agente che monitora KPI, genera report giornalieri, allerta con root cause e crea ticket Jira con link alle sessioni | Diagnosi da 2–4 h a <5 min (~95% più veloce); flusso autonomo dall'anomalia a Jira |
| **BeRebel** (Best Use of AI) | Comunicazione assicurativa intercambiabile, basso ricordo di marca | Workflow AI end-to-end: concept e script (ChatGPT), visual (Midjourney), video e voce (KlingAI, ElevenLabs); 20 contenuti | −38% costo per polizza; 14,9M+ impression, 10,5M+ utenti raggiunti, 465K preventivi |
| **Kiko** (Digital Experience Innovation) | Esperienza uguale per tutti, ricerca rigida, poco cross/up-selling, molto lavoro manuale | Search, listing, recommend e personalizzazione (4 pilastri) | CR +12% anno su anno; +16% H2 2025 vs H2 2024; raccomandazioni +76% CR vs tutti gli utenti |

Nota: queste cifre sono dei case study esterni, non nostre. Non vanno presentate come risultati di Independent Living né usate come stime di miglioramento. Le nostre cifre vengono solo da `metrics/log.md`.

## Cosa significa per il nostro agente

- Il Research Ops Agent è l'asset agentico; deve coprire le fasi 1 e 4, con contributi alle fasi 2 e 5, ed essere esplicito su ciò che non copre.
- Va misurato prima/dopo (tempo, qualità, costo) rispetto alla baseline manuale compilata dal designer.
- Deve essere spendibile: usabile da altri team o clienti con altri contesti, e innestato su GitHub Copilot.
- Serve un AI Playbook: cosa delega all'AI, dove la revisione umana è obbligatoria e cosa è stato corretto.
- Il rischio dati: le interviste reali non vanno inserite in strumenti di terzi; usare solo dati sintetici o de-identificati.
