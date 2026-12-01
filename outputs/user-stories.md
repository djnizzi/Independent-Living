# User Stories – Independent Living (Ciclo 2)

Formato: `Come [persona] voglio [azione] così da [beneficio]`, con criterio di accettazione testabile, ID delle fonti e esito della checklist (Chi decide / Cosa vede il caregiver / Reversibile e spiegabile / Alternativa meno intrusiva).

**Stato.** Tutte `Bozza – da validare`. Le storie Over 70 poggiano su dati con origine in verifica; quelle caregiver su fonti simulate. Il backlog del ciclo 1 (US01–US12) resta in `research-memory.md` §6; qui gli ID sono US21+ e le storie riformulate sono indicate.

## 1. Persona anziana

| ID | Storia | Criterio di accettazione | Fonti | Persona | Opportunità | Checklist |
|---|---|---|---|---|---|---|
| US21 | Come persona che si alza di notte voglio che una luce soffusa si accenda sul percorso letto–bagno così da non cadere al buio | La luce si accende al movimento nell'area definita; un interruttore manuale la disattiva sempre; nessun dato personale è registrato | I16 | P02 | OP01 | Chi decide: la persona · caregiver: n.a. · reversibile · già la meno intrusiva |
| US22 | Come persona sola voglio un pulsante fisico di aiuto in bagno e in camera così da poter chiamare senza il telefono | Una pressione volontaria chiama solo i contatti scelti; prova e disattivazione semplici; nessuna chiamata per pressione involontaria | I09, I34 | P02 | OP06 | Valida |
| US23 | Come persona che vuole capire il sistema voglio un registro «perché l'ha fatto?» così da verificare le azioni | Ogni azione automatica ha una voce con motivo e orario; il registro è consultabile dalla persona | I05, I38 | P01 | OP08 | Valida |
| US24 | Come persona voglio fermare qualsiasi automazione con un gesto così da tornare al controllo manuale | Una sola azione disattiva l'automazione; lo stato è visibile; si può riattivare | I05, I12 | P01 | OP08 | Valida |
| US25 | Come persona voglio che nessuna impostazione cambi senza avviso così da non perdere le mie routine | Ogni novità è annunciata prima; routine e personalizzazioni sono conservate; un ripristino è disponibile | I19, I28, I10 | P01, P03 | OP09 | Valida |
| US26 | Come persona voglio una domanda «tutto a posto in casa?» così da conoscere gas, forno, frigorifero e gelo senza controllarli uno per uno | A richiesta il sistema elenca lo stato e spiega ogni anomalia; non invia nulla ad altri | I08, I21, I29 | P02 | OP02 | Caregiver n.a. |
| US27 | Come persona con ipoacusia o vista ridotta voglio avvisi con luce, vibrazione e testo grande così da percepirli | Almeno due canali per ogni avviso; testo e volume regolabili; ogni canale disattivabile | I12, I36, I35 | P04 | OP11 | Valida |
| US28 | Come persona con tremore voglio comandi grandi con conferma visibile e tempo di risposta esteso così da non sbagliare | Tasti grandi; nessun timeout inferiore a quanto scelto dalla persona; l'azione è confermata con un segnale visibile | I22, I30, I35 | P04 | — | Valida |
| US29 | Come persona voglio essere consultata prima di una decisione che mi riguarda così da mantenere le mie preferenze | Una decisione sulla casa o sugli avvisi richiede una conferma della persona prima di essere applicata | I37, I15 | P03 | OP04 | Valida con gap: come si consulta chi ha difficoltà? |
| US30 | Come persona voglio decidere chi riceve quale avviso, quando e per quanto tempo così da non essere sorvegliata | Per ogni avviso la persona sceglie destinatario, evento, durata e revoca; il default è nessuna condivisione; l'elenco è consultabile | I20, I38, I37 | P01, P03 | OP04 | Valida con gap: T1 |
| US31 | Come persona voglio che il sistema mi chieda prima di avvisare qualcuno così da evitare falsi allarmi | In caso di anomalia il sistema chiede conferma alla persona; se non risponde entro un tempo scelto, avvisa i destinatari concordati | I04, I14, I27 | P03, P04 | OP05 | Valida con gap: soglia (T2) |
| US32 | Come persona voglio un elenco di contatti umani scelti così da avere vicini e servizi come primo aiuto | Ogni contatto ha dato il consenso; la persona può rimuoverlo; l'avviso mostra solo l'evento concordato | I17, I23 | P02 | OP10 | Valida con gap: consenso del terzo |
| US33 | Come persona voglio che i dati restino in casa così da non dipendere da abbonamenti | Le funzioni di base funzionano offline; nessun abbonamento obbligatorio | I13 | P01 | OP03 | Valida |

## 2. Caregiver (fonti simulate)

| ID | Storia | Criterio di accettazione | Fonti | Persona | Opportunità | Checklist |
|---|---|---|---|---|---|---|
| US34 | Come caregiver voglio ricevere solo gli avvisi che la persona ha abilitato così da non invadere | Il caregiver vede solo gli eventi del patto; ogni evento mostra chi l'ha abilitato | CG-T2, CG-T9; I04 | C04 | OP04 | Valida con gap |
| US35 | Come caregiver notturno voglio un avviso per un evento anomalo così da riposare | L'avviso notturno scatta solo per eventi concordati; la soglia è visibile e modificabile dalla persona | CG-24; I14 | C05 | OP05 | Valida con gap: T2 |
| US36 | Come caregiver principale voglio un secondo contatto di riserva così da avere un piano B | Il secondo contatto è scelto dalla persona e informato; il caregiver può indicarlo | CG-T6, CG-T8 | C05 | OP13 | Valida con gap: solo simulata |
| US37 | Come caregiver tra più parenti voglio un registro «chi fa cosa» così da non litigare | Il registro contiene compiti e note, non dati personali; l'accesso è deciso dalla persona | CG-T7; I37 | C04 | OP12 | Valida con gap |

## 3. Storie riformulate o rifiutate

| Storia originale | Esito | Motivo | Riformulazione |
|---|---|---|---|
| US07 (Marco riceve un segnale «tutto ok») | **Riformulata** | Originale condizionata a «se Anna ha abilitato» ma senza revoca né registro | US34 + US30 |
| US08 (Marco notificato solo per eventi rilevanti) | **Riformulata** | Soglie «validate» non definite (T2) | US31 + US35 |
| «Come caregiver voglio vedere se mia madre si è mossa» | **Scartata** | La persona non decide; non reversibile; alternativa meno intrusiva (US31) | OP-X1 |
| «Come caregiver voglio localizzare mia madre con GPS» | **Scartata** | Rifiutato dalla persona («non sono un cane» [CG-22 – D12]) | OP-X4 |
| «Come caregiver voglio cambiare le impostazioni della casa da remoto» | **Scartata** | La persona non vede cosa cambia (I28, I37) | OP-X5 |

## 4. Gap
- US29 e US30: va definito come si consulta una persona con ridotta capacità o con un familiare che decide al posto suo.
- US31 e US35: le soglie (T2) non hanno ancora evidenza da caregiver reali.
- US34–US37: nessun caregiver reale.
- Riparazioni dei trascritti (2026-12-01): le storie che citano Q42 come definizione di controllo (US23, US24, US29) poggiano su 3 risposte; quelle che citano Q54 o Q50 duplicato non hanno evidenza autonoma. Ri-valutazione: US25 (OP09) poggia su N12, ora Media (I19=5, I10=3, I28=3 voci). Provenienza dei dati non risolta.
