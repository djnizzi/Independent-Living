# Prompt per l'agente nativo di FigJam – Independent Living

Come usarlo: apri la board FigJam, incolla **un solo prompt alla volta** (sono quattro, ognuno è autosufficiente) e attendi il risultato prima del successivo. Ogni prompt crea una propria sezione, così non si sovrappongono. Copia solo il testo dentro il blocco di codice di ciascun prompt, non i titoli di questo file.

Rispetto a `handoff-figjam.md`: niente misure in pixel né regole per un publisher via API, riga «Pain point» del journey eliminata (non esiste nelle fonti), sezione «gap» eliminata, regole comuni ripetute in ogni prompt, schede insight con 4 campi, citazioni e stati identici alle fonti. Contenuto invariato.

---

## Prompt 1 – Personas

```
Crea in FigJam una nuova sezione intitolata «1. Personas» con 6 schede persona affiancate (griglia 3 colonne x 2 righe). Ogni scheda è una colonna verticale di adesivi, dall'alto: Titolo (giallo), Profilo, Obiettivi, Bisogni, Barriere, Supporto richiesto (tutti bianchi), Fonti (grigio), Stato (azzurro), Citazione (bianco, solo se presente), Limiti (bianco, solo se presente). Ogni adesivo contiene l'etichetta del campo in grassetto seguita dal testo. Sotto la griglia aggiungi un adesivo grigio con la nota di sezione.

REGOLE (valgono sempre): copia il testo ESATTAMENTE come scritto, in italiano. Non aggiungere, non riformulare, non tradurre, non riassumere, non inventare. Mantieni invariati ID, citazioni tra caporali «…» con il riferimento tra parentesi quadre, e il testo di stato. Un adesivo = un solo campo. Non aggiungere badge o colori per distinguere l'origine delle evidenze. Se non sei sicuro di un dettaglio, lascia il testo com'è.

SCHEDA 1
Titolo: P01 – «Il tecnico che vuole verificare»
Profilo: 73–86 anni, competenza digitale alta, spesso solo o in coppia; usa già domotica o termostato smart.
Obiettivi: capire cosa fa il sistema, tenere i dati in casa, poter intervenire.
Bisogni: N02, N03, N11, N12, N04.
Barriere: aggiornamenti che cancellano le routine; avvisi senza spiegazione; app che richiedono il cloud.
Supporto richiesto: registro delle azioni, modalità manuale, condivisione granulare (destinatario, evento, durata, revoca).
Fonti: O01, O06, O10, O13, O24 · insight I05, I13, I19, I28, I38.
Stato: Proto-persona
Citazione: «destinatario, evento, durata e revoca» [O24 – Franco, 79 – Q42].
Limiti: O01 è «natura da confermare»; I38 poggia su una sola voce (O24, `Candidato`).

SCHEDA 2
Titolo: P02 – «Autonoma/o con la rete di vicinato»
Profilo: 74–89 anni, spesso solo o vedovo, zona rurale o piccola città, digitale bassa; telefono a tasti o cellulare spesso scarico.
Obiettivi: restare a casa propria, chiedere aiuto subito, contare su vicini e servizi.
Bisogni: N07, N15, N10, N06, N09.
Barriere: telefono fuori portata nei momenti di rischio; assenza di figli vicini; diffidenza verso telecamere.
Supporto richiesto: pulsante fisico, luce automatica con interruttore manuale, assistenza umana, segnali di guasto della casa (gelo, acqua).
Fonti: O02, O07, O08, O12, O17, O20 · insight I09, I16, I17, I14, I21.
Stato: Proto-persona
Citazione: «Il cellulare spesso resta sul comò a caricare.» [O12 – Sergio, 90 – Q20].
Limiti: I09 e I17 promossi a `Ipotesi` dal designer (2026-11-27); nessun caregiver reale confermato.

SCHEDA 3
Titolo: P03 – «Aiutata/o ma con preferenze»
Profilo: 75–92 anni, vive con figlio/a, nipote o partner che si occupa di lui o lei; mobilità o vista ridotte.
Obiettivi: essere consultata/o prima delle decisioni che la riguardano, non solo informata/o dopo.
Bisogni: N05, N16, N12, N13, N17.
Barriere: impostazioni controllate solo da un familiare; modifiche non annunciate; allarmi forti e non spiegati; pressioni (es. vendere la casa).
Supporto richiesto: controlli fisici e leggibili, spiegazione degli avvisi, voce nella scelta di cosa si condivide.
Fonti: O14, O19, O21, O22, O23, O25 · insight I37 (assorbe I25), I15, I40, I22.
Stato: Proto-persona
Citazione: «Voglio essere consultata, non soltanto avvisata dopo.» [O23 – Claudia, 86 – Q04].
Limiti: I37 «needs caregiver voice»; I40 (O22) ha una sola voce.

SCHEDA 4
Titolo: P04 – «Con limiti sensoriali o motori»
Profilo: 70–85 anni, ipoacusia, tremore, ridotta destrezza o vista, spesso in coppia; digitale medio–bassa.
Obiettivi: usare i dispositivi senza errori di tocco e ricevere avvisi che percepisce.
Bisogni: N08, N13, N14, N10.
Barriere: testo piccolo, timeout di 10 secondi, errori di tocco, un solo canale (audio o schermo).
Supporto richiesto: avvisi luminosi, vibrazione e testo grande; più tempo di risposta; conferma visibile; una pausa non è un'emergenza.
Fonti: O04, O09, O11, O16, O18, O21 · insight I12, I22, I27, I30, I35, I36.
Stato: Proto-persona
Limiti: O05 e O09 senza livello digitale; I27 a confidenza media.
(Questa scheda non ha il campo Citazione: non aggiungerlo.)

SCHEDA 5
Titolo: C04 – «Chi propone, non decide»
Profilo: figlio/a o nuora adulto che segue un genitore, coordina con altri parenti.
Obiettivi: essere avvisato solo se serve; non sentirsi invadente.
Bisogni: N21, N19, N02 (allineamento provvisorio).
Barriere: conflitti con parenti (es. cognata); timore che il genitore si senta sorvegliato.
Supporto richiesto: «patto» esplicito su cosa si vede; elenco destinatari concordato.
Fonti: CG-21, CG-22 · temi CG-T2, CG-T7, CG-T9.
Stato: Proto-persona – simulata
Citazione: «Io non decido: propongo.» [CG-22].
(Questa scheda non ha il campo Limiti: non aggiungerlo.)

SCHEDA 6
Titolo: C05 – «Il caregiver stanco»
Profilo: caregiver principale, spesso unico, carico notturno.
Obiettivi: riposare con la certezza di essere svegliato solo per eventi veri.
Bisogni: N18, N20, N10.
Barriere: stanchezza, assenza di un piano B.
Supporto richiesto: avvisi notturni a soglia concordata (T2); secondo contatto.
Fonti: CG-23, CG-24 · temi CG-T6, CG-T8.
Stato: Proto-persona – simulata
Citazione: «qualcosa che mi svegli se lui si alza e non torna» [CG-24 – Sc.2].
(Questa scheda non ha il campo Limiti: non aggiungerlo.)

NOTA DI SEZIONE (adesivo grigio sotto la griglia): «Le persone sono archetipi di sintesi; i nomi sono etichette. L'assegnazione delle interviste agli archetipi è un'interpretazione del team, da rivedere dal designer.»
```

---

## Prompt 2 – User journey

```
Crea in FigJam una nuova sezione intitolata «2. User journey». In alto un adesivo giallo con il titolo: «Una giornata e un imprevisto». Sotto, una mappa con 8 colonne (una per stadio) e 6 righe. Intestazione di colonna = numero e nome dello stadio (giallo). Etichette di riga a sinistra, in grassetto: Azione (adesivi bianchi), Emozione (inferita) (rosa chiaro), Opportunità (verde chiaro), Caregiver (simulato) (bianco), Fonti (grigio), Esito checklist (grigio). Un adesivo per cella.

REGOLE (valgono sempre): copia il testo ESATTAMENTE come scritto, in italiano. Non aggiungere, non riformulare, non tradurre, non riassumere, non inventare. Mantieni invariati ID e testo di stato. Non aggiungere righe (in particolare nessuna riga «Pain point») né badge o colori per distinguere l'origine delle evidenze. Le emozioni sono inferite dalle citazioni, non misurate.

STADI (Azione | Emozione (inferita) | Opportunità | Caregiver (simulato) | Fonti | Esito checklist):

1. Mattina, routine
Azione: Si muove a casa, usa luci e dispositivi che conosce; vuole che nulla sia cambiato.
Emozione: calma, abitudine.
Opportunità: OP09 Nessuna modifica senza annuncio
Caregiver: Non coinvolto; nessun resoconto continuo.
Fonti: I04, I19, I28
Esito checklist: Valida

2. Giorno, casa e uscite
Azione: Controlla lo stato di gas, forno, frigorifero, finestre; esce e ha il telefono non sempre con sé.
Emozione: attenzione, a volte ansia per un guasto.
Opportunità: OP02 Riepilogo «tutto a posto» a richiesta; OP03 Sensori di guasto
Caregiver: Non coinvolto.
Fonti: I08, I21, I29
Esito checklist: Valida

3. Momento a rischio (doccia, orto, ricarica)
Azione: Il telefono è in un'altra stanza; non può chiamare.
Emozione: vulnerabilità, timore di non essere sentita/o.
Opportunità: OP06 Pulsante fisico; OP07 Assistente vocale locale
Caregiver: Ignaro; vorrebbe saperlo solo se serve.
Fonti: I09, I34, I31
Esito checklist: Valida / Valida con gap

4. Sera, solitudine e rete
Azione: Chiama vicini o amici; accetta aiuto umano più volentieri che messaggi.
Emozione: bisogno di compagnia, orgoglio.
Opportunità: OP10 Contatti umani scelti
Caregiver: Preoccupato se non risponde; rischio di chiamate insistenti (T3).
Fonti: I17, I23, I11
Esito checklist: Valida con gap (consenso dei terzi)

5. Notte, alzarsi al buio
Azione: Va in bagno; teme di cadere, rifiuta camere e wearable.
Emozione: timore, voglia di non disturbare.
Opportunità: OP01 Luce soffusa sul percorso; OP05 Avviso gradato
Caregiver: Dorme; vorrebbe essere svegliato solo se serve (T2).
Fonti: I16, I06, I14
Esito checklist: Valida / Valida con gap (T2)

6. Imprevisto (caduta, malore)
Azione: Non riesce ad alzarsi. Vuole essere chiesto prima («serve aiuto?») e poi avvisare chi ha scelto.
Emozione: paura.
Opportunità: OP05 Avviso gradato; OP04 Patto di condivisione
Caregiver: Riceve l'avviso e risponde; non deve essere l'unico destinatario (T1).
Fonti: I04, I14, I20, I27
Esito checklist: Valida con gap (T1, T2)

7. Dopo l'evento
Azione: Vuole essere consultata/o, non solo informata/o.
Emozione: irritazione, perdita di controllo.
Opportunità: OP08 Registro azioni e modalità manuale; OP04 Patto
Caregiver: Può esagerare con proposte (vendere casa, device); «propone, non decide».
Fonti: I37, I15, I40
Esito checklist: Valida / Valida con gap

8. Aggiornamento o novità
Azione: Un aggiornamento cambia routine o impostazioni.
Emozione: smarrimento, sfiducia.
Opportunità: OP09 Annuncio e ripristino
Caregiver: Può modificare le impostazioni da remoto (OP-X5, scartata).
Fonti: I19, I28, I10
Esito checklist: Valida

SOTTO LA MAPPA aggiungi tre adesivi bianchi intitolati «Punti di svolta», testo esatto:
- «Momenti 3 e 6: il telefono non è a portata; la chiamata d'aiuto non deve dipendere da esso.»
- «Momento 5: l'avviso notturno è il punto in cui T1 (chi) e T2 (quando) si scontrano.»
- «Momento 7: l'ordine «prima la persona, poi gli altri» è la regola comune.»

E un adesivo azzurro di stato: «Ipotesi di design, non un resoconto validato.»
```

---

## Prompt 3 – Needs map

```
Crea in FigJam una nuova sezione intitolata «3. Needs map» con una tabella FigJam (se non possibile, una griglia di adesivi) di 9 colonne e 15 righe più l'intestazione. Colonne, in quest'ordine esatto: Bisogno | Attore | Ambito | Evidenze | Confidenza | Impatto sul controllo percepito | Allineamento | Stato | Ciclo. Intestazione gialla, celle bianche, colonna Stato azzurra, colonna Evidenze grigia. La colonna Bisogno è la più larga. Niente colori per attore o per origine delle evidenze.

REGOLE (valgono sempre): copia il testo ESATTAMENTE come scritto, in italiano. Non aggiungere, non riformulare, non tradurre, non riassumere, non inventare. Mantieni invariati ID, citazioni tra caporali «…» con il riferimento tra parentesi quadre, e il testo di stato. Non aggiungere righe o colonne.

RIGHE (separatore ·· tra le celle):
N01 – Essere avvisata/o solo per un pericolo reale; nessun resoconto continuo ·· Over 70 ·· Comunicazione con i caregiver ·· I04, I14 ·· Alta ·· Alto ·· In tensione (T2) ·· Ipotesi ·· 2
N02 – Capire cosa fa il sistema, fermarlo con un gesto, avere un'alternativa manuale ·· Over 70 ·· Esperienza agentica ·· I05, I38 ·· Alta ·· Alto ·· Allineato (provv.: CG-T2, CG-T9) ·· Ipotesi ·· 2
N03 – Sensori puntuali di evento sì; niente telecamere o microfoni sempre attivi ·· Over 70 ·· Smart home ·· I06 ·· Alta ·· Alto ·· Allineato (provv.: CG-T2, CG-T3); voce: misto ·· Ipotesi ·· 2
N04 – Scegliere chi riceve quale avviso, quando e per quanto tempo ·· Over 70 ·· Comunicazione con i caregiver ·· I20, I38, I37 ·· Media ·· Alto ·· In tensione (T1) ·· Ipotesi ·· 2
N05 – Essere consultata/o prima, non solo informata/o dopo ·· Over 70 ·· Relazione di cura ·· I37 (assorbe I25), I11 ·· Media ·· Alto ·· Allineato in parte (CG-22 «Io non decido: propongo.»); da verificare con caregiver reali ·· Ipotesi ·· 2
N06 – Luce automatica su percorsi e scale, con interruttore manuale ·· Over 70 ·· Smart home ·· I16 ·· Alta ·· Medio ·· Allineato (CG-T1) ·· Ipotesi ·· 2
N07 – Poter chiedere aiuto senza avere il telefono in mano, in ogni stanza e fuori casa ·· Over 70 ·· Sicurezza ·· I09, I34, I31 ·· Alta ·· Alto ·· Allineato in parte (CG-23: «Preferisco una cosa fisica, un bottone»); voce: misto ·· Ipotesi ·· 2
N08 – Avvisi su più canali (luce, vibrazione, testo grande), spiegati e disattivabili ·· Over 70 ·· Accessibilità ·· I12, I36, I35 ·· Media ·· Medio ·· Solo un attore ·· Ipotesi ·· 2
N10 – Pochi falsi allarmi e segnali chiari; assistenza umana in caso di dubbio ·· Over 70 ·· Monitoraggio ·· I14, I33 ·· Alta ·· Medio ·· Allineato (CG-T4) ·· Ipotesi ·· 2
N12 – Nessun cambiamento non annunciato; routine e personalizzazioni preservate ·· Over 70 ·· Esperienza agentica ·· I19, I10, I28 ·· Media (ri-valutata 2026-12-01: 5/3/3 voci per affermazione) ·· Alto ·· Solo un attore ·· Ipotesi ·· 2
N14 – Ritmi lenti rispettati: una pausa non è un'emergenza ·· Over 70 ·· Monitoraggio ·· I27 ·· Media ·· Alto ·· Solo un attore ·· Ipotesi ·· 2
N16 – Non essere trattata/o per età o presunta fragilità ·· Over 70 ·· Esperienza agentica ·· I15, I40 ·· Alta ·· Alto ·· Solo un attore ·· Ipotesi ·· 2
N18 – Riconoscimento, riposo e un piano B quando il caregiver è stanco o fragile ·· Caregiver ·· Benessere del caregiver ·· CG-T6, CG-T8; C03 ·· Bassa ·· Basso ·· Solo un attore ·· Ipotesi – simulato ·· 2
N19 – Coordinamento familiare: sapere «chi fa cosa» senza litigare ·· Caregiver ·· Comunicazione tra caregiver ·· CG-T7; C02, C03 ·· Bassa ·· Basso ·· Solo un attore ·· Ipotesi – simulato ·· 1–2
N21 – Un «patto» esplicito su cosa si vede, quando, chi può spegnere; consenso come parte del prodotto ·· Caregiver ·· Consenso ·· CG-T2, CG-T9 ·· Bassa ·· Alto ·· Allineato con N02/N04 (provv.) ·· Ipotesi – simulato ·· 2

SOTTO LA TABELLA aggiungi due adesivi affiancati, uno per tensione (corrispondono alle righe N04 e N01 «In tensione»), testo esatto:
- «T1 – N04: chi decide i destinatari. Over 70: «scegliere quali avvisi ricevo io e quali mio marito» [O21 – Mirella, 82 – Q42]; «destinatario, evento, durata e revoca» [O24 – Franco, 79 – Q42]. Caregiver: «voglio che arrivi a me e anche a mio marito. E non voglio che mia cognata abbia accesso a tutto» [CG-21 – Sc.2]. Domanda: Come si concorda e si aggiorna la lista dei destinatari, e chi può revocarla?»
- «T2 – N01: soglia dell'avviso. Over 70: «Non voglio che ogni difficoltà pratica diventi un rapporto da mandare alla famiglia.» [O21 – Q23]. Caregiver: «qualcosa che mi svegli se lui si alza e non torna» [CG-24 – Sc.2]. Domanda: Quali eventi giustificano un avviso notturno e chi concorda la soglia?»

E un adesivo grigio di legenda: «Confidenza: Alta ≥6 voci indipendenti, Media 3–5, Bassa ≤2 (un blocco condiviso conta una voce). Provvisoria. Nessun bisogno è Validato.»
```

---

## Prompt 4 – Insight overview

```
Crea in FigJam una nuova sezione intitolata «4. Insight overview» organizzata in 4 colonne, una per tema, con intestazione gialla (nome del tema). Sotto ogni intestazione, una scheda verticale per insight, fatta di 4 adesivi: Titolo (giallo: ID + testo), Fonti (grigio), Confidenza e Stato (azzurro), Cosa potrebbe smentirla (arancione chiaro). Ogni adesivo ha l'etichetta del campo in grassetto seguita dal testo. In fondo alla sezione un adesivo grigio con la nota.

REGOLE (valgono sempre): copia il testo ESATTAMENTE come scritto, in italiano. Non aggiungere, non riformulare, non tradurre, non riassumere, non inventare. Mantieni invariati ID e testo di stato. Nessuno di questi insight è Validato: lo stato è sempre quello scritto. Non aggiungere badge o colori per distinguere l'origine delle evidenze.

TEMA «Controllo, consenso e condivisione»

I04 – Aiuto per sé sì; informare altri solo per un pericolo reale.
Fonti: O01–O25 (Q45 blocco condiviso: una voce)
Confidenza: Alta · Stato: Ipotesi
Cosa potrebbe smentirla: partecipanti che desiderano avvisi per variazioni di routine, o caregiver che li chiedono in modo condiviso con l'anziano.

I37 – Avere bisogno di aiuto non annulla le preferenze: consultare prima, non solo informare dopo.
Fonti: O23, O25, O22, O21, O14
Confidenza: Media · Stato: Ipotesi (nota del designer in memoria: «Needs caregiver voice»)
Cosa potrebbe smentirla: persone che delegano volentieri tutto al familiare (O19 si fida del nipote per alcuni compiti, ma lamenta la dipendenza: I28). La voce dei caregiver potrebbe indicare che consultare ogni volta è impraticabile; da verificare.

TEMA «Sorveglianza, dati e fiducia»

I06 – Sensori puntuali di evento sì; telecamere e microfoni sempre attivi no.
Fonti: O01–O25 (Q43 condiviso)
Confidenza: Alta · Stato: Ipotesi
Cosa potrebbe smentirla: partecipanti che accettano telecamere con regole chiare, in particolare con rischi di salute più alti.

I14 – Falsi allarmi e diagnosi poco chiare erodono la fiducia; serve assistenza umana.
Fonti: O04, O06, O08, O10, O12, O24
Confidenza: Alta · Stato: Ipotesi
Cosa potrebbe smentirla: persone che tollerano falsi allarmi pur di avere più copertura.

TEMA «Sicurezza fisica e raggiungibilità»

I34 (con I09) – Il telefono è spesso fuori portata; l'aiuto deve essere raggiungibile in ogni stanza e fuori casa.
Fonti: O01, O02, O03, O12, O14, O22, O23, O25, O21, O17
Confidenza: Alta · Stato: Ipotesi
Cosa potrebbe smentirla: persone che non si muovono mai fuori dalla stanza principale (O25) o che hanno sempre qualcuno vicino; pulsanti da indossare (I31) potrebbero soddisfare il bisogno con altro vincolo (attivazioni involontarie).

I27 – Pause e lentezza non sono emergenze né errori; timeout e conferme regolabili.
Fonti: O16, O18, O13, O24, O21
Confidenza: Media · Stato: Ipotesi
Cosa potrebbe smentirla: persone che preferirebbero un avviso rapido anche per un'inattività prolungata.

TEMA «Cambiamenti, dipendenza da terzi e semplicità»

I19 – Aggiornamenti e modifiche non annunciati rompono le routine; le personalizzazioni vanno preservate.
Fonti: O13, O14, O12, O11, O01, O04, O05
Confidenza: Alta · Stato: Ipotesi (nota: la ri-valutazione del 2026-12-01 dà 5 voci per questa affermazione; il bisogno N12 è Media)
Cosa potrebbe smentirla: utenti che accettano aggiornamenti automatici senza problemi o che non li notano.

I28 – La tecnologia installata da altri crea dipendenza: niente istruzioni, accessi di terzi, comandi cambiati senza avviso.
Fonti: O19, O14, O15
Confidenza: Media · Stato: Ipotesi
Cosa potrebbe smentirla: persone che si fidano pienamente del familiare tecnico e preferiscono delegare.

NOTA DI SEZIONE (adesivo grigio): «Ogni insight è Ipotesi; nessuno è Validato. Le citazioni sono nel formato [ID – profilo – domanda]; non sono verificabili su righe del trascritto.»
```
