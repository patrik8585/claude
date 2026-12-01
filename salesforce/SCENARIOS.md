# Casistiche di identificazione HCP ai congressi

Stato al 1 dicembre 2026. Processo target concordato con il business; la presentazione per il business globale
(v4, template Danone / Pitcher, in inglese) usa gli stessi nomi.

## Le due pagine

| Pagina | Chi la usa | Come si identifica l'HCP |
|---|---|---|
| **Rep page** | il rep allo stand | il rep cerca (cognome, nome, altri filtri da definire) e conferma l'HCP sul momento |
| **Kiosk / QR** | l'HCP (tablet allo stand o QR sul suo telefono) | nessuna ricerca: l'HCP compila un form, il sistema collega il form a un HCP solo se è sicuro, altrimenti decide il back office |

Principi: cercare prima di creare (Salesforce, poi OneKey); ogni HCP finisce con un OneKey ID oppure come
*Local managed*; collegamento automatico solo se certo; la presenza si registra subito, l'anagrafica si completa dopo.

## Rep page – casi 1–4

| Caso | Situazione | Cosa succede | Risultato |
|---|---|---|---|
| **Rep 1** | invitato al congresso | ricerca → l'HCP risulta *Invited* → check-in | presenza *Invited → Attended*, nessun nuovo HCP |
| **Rep 2** | in Salesforce, non invitato | ricerca → *Add to congress* (walk-in) + check-in | nuovo partecipante walk-in, nessun nuovo HCP |
| **Rep 3** | non in Salesforce, presente in OneKey | OneKey Search → Download standard → di nuovo sulla pagina del congresso, aggiunta e check-in | nuovo HCP con OneKey ID |
| **Rep 4** | non in OneKey | il rep crea l'HCP con i dati minimi (provvisorio, hybrid DB) → check-in → Validation Request (VR) a OneKey | vedi esiti VR |

## Kiosk / QR – casi A–D

| Caso | Situazione | Chi | Risultato |
|---|---|---|---|
| **Kiosk A** | email o numero identificativo (es. RPPS in Francia) uguale a un solo HCP | il sistema, da solo | form collegato, presenza *Attended* |
| **Kiosk B** | il sistema non è sicuro, l'HCP giusto è tra i suggerimenti | back office (sceglie solo se sicuro al 100%) | HCP esistente |
| **Kiosk C** | non in Salesforce, presente in OneKey | back office: OneKey Search con i dati del form + Download | nuovo HCP con OneKey ID |
| **Kiosk D** | non in OneKey | back office crea un HCP provvisorio (hybrid DB) + VR | vedi esiti VR |
| *Proposta* | form falso, di prova o doppio | back office lo scarta con un motivo | nessun HCP |

## Validation Request (Rep 4 e Kiosk D)

- **Accettata**: OneKey crea l'HCP e rimanda il OneKey ID; il record Salesforce diventa OneKey managed.
- **Rifiutata**: l'HCP diventa *Local managed*, solo in Salesforce. Vale anche per i non-HCP (infermieri, studenti…): lo gestisce già il progetto hybrid DB.
- **Esiste già in OneKey**: OneKey rimanda il OneKey ID esistente; i due record si uniscono con il processo duplicati già esistente (Pitcher).
- OneKey risponde sempre: non serve gestire VR senza risposta.
- Presenza e consenso stanno sul record Salesforce: una VR accettata non richiede di ricollegare nulla.

## Casi limite – risposte del business

| Caso | Gestione | Stato |
|---|---|---|
| OneKey dice che l'HCP esiste già | merge con il processo duplicati esistente | coperto |
| Partecipanti non HCP | rifiuto OneKey → Local managed (hybrid DB) | coperto |
| VR senza risposta | non succede, OneKey risponde sempre | coperto |
| Prima il kiosk, poi il rep | la ricerca del rep mostra anche i form kiosk / QR aperti del congresso (realizzato, PR #5) | coperto |
| Prima il rep, poi il kiosk | stesso partecipante se email / ID uguale, altrimenti l'HCP del rep è il primo suggerimento (realizzato, PR #5) | coperto |
| Form falsi / di prova / doppi | il back office li scarta con un motivo | proposta |
| HCP inattivo o trasferito (es. medico in pensione presente al congresso) | da chiarire con il business | **aperto** |
| HCP stranieri | non vengono catturati | fuori ambito |
| Assenza di rete allo stand | anche la pagina Salesforce richiede la connessione | fuori ambito |
| Organizzazione del back office, scadenze, correzione di collegamenti sbagliati | decisione del business | fuori ambito |
| Trasparenza, consenso prima dell'identificazione, conservazione dati | non necessario per ora | fuori ambito |

## OneKey Search dentro la pagina del congresso (Rep 3, Kiosk C)

Domanda inviata a OneKey (risposta attesa: negativa): si può chiamare OneKey Search da un LWC custom, mostrare i
risultati nel componente e lanciare il Download standard, restando sulla pagina del congresso?

Opzioni:
- **A** – LWC custom che chiama OneKey: serve un'API supportata da OneKey; probabilmente no.
- **B** – OCE *Search Before Create in Meetings* (standard OCE, `SbcContainer` sulla pagina del Meeting, guida OCE
  Personal Configuration Guide aprile 2026 p. 1591): solo se i congressi sono OCE Meetings e SBC è collegato a
  OneKey. Limite: con *Restrict Record Types* l'utente esce dal Meeting e il partecipante non viene aggiunto (p. 1592).
  Da chiedere a IQVIA.
- **C** – (base per il go-live) pulsante che apre OneKey Search in una nuova scheda; dopo il download la pagina del
  congresso rifà la ricerca. Funziona già oggi.

Altre funzioni standard OCE utili (stessa guida): Write-In + Reconciliation (p. 1472) = form kiosk + back office;
Non-Profiled Attendee (p. 1450); stato *Attended-QR Code* (pilot iPad, p. 1629).

## Decisioni ancora da prendere

1. Esito "scarta" per i form kiosk inutilizzabili (business).
2. Chi può creare un HCP: tutti i rep o solo alcuni utenti (business).
3. HCP inattivi o trasferiti trovati al congresso (business + data management).
4. Piattaforma: OCE Meetings o l'oggetto custom Congress (IT globale).
5. Opzione OneKey A, B o C, dopo le risposte di OneKey e IQVIA (IT globale).

## Nota sul prototipo

Il prototipo (`force-app/`) è una demo: quando il motore non trova candidati crea un nuovo HCP in automatico,
mentre il processo target manda il form al back office (Kiosk C / D, OneKey prima). OneKey Search, Download e VR
non sono integrati nel prototipo.
