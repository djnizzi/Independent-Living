# Opportunity Map – Independent Living (Ciclo 2)

Possibili opportunità e direzioni progettuali derivate dalla Needs Map. Sono **ipotesi di design**, non soluzioni validate.

Ogni opportunità passa la checklist del Research Ops Agent prima di essere proposta:
1. **Chi decide?** La persona anziana mantiene la decisione.
2. **Cosa vede il caregiver e chi ha abilitato la condivisione?** (`n.a.` se non c'è condivisione).
3. **È reversibile e spiegabile?**
4. **Esiste un'alternativa meno intrusiva?** (valutata esplicitamente).

Esito: `Valida`, `Valida con gap` (informazione mancante, da esplicitare) o `Scartata` (condizione non soddisfatta).

## 1. Opportunità proposte

| ID | Opportunità | Bisogni | Chi decide | Cosa vede il caregiver | Reversibile / spiegabile | Alternativa meno intrusiva | Esito |
|---|---|---|---|---|---|---|---|
| OP01 | Luce soffusa automatica su percorso letto–bagno e scale, con interruttore manuale sempre attivo | N06, N13 | La persona (attivazione, orari) | n.a. | Sì: spegnimento manuale; nessun dato personale registrato | È già la soluzione meno intrusiva (nessun sensore indossato, nessun avviso) | **Valida** |
| OP02 | Riepilogo «tutto a posto in casa» a richiesta o per eventi (gas, forno, porta, frigorifero, blackout) rivolto alla persona | N09, N10 | La persona | n.a. | Sì; il messaggio spiega la causa | Nessun avviso automatico: solo risposta a richiesta | **Valida** |
| OP03 | Sensori di guasto della casa (acqua, gelo, fumo, frigorifero) con segnale chiaro, non solo app | N09, N11, N13 | La persona | n.a. salvo scelta esplicita | Sì; segnale spiegato | Segnale luminoso/sonoro locale senza cloud | **Valida** (sensori locali) |
| OP04 | **Patto di condivisione:** una schermata semplice dove la persona decide cosa, quando, a chi, per quanto, con revoca immediata | N01, N04, N21 | La persona | Solo ciò che il patto abilita | Sì: revoca in un passaggio; elenco di cosa è condiviso | Nessuna condivisione (valore predefinito) | **Valida con gap**: soglie e destinatari non definiti (T1, T2) |
| OP05 | Avviso gradato solo su eventi anomali: prima alla persona, poi ai destinatari concordati | N01, N04, N14 | La persona (soglie) | Evento anomalo, mai l'attività quotidiana | Sì; avviso spiega il motivo | Chiamata alla persona prima dell'avviso al caregiver | **Valida con gap**: la soglia notturna è in tensione (T2); nessun caregiver reale |
| OP06 | Pulsante fisico di aiuto raggiungibile in bagno e camera, senza uso involontario | N07 | La persona | Chiamata solo ai contatti scelti | Sì; prova e disattivazione semplici | Rete di vicinato/servizio umano (OP10) | **Valida** (versione fisica) |
| OP07 | Assistente vocale locale, a bassa voce, attivato dalla persona | N07, N03 | La persona | n.a. | Sì se locale e con indicatore di ascolto | Pulsante fisico (OP06) | **Valida con gap**: voce mista tra le fonti; l'«ascolto continuo» contrasta con I06 |
| OP08 | Registro delle azioni del sistema («perché l'ha fatto?») e modalità manuale con un gesto | N02, N12 | La persona | Il caregiver vede il registro solo se abilitato | Sì | Interfaccia senza automazioni | **Valida** |
| OP09 | Nessuna modifica senza annuncio: novità spiegate prima, preferenze conservate, ripristino | N12, N13 | La persona | n.a. | Sì | Aggiornamenti manuali | **Valida** |
| OP10 | Elenco di contatti umani scelti dalla persona (vicini, amici, servizi) per i momenti di bisogno | N15, N05 | La persona (anche il consenso del terzo) | Terzi vedono solo l'avviso concordato | Sì | Chiamata telefonica diretta | **Valida con gap**: serve il consenso dei terzi |
| OP11 | Avvisi multicanale (luce, vibrazione, testo grande) spiegati e disattivabili | N08, N14 | La persona | n.a. | Sì | Un solo canale scelto dalla persona | **Valida** |
| OP12 | Spazio condiviso «chi fa cosa» per i caregiver | N19, N05 | La persona abilita l'accesso | Compiti e note, non dati sulla persona | Sì | Messaggi già in uso (WhatsApp) | **Valida con gap**: la persona deve poter vedere cosa viene registrato (I37); evidenza solo simulata |
| OP13 | Segnale di appoggio per il caregiver fragile o stanco (secondo contatto, piano B) | N18 | Il caregiver; la persona assistita è informata | n.a. | Sì | Rete familiare esistente | **Valida con gap**: evidenza solo simulata (CG-23, CG-24) |

## 2. Opportunità scartate

| ID | Idea | Motivo (checklist) | Fonti |
|---|---|---|---|
| OP-X1 | App «attività» che mostra ai familiari se la persona è stata attiva, senza consenso della persona | La persona non decide; non è reversibile dalla persona; alternativa meno intrusiva esistente (OP05) | I04, I06; «Mia suocera si sentirebbe sorvegliata» [CG-21 – Sc.4] |
| OP-X2 | Telecamere o microfoni sempre attivi in casa | Contrasto con I06; la persona non può spiegare né controllare cosa viene registrato | I06 (O01–O25) |
| OP-X3 | Avviso automatico di «inattività anomala» senza conferma della persona | Falsi allarmi (I14); un'attività lenta non è un'emergenza (I27) | «“inattività anomala” una domenica passata a leggere» [O24 – Franco, 79 – Q32] |
| OP-X4 | Tracker GPS o wearable imposti dal caregiver | Rifiutati e abbandonati (I31, CG-T3); la persona non ha deciso | «non sono un cane» [CG-22 – D12] |
| OP-X5 | Accesso del caregiver alle impostazioni della casa senza che la persona veda cosa viene cambiato | Contrasto con I28 e I37 | I28, I37 |

## 3. Priorità suggerite (da decidere con il designer)

| Priorità | Opportunità | Motivo |
|---|---|---|
| Alta | OP01, OP02, OP08, OP09 | Nessuna condivisione con terzi, basso costo di errore; confidenza dei bisogni Alta/Media dopo la ri-valutazione (OP01: N06 Alta, N13 Media; OP02: N10 Alta, N09 Media; OP08: N02 Alta, N12 Media; **OP09: N12 e N13 entrambe Media**) |
| Media | OP04, OP05, OP06, OP11 | Confidenza Alta/Media (N01 Alta, N04 Media, N07 Alta, N08 Media); richiedono di sciogliere T1 e T2 con caregiver reali |
| Da esplorare | OP07, OP10, OP12, OP13 | Gap aperti o evidenza solo simulata |

Nota (ri-valutazione 2026-12-01): OP09 è l'unica priorità Alta che poggia solo su bisogni di confidenza Media; resta in Alta per costo e reversibilità, ma va confermata dal designer. La provenienza dei dati resta non risolta (B01–B02): tutte le priorità sono provvisorie.

Riuso: OP01, OP02, OP08 e OP09 sono indipendenti dal cliente; OP04–OP05 e le opportunità scartate dipendono dal contesto Independent Living.
