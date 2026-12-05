# 4. Dalla previsione alla verifica

<!--
Scelta [F5] = a (5 dic 2026). Circa 6-8 pagine. L'esperimento M2b.5 e' UNA delle prove che vanno nella stessa
direzione, NON la causa di D48: la motivazione di D48 (`docs/PIANO_completo.md:500`) non lo cita.
-->

## 4.1 L'idea iniziale: un router che prevede quale modello basta
<!-- Fonte: `docs/TESI_master.md` §4.3 e §3; `docs/PIANO_completo.md` §1-3; D13, D36. -->

## 4.2 Esperimento: stimatori di correttezza del codice
<!--
- Dominio: esercizi Python di Aider Polyglot; mutanti etichettati dai test (`quality/mutants.py`, `quality/labeling.py`).
- Protocollo fissato prima (14 ott 2026, D29, regola D21): `docs/ROADMAP_storico.md:1394-1430`.
- ▣ Tabella degli stimatori: AUROC, Brier, ECE, costo, latenza (`ROADMAP_storico.md:1479-1485`). ∑ definizioni al cap. 2.7.
- Esito: inconcludente secondo la regola; Opus 0,99 a circa 900 volte il costo.
- ▣ Cascata esplorativa: costo −53%, sbagliate accettate da 1 a 8 su 95 (`ROADMAP_storico.md:1501-1525`). Esplorativa,
  fuori dalla regola di arresto: dirlo.
- Limiti: un dominio, mutanti da manuale, etichette rumorose (mutanti equivalenti).
- Ricontrollare le cifre sui file di `quality/` prima di scrivere.
-->

## 4.3 L'analisi dei router gia' pronti
<!--
- Prove di D48 (`docs/PIANO_completo.md:500`, `docs/TESI_master.md` §7.3): NadirClaw (AUROC circa 0,62 dalla sola
  richiesta), giudice di Switchyard, VGR solo sperimentale; nessun router esegue il sito.
- Analisi di R0 su DeepSWE v1.1 e Terminal-Bench 4.0: SOLO QUALITATIVA, senza il numero «8-14 punti» (script non
  conservati; decisione del 5 dic 2026, `fonti.md`).
-->

## 4.4 La decisione: verificare il risultato eseguito
<!-- D48 (23 ott 2026); conseguenze: cancello eseguibile, router appreso come lavoro futuro, bracci V e H (D49). -->
