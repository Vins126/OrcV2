# 2. Concetti di base

<!--
Scelta [F6] = b (5 dic 2026): solo cio' che la tesi usa, circa 8-10 pagine. Regole per ogni concetto:
(1) un esempio numerico preso dai dati del progetto; (2) dove viene usato («serve al cap. X»);
(3) niente dimostrazioni, rimando a un testo classico registrato in `fonti.md`.
-->

## 2.1 Modelli linguistici e prezzi per token
<!--
- Token d'ingresso, d'uscita, letti dalla cache, scritti in cache; ragionamento.
- ∑ costo di una chiamata = Σ quantita' × prezzo per unita'. Esempio: B, 8,57 M token da cache, 1,43 M scritti,
  0,26 M d'uscita → 14,02 $; senza cache 45,15 $ (×3,2). Fonte: `runs/analisi-mvp/rapporto.md` §5.
- Codice: `accounting/registry.py`, `accounting/record.py`. Serve ai cap. 5.4 e 8.1.
-->

## 2.2 Agenti: il ciclo ReAct, gli strumenti, la sandbox
<!--
- Ciclo: il modello sceglie uno strumento → l'harness lo esegue → esito al modello → fino alla risposta o a un tetto.
- Codice: `agent.py`, `tools/`. Serve al cap. 5.2.
-->

## 2.3 Sistemi a piu' agenti
<!--
- Pianificatore e worker; dipendenze come grafo aciclico (DAG); ∑ ondata di un pezzo = lunghezza del cammino di
  dipendenze piu' lungo (`swarm_plan.py:135-160`). Esempio: la figura `sciame.svg`. Serve al cap. 5.5.
-->

## 2.4 Un modello come giudice
<!--
- Confronto a coppie, nei due ordini; ∑ voto = media dei due ordini con segno dalla parte del braccio in prova.
- Bias di posizione e di quantita'. Esempio: 13 coppie su 150 con la stessa posizione preferita nei due ordini
  (R1.9, `docs/ROADMAP.md` R1.9). Fonti: Zheng et al., Shi et al. (`fonti.md`). Serve ai cap. 6.5, 8.4.
-->

## 2.5 Accordo fra valutatori
<!--
- ∑ accordo percentuale; ∑ Scott's π = (p_o − p_e) / (1 − p_e); α ordinale di Krippendorff (solo definizione).
- Esempio: R1.10, π(umani-umani) 0,048, π(giudice-umani) 0,345 (`docs/PROTOCOLLO.md` §6). Serve ai cap. 6.6-6.7.
- Fonti: per la formula di π, Thakur et al., appendice F; per α, Krippendorff. In stesura ricontrollare la voce Scott (1955) in fonti.md: aggiungere la citazione diretta e la pagina solo dopo aver letto l’originale.
-->

## 2.6 Statistica con pochi campioni
<!--
- ∑ bootstrap: ricampionare le unita' con reinserimento, percentili 2,5 e 97,5. Bootstrap esatto: con 5 compiti tutti
  i 5⁵ = 3125 ricampionamenti. Codice: `analisi/statistica.py`.
- ∑ test t appaiato sulle differenze per compito; sui logaritmi dei rapporti per il costo.
- ∑ non inferiorita' con margine τ: limite basso dell'intervallo sopra −τ. Esempio: funziona C − B +1,7,
  intervallo [−11,7; +13,3], −τ = −10 → non dimostrata.
- Potenza: perche' 5 compiti non bastano (TESI_master §5.14: servirebbero circa 15). Serve ai cap. 7.5, 8, 9.
-->

## 2.7 Valutare uno stimatore di probabilita'
<!--
- ∑ AUROC (probabilita' che una soluzione giusta abbia punteggio piu' alto di una sbagliata); ∑ Brier (errore
  quadratico medio della probabilita'); ∑ ECE (scarto medio fra probabilita' dichiarata e frequenza osservata).
- Esempio: d1 ospitato AUROC 0,83, Opus 0,99 (`docs/ROADMAP_storico.md:1479-1485`). Serve al cap. 4.2.
-->
