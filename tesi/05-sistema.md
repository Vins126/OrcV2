# 5. Progettazione e realizzazione di OrcV2

<!--
Si descrive la versione MISURATA in campagna (commit 64f693f per 000098, 000058, 000040; 87a7052 per 842 e 684),
non il codice di oggi. Fonte principale: `docs/TESI_master.md` §4.1 (riscritto il 5 dic 2026), codice letto con
`git show 87a7052:<file>`.
-->

## 5.1 Architettura generale
<!--
- ▣ Figura `docs/figure/architettura/bracci.svg` (bozza verificata da Vincenzo il 5 dic 2026).
- Prompt comune, ambiente comune, cancello, valutazione separata che nessun agente vede.
-->

## 5.2 L'agente
<!--
- Ciclo ReAct (`agent.py`), strumenti (`tools/`: bash, read_file, write_file, view_site, load_skill), skill
  obbligatorie (`tools/load_skill.py`), rilevatore di cicli (`loop_detector.py`) e di stallo (`stall_watchdog.py`).
- Fabbrica di agenti per ruolo (`agent_factory.py`). Fonte delle regole comuni: PROTOCOLLO §0 «Parita'».
-->

## 5.3 Isolamento
<!-- Container Docker, firewall, 2 GB, 1024 processi, 300 s per comando (`executors/docker.py`, PROTOCOLLO §0, §5). -->

## 5.4 Contabilita' dei costi
<!--
- ▣ Figura `docs/architettura.svg` (percorso di una chiamata; ricontrollarla sul codice).
- Dal payload del fornitore all'UsageRecord (`accounting/mappers/`, `accounting/record.py`); ∑ costo = quantita' ×
  prezzo (`accounting/registry.py`); ledger per run (`accounting/ledger.py`); `measurement_source` (zero contro
  «non lo so»); tetto per run (`budget_guard.py`) e di squadra (`agent_factory.Team`).
- Fonte: `docs/TESI_master.md` §9.
-->

## 5.5 Lo sciame
<!--
- ▣ Figura `docs/figure/architettura/sciame.svg`. Nella didascalia: il piano d'esempio e' illustrativo.
- Piano (Opus), validatore (`swarm_plan.py`, 3 tentativi), ondate parallele (fino a 4), controllo dei file, una
  correzione, tetto di squadra. Fonte: `docs/TESI_master.md` §4.1, `swarm.py` a 87a7052.
- Scelta del worker da parte del planner (DeepSeek o Kimi), con i prezzi del listino (PROTOCOLLO §0, modifica del 2 nov).
- Riquadro: le due correzioni dell'8 nov presenti solo nelle run di 842 e 684 (TESI_master §5.14).
-->

## 5.6 Il cancello eseguibile
<!-- `gate.py`: avvio entro 60 s, HTTP < 400 su `/`, nessun errore JavaScript. Cosa NON controlla: i requisiti del compito (lo si vedra' in 8.5). -->

## 5.7 Qualita' del software
<!-- Test automatici senza spesa (fornitori finti); alla versione misurata 1461 test passati (messaggio di 87a7052); revisioni indipendenti delle feature. -->

## 5.8 Modifiche dopo la campagna, non misurate
<!-- MS-1, MS-3, MS-5, MS-6, MS-7 (commit cac16c4; `docs/TESI_master.md` §4.2). Rimando al cap. 10. -->
