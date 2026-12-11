# 9. Caso applicativo: generazione di una piattaforma di coaching

## 9.1 Requisiti della piattaforma
<!--
- Caso 000058 di WebGen-Bench, gia' incluso nella campagna del capitolo 8. Presentare test iniziale, profilo,
  ricerca dei coach, prenotazione delle sessioni e avanzamento degli obiettivi.
- Usare la prenotazione come esempio di requisito da seguire dall'interfaccia fino al salvataggio sul server.
- Fonti: `campaigns/r1_valutazione/000058.md` §1-2; `campaigns/r1_prompt/000058.md` per il contratto delle rotte.
-->

## 9.2 Il piano di Orc e la divisione del lavoro
<!--
- ▣ Piano effettivo: tre ondate, cioe' lo scheletro, le parti indipendenti di interfaccia e server, poi l'integrazione.
  Evidenziare le due parti della prenotazione (`ui-sessions` e `server-sessions`).
- Opus ha pianificato; le parti del piano sono state affidate a DeepSeek. Il sito ha superato il controllo di avvio
  prima della correzione. Il tentativo di correzione, avviato perche' lo scheletro si era fermato al limite di
  iterazioni, si e' interrotto per indisponibilita' del servizio e ha comunque prodotto un costo.
- Fonti: `runs/campaigns/mvp-C/000058-1/sciame/plan.json` e `swarm.jsonl`; `docs/TESI_master.md` §5.14
  per la regola di avvio della correzione nella versione misurata.
-->

## 9.3 Il sito prodotto e le verifiche
<!--
- ▣ Mostrare la schermata generata da Orc e ricostruire il controllo della prenotazione: scelta del coach,
  invio del modulo e verifica della sessione registrata dal server. Confrontare l'esito con quello di DeepSeek
  da solo, che ha fallito questo passo.
- Collegare la tabella del §9.4 al punteggio dei controlli funzionali del capitolo 6. Lo screenshot documenta
  il sito consegnato; la misura funzionale deriva dallo script di valutazione.
- Fonti: `runs/campaigns/mvp-C/000058-1/screenshot/shot-1440.png`, `valutazione.json` nella stessa esecuzione;
  `campaigns/r1_valutazione/000058.md` §4, passo 8; `runs/analisi-mvp/rapporto.md` §1, §9 e §13.
-->

## 9.4 Confronto e scomposizione dei costi
<!--
- ▣ Confronto, costo registrato e punteggio funzionale: Opus da solo 2,66 $ e 100/100; Orc 1,87 $ e 100/100;
  DeepSeek da solo 0,13 $ e 80/100. Ricondurre il risultato alla singola esecuzione per configurazione.
- ∑ Applicare la scomposizione di `docs/TESI_master.md` §0.1: 1,16 $ per il piano, 0,42 $ per le parti implementate
  dagli agenti DeepSeek, 0,29 $ per il tentativo di correzione. Rispetto ai 2,66 $ di Opus da solo, le prime e ultime
  voci insieme valgono circa il 54,5%, i worker il 15,9%; Orc spende il 70,4% del costo di Opus (risparmio 29,6%).
- Distinguere il punteggio funzionale dalla preferenza estetica. Per estendere il confronto ai cinque compiti,
  rinviare ai risultati del capitolo 8 e alla discussione del capitolo 10.
- Fonti: `runs/analisi-mvp/dati.json` per i costi senza arrotondamento; `runs/analisi-mvp/rapporto.md` §1 e §5;
  `runs/campaigns/mvp-C/000058-1/sciame/swarm.jsonl`, eventi `escalation` ed `end`.
-->
