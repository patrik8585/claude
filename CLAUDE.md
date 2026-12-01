# Progetto congressi (Salesforce) – istruzioni per Claude

- Rispondi in italiano. Slide, README e documenti per il business globale restano in inglese.
- Prima di lavorare leggi `salesforce/HANDOFF.md` (stato, branch, come riprendere), `salesforce/SCENARIOS.md`
  (casistiche Rep 1–4 / Kiosk A–D, decisioni) e, per i dettagli tecnici, `salesforce/README.md`.
- Branch su cui continuare: `claude/practical-mayer-nykakb` (PR #5). `main` non contiene ancora il codice.
- Claude non ha accesso all'org Salesforce: scrive e controlla il codice; Patrik fa il deploy
  (`sf project deploy start --source-dir force-app --target-org dev-consent --test-level RunLocalTests --wait 30`
  dalla cartella `salesforce/`) e incolla gli errori.
- Nel codice: `Event__c` = Congress, `Contact` = HCP, `Account` = HCO. Il matching automatico usa solo
  identificativi identici e univoci; tutto il resto va in revisione.
- Non rimettere senza una decisione del business: duplicate scan / merge (si fa in Pitcher), "Extract with AI",
  import CSV delle iscrizioni, campo ospedale nel walk-in.
- Le presentazioni per l'azienda (cartella `presentazioni/` fuori dal repository) non devono contenere note per
  il relatore né riferimenti allo strumento usato per prepararle.
