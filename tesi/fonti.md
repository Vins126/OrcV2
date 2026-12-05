# Registro delle fonti della tesi

Una riga per fonte. Una fonte entra nella tesi solo con stato **verificato**: aperta la fonte primaria, controllata
l'affermazione che le attribuiamo, annotato dove lo dice. Le descrizioni qui sotto vengono dai documenti di progetto
(`docs/TESI_master.md` §7, `docs/PIANO_completo.md` §2, `.claude/M4_ANALISI_LETTERATURA.md`, `docs/PROTOCOLLO.md`,
`docs/ROADMAP.md`) e **non sono ancora verificate**: servono solo a sapere cosa cercare.

Stati: `da verificare` · `verificato` · `diverso` (la fonte dice altro: annotare cosa) · `non trovato`.
La colonna «Letta da Vincenzo» segna i lavori centrali da leggere davvero, non solo da controllare.
Lo stile della bibliografia si decide con il modello del corso; i campi bibliografici si completano in verifica.

Divisione del 5 dic 2026 (sessione indice, [F4]): 53 identificativi arXiv nei documenti di progetto, piu' le fonti
senza identificativo.

## Gruppo 1 — Servono ai capitoli 2-3, 6-7 (verificare per primi)

### Generazione di siti e benchmark

| Fonte | Per cosa la citiamo | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| WebGen-Bench, arXiv 2505.03733 | fonte di 3 compiti; casi di prova da cui partono gli script; licenza MIT | 3.3, 6.1 | da verificare | ☐ sì |
| ArtifactsBench, arXiv 2507.04952 | fonte di 2 compiti e delle coppie di calibrazione; licenza CC BY 4.0 | 3.3, 6.1, 6.6 | da verificare | ☐ sì |
| WebGen-Agent (identificativo da trovare) | generazione di siti con verifica a ciclo chiuso, vicina al cancello | 3.3, 3.5 | da verificare | ☐ sì |
| Design2Code, arXiv 2403.03163 | accordo fra giudici e persone sulle pagine web (0,26-0,46) | 3.4 | da verificare | |
| Visual Aesthetic Benchmark, arXiv 2605.12684 | modelli multimodali sul giudizio estetico: 26,5% contro 68,9% degli esperti | 3.4 | da verificare | |
| WebDevJudge, arXiv 2510.18560 | giudici e persone concordano circa il 70% sulle pagine web | 3.4 | da verificare | ☐ sì |
| BigCodeArena, arXiv 2510.08697 | valutazione a preferenza di codice eseguito | 3.4 | da verificare | |
| WebDev Arena / Design Arena (classifiche) | classifiche Elo a preferenza umana cieca; dato Kimi contro DeepSeek (+15 Elo) | 3.4, 7.2 | da verificare (pagina datata) | |
| Vibe Design Arena, dataset `datapointai/vibe-design-arena` | 60 siti, 1.770 coppie, 30 voti per coppia, CC-BY-4.0 | 6.7 | da verificare | |

### Giudizio con modelli e accordo

| Fonte | Per cosa la citiamo | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| Zheng et al., arXiv 2306.05685 (LLM-as-a-judge, MT-Bench) | giudice a coppie, bias di posizione; accordo senza pareggi | 2.4, 6.6 | da verificare | ☐ sì |
| Thakur et al., arXiv 2406.12624 | l'accordo percentuale distingue male i giudici; Scott's π | 2.5, 6.6 | da verificare | |
| Shi et al., arXiv 2406.07791 | bias di posizione piu' forte quando le risposte si somigliano | 2.4 | da verificare | |
| Scott (1955) | definizione di π | 2.5 | da verificare | |
| Krippendorff (α; testo di riferimento da scegliere) | α ordinale | 2.5 | da verificare | |
| Vanbelle e Albert (2008) | bootstrap appaiato di due accordi sullo stesso campione | 2.5, 6.6 | da verificare | |

### Router, cascate e costo

| Fonte | Per cosa la citiamo | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| FrugalGPT, arXiv 2305.05176 | cascata di modelli con stimatore di qualita' | 3.2 | da verificare | ☐ sì |
| RouteLLM, arXiv 2406.18665 | router forte/economico appreso da preferenze | 3.2, 4.1 | da verificare | ☐ sì |
| Arch-Router, arXiv 2506.16655 | router che abbina richieste a rotte descritte a parole | 3.2 | da verificare | |
| RouteFM, arXiv 2609.37362 | router preaddestrato che usa esiti osservati | 3.2 | da verificare | |
| MasRouter, arXiv 2502.11133 | routing per sistemi multi-agente | 3.2 | da verificare | |
| OI-MAS, arXiv 2601.04861 | router a ruolo e scala del modello, appreso con RL | 3.2 | da verificare | |
| AgentRouter, arXiv 2609.22951 | formula lo stesso problema (costo con vincolo di qualita' in un sistema ad agenti) | 3.2, 3.5 | da verificare | ☐ sì |
| AgentCARD, arXiv 2606.20629 | planner → esecutore con combinazioni di modelli, costo per compito, frontiera di Pareto | 3.1, 3.5 | da verificare | ☐ sì |
| SWE-Router, arXiv 2607.00053 | passaggio al forte letto dalla traiettoria parziale | 3.2 | da verificare | |
| Cost-of-Pass, arXiv 2504.13359 | costo atteso di una soluzione corretta (eq. 2, p. 4) | 2.1, 3.2 | da verificare | |
| Harness Tokenomics, arXiv 2609.28919 | cambiare modello a meta' lavoro e prompt cache | 2.1, 3.2 | da verificare | |
| Switchyard (NVIDIA-NeMo, repository, commit `7558a1d`) | Plan/Execute: 180,51 $ contro 720,95 $ su DeepSWE v1.1; base del braccio H | 3.2, 7.3 | da verificare | |
| NadirClaw, Not Diamond, OpenRouter Auto (prodotti) | router commerciali e aperti: classificano la richiesta, non verificano il risultato | 3.2 | da verificare (pagine datate) | |

### Sistemi multi-agente e loro costo

| Fonte | Per cosa la citiamo | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| MetaGPT (identificativo da trovare) | azienda software simulata, ruoli e documenti condivisi | 2.3, 3.1 | da verificare | ☐ sì |
| ChatDev (identificativo da trovare) | ruoli a fasi per lo sviluppo software | 2.3, 3.1 | da verificare | |
| Kim et al., arXiv 2512.08296 | scala dei sistemi ad agenti: 260 configurazioni | 3.1 | da verificare | |
| Rethinking the Value of Multi-Agent Workflow, arXiv 2601.12307 | multi-agente omogeneo da 1,0x a 2,7x il singolo | 3.1, 7.3 (m) | da verificare | |
| STORM, arXiv 2605.20563 | cartella condivisa con versioni; 4,4x il singolo (calcolo nostro sulla Tab. 3) | 3.1, 7.3 (m) | da verificare | |
| DeLM v3, arXiv 2606.10662 | prodotti commerciali da 1,5 a 2,9 volte l'agente singolo (tre versioni diverse) | 3.1, 7.3 (m) | da verificare | |
| CAID, arXiv 2603.21489 | worktree per ingegnere, grafo delle dipendenze, test prima del commit | 3.1 | da verificare | |
| Collaboration Tax, arXiv 2608.22152 | con informazione divisa fra agenti la qualita' cala | 3.1 | da verificare | |
| Anthropic, «multi-agent research system» (blog) | costo in token di un sistema multi-agente in produzione | 3.1 | da verificare | |

### Prove della decisione D48 (capitolo 4, scelta [F5] = a)

Il capitolo 4 racconta l'esperimento sugli stimatori come *una* delle prove che vanno nella stessa direzione, non
come la causa di D48: la motivazione scritta di D48 (`docs/PIANO_completo.md:500`) non lo cita.

| Fonte | Per cosa la citiamo | Capitolo | Stato |
|---|---|---|---|
| Esperimento M2b.5, `docs/ROADMAP_storico.md:1394-1525` (lavoro nostro) | stimatori di correttezza e cascata di giudici | 4.2 | dati e protocollo nel repository; ricontrollare le cifre sui file di `quality/` |
| Analisi di R0 su DeepSWE v1.1 e Terminal-Bench 4.0 (lavoro nostro, `.claude/M4_ANALISI_LETTERATURA.md` §7-8) | «prevedere quale modello basta perde 8-14 punti fuori campione» | 4.3 | **non riproducibile**: gli script (`casc.py`, `oracle.py`, `oracle_cv.py`) stavano in una cartella temporanea della sessione del 18 ott e non esistono piu'. **Deciso il 5 dic 2026: si cita solo in modo qualitativo, senza il numero** (es. «un'analisi preliminare su dati pubblici indicava che…»), dichiarando che il calcolo non e' conservato |
| DeepSWE v1.1, dati per tentativo (`deepswe.datacurve.ai`, `trials.json`) | dati dell'analisi di R0 | 4.3 | da verificare (pagina datata) |
| Terminal-Bench 4.0, dati per tentativo | dati dell'analisi di R0 | 4.3 | da verificare (pagina datata) |
| NadirClaw v0.25.1, `MODEL_CARD.md` e `cascade_rules/profiles/default.yaml` | AUROC circa 0,62 dalla sola richiesta; verificatore testuale 0,65 sul codice | 4.3 | da verificare |
| Switchyard: giudice ospitato su OpenRouter e modalita' VGR | il giudice presume che l'economico fallisca sul codice; la verifica prima di servire e' solo sperimentale | 4.3 | da verificare |

### Disegno sperimentale e modelli

| Fonte | Per cosa la citiamo | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| arXiv 2605.23950 | l'harness da solo sposta i risultati a parita' di modello: motivo del braccio B con gli stessi strumenti | 7.2 | da verificare | |
| arXiv 2609.20804 | l'effetto di uno strumento dipende dal modello | 7.2 | da verificare | |
| DeepSeek V4.1, arXiv 2609.19969 | scelta del modello economico (cifre del produttore) | 7.2 | da verificare | |
| Aider Polyglot (benchmark) | esercizi dell'esperimento preliminare | 4.2 | da verificare | |

### Metodo statistico e misura (testi classici, da scegliere)

| Fonte | Per cosa la citiamo | Capitolo | Stato |
|---|---|---|---|
| Efron e Tibshirani (bootstrap) | intervalli bootstrap, bootstrap esatto | 2.6 | da scegliere |
| testo sul test t appaiato e sulla non inferiorita' | criterio con margine τ | 2.6 | da scegliere |
| Hanley e McNeil (AUROC), Brier (1950), Guo et al. (ECE) | metriche dell'esperimento preliminare | 2.7 | da scegliere |
| axe-core, Playwright (documentazione) | controlli automatici e rendering | 6.3 | da verificare (versioni) |

## Gruppo 2 — Solo per la storia del progetto (cap. 1.5, 4.1, 5)

Citare solo se il testo ne parla; verificare dopo il gruppo 1.

| Fonte | Perche' era nei documenti | Stato |
|---|---|---|
| Conductor, arXiv 2512.04388 | orchestratore appreso che emette il workflow | da verificare |
| Trinity, arXiv 2512.04695 | coordinatore minimo ottimizzato con CMA-ES | da verificare |
| FlyRoute, arXiv 2605.22057 | profili degli agenti aggiornati da un giudice | da verificare |
| Agentic Routing / OpenSquilla, arXiv 2607.11399 | routing per passo con record di addestramento | da verificare |
| ProgRouter, arXiv 2608.25992 | routing per passo appreso online | da verificare |
| Blackboard LLM, arXiv 2510.01285 | lavagna condivisa (idea non adottata) | da verificare |
| GoAgent, arXiv 2603.19677 | topologia di comunicazione fra agenti | da verificare |
| Differentiable MoA, arXiv 2605.15706 | fusione di risposte, contrasto con il routing per costo | da verificare |
| Agentic plan caching, arXiv 2506.14852 | il piano come voce di costo principale | da verificare |
| LLM-as-a-Verifier, arXiv 2607.05391 | punteggi continui dai logit | da verificare |
| CodeCRDT, arXiv 2510.18893 | scrittura concorrente con CRDT | da verificare |
| AgentRoom, arXiv 2608.23740 | cartella condivisa con prenotazioni dei file | da verificare |
| STALE, arXiv 2609.25396 | rotture d'interfaccia fra agenti paralleli | da verificare |
| Conduit (repository archiviato) | bandit che sceglie il modello per domanda | da verificare |
| Studio LangChain su Switchyard | guadagno del router piccolo rispetto alla variazione | da verificare |

## Gruppo 3 — Da non citare

Comparsi solo in elenchi di lavori «da leggere» o fuori dal perimetro della tesi. Non si verificano salvo cambi di
piano.

arXiv 2410.02506 (AgentPrune), 2503.18891 (AgentDropout), 2508.11733 (SafeSieve), 2410.11782 (G-Designer),
2608.12921 (E2-Explainer), 2509.11079 (DAAO), 2511.02755 (CoRL), 2512.21227 (routing con budget), 2510.08439
(xRouter), 2505.02279 (survey dei protocolli fra agenti), 2606.05711 (comunicazione latente).
