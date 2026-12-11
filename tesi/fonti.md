# Registro delle fonti della tesi

Una riga per fonte. Una fonte entra nella tesi solo con stato **verificato**: aperta la fonte primaria, controllata
l'affermazione che le attribuiamo, annotato dove lo dice. Le righe ancora da verificare riportano ipotesi di lettura dai documenti del progetto. Per le righe verificate vale la formulazione accanto al riferimento puntuale.

Stati: `da verificare` · `verificato` · `diverso` (la fonte dice altro: annotare cosa) · `non trovato`.
La colonna «Letta da Vincenzo» segna i lavori centrali da leggere davvero, non solo da controllare.
Lo stile della bibliografia si decide con il modello del corso; i campi bibliografici si completano in verifica.

Divisione del 5 dic 2026 (sessione indice, [F4]): 53 identificativi arXiv nei documenti di progetto, piu' le fonti
senza identificativo.

## Gruppo 1 — Servono ai capitoli 2-3, 6-7 (verificare per primi)

Blocco 1 di 3 chiuso l’11 dicembre 2026. Delle 15 voci esaminate, 13 sono verificate. Per le altre due, «chiusa con limite» indica quale affermazione si può sostenere e quale prova riesaminare durante la stesura. Le caselle nella colonna «Stato» riguardano il controllo della fonte. La lettura personale ha una colonna distinta.

### Generazione di siti e benchmark

| Fonte | Affermazione controllata e punto della fonte | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| WebGen-Bench, Lu et al. | I casi di prova specificano azione e risultato atteso. In Orc i tre compiti selezionati sono 000098, 000040 e 000058. Gli script di Orc riprendono i casi originali. La scheda degli autori indica MIT per i dati. [Articolo, §3.2](https://arxiv.org/html/2505.03733v2#S3.SS2) · [Scheda, License](https://huggingface.co/datasets/luzimu/WebGen-Bench) · [Selezione e riuso in Orc, §§2 e 6](../docs/PROTOCOLLO.md) | 3.3, 6.1 | ☑ verificato | ☐ sì |
| ArtifactsBench, Zhang et al. | Gli autori pubblicano compiti con checklist e risposte dei modelli. Orc seleziona 842 e 684 e forma le proprie coppie di calibrazione dalle risposte pubblicate. CC BY 4.0 figura nel repository GitHub usato. [Articolo, abstract](https://arxiv.org/abs/2507.04952v2) · [LICENSE, riga 5 della revisione usata per le coppie](https://github.com/Tencent-Hunyuan/ArtifactsBenchmark/blob/88c968b87e150e63de7660937e6dcfb8e7d643cf/LICENSE#L5) · [Compiti](../campaigns/r1_compiti.toml) · [Coppie, campi commit e main](../campaigns/r1_coppie.json) | 3.3, 6.1, 6.6 | ☑ verificato | ☐ sì |
| WebGen-Agent, Lu et al., arXiv 2509.22644 | L’agente modifica il sito in più passaggi usando descrizioni e punteggi ricavati da schermate e prove dell’interfaccia. Per il confronto con Orc è citabile il ciclo esecuzione–osservazione–correzione. [Articolo, tabella 2 e appendice D](https://arxiv.org/html/2509.22644) | 3.3, 3.5 | ☑ verificato | ☐ sì |
| Design2Code, Si et al. | Accordo **fra annotatori umani**, misurato con il κ di Fleiss. Con cinque annotatori vale 0,46 nel confronto fra due pagine generate. Nel confronto diretto con l’originale vale 0,32 per la sostituibilità e 0,26 per la preferenza. La precedente attribuzione all’accordo modello–persona era errata. [Articolo, appendice F](https://arxiv.org/html/2403.03163v3#A6) | 3.4 | ☑ verificato (corretto) | |
| Visual Aesthetic Benchmark, Feng et al. | Su immagini d’arte, fotografia e illustrazione, il sistema migliore individua sia la migliore sia la peggiore in tutti e tre gli ordinamenti nel 26,5% dei compiti. Gli esperti raggiungono il 68,9%. [Articolo, abstract](https://arxiv.org/abs/2605.12684) | 3.4 | ☑ verificato | |
| WebDevJudge, Li et al. | Nel confronto principale a coppie, GPT-4.1 concorda con il riferimento esperto nel 70,34% dei casi. È il risultato di quel modello in quella configurazione. La tabella riporta esiti diversi per altri giudici. [Articolo, tabella 3, Average/Pair, e commento Result](https://arxiv.org/html/2510.18560v3) | 3.4 | ☑ verificato (precisato) | ☐ sì |
| BigCodeArena, Zhuo et al. | Le persone eseguono il codice, possono interagire con il risultato ed esprimono una preferenza fra due risposte. [Articolo, abstract](https://arxiv.org/abs/2510.08697v3) | 3.4 | ☑ verificato | |
| WebDev Arena / Design Arena | WebDev Arena raccoglie voti su due applicazioni e stima la forza relativa dei modelli con il metodo Bradley–Terry. Design Arena pubblica una distinta classifica Website. Il protocollo di Orc registra circa +15 punti per Kimi K3.1 Pro rispetto a DeepSeek V4.1 Flash. Il valore compare nel protocollo del 2 novembre 2026 (revisione `96a43bc`). La [copia del 26 ottobre](https://web.archive.org/web/20261026104000/https://www.designarena.ai/leaderboard?board=website&section=website) incorpora punteggi complessivi e fullstack. Nella [copia del 4 novembre](https://web.archive.org/web/20261104144009/https://www.designarena.ai/leaderboard/) la tabella incorporata `subcategoryBoards`, categoria `website`, sottocategoria `general-purpose`, riporta 1331 per `kimi-k3.1-pro` e 1305 per `deepseek-v4-1-flash-1017` (+26). Rimane da verificare il divario nella categoria Website complessiva alla data della scelta. Citare la cifra solo come informazione fornita al pianificatore di Orc. [WebDev Arena, How It Works e classifica](https://arena.ai/blog/webdev-arena) · [Design Arena, Website](https://intelligence.ai/leaderboard/code/website) · [Cronologia delle modifiche](https://intelligence.ai/changelog) · [Protocollo, §0](../docs/PROTOCOLLO.md) | 3.4, 7.2 | chiusa con limite · riesame §§3.4 e 7.2 | |
| Vibe Design Arena, Datapoint AI | La scheda dichiara 60 siti, tutte le 1.770 coppie, 30 voti per coppia e licenza CC BY 4.0. Nell’estratto usato da Orc ci sono 60 siti e 1.770 coppie distinte. La somma dei voti per A e B è 30 in 1.631 coppie e da 10 a 29 nelle altre 139. Per i risultati usare i totali effettivi. La causa dello scarto resta indeterminata. [Scheda, Dataset Summary, Subsets e License](https://huggingface.co/datasets/datapointai/vibe-design-arena) · Copia locale: `campaigns/data/vibe/estratto/coppie.json`, campi `votes_a` e `votes_b`. | 6.7 | ☑ verificato (precisato sui dati) | |

### Giudizio con modelli e accordo

| Fonte | Affermazione controllata e punto della fonte | Capitolo | Stato | Letta da Vincenzo |
|---|---|---|---|---|
| Zheng et al., MT-Bench | Nel giudizio a coppie l’ordine di presentazione può influire sulla scelta. La tabella 5 distingue S1, che comprende i pareggi e tratta le incoerenze come pareggi, da S2, che conserva i voti con un vincitore. [Articolo, tabella 5 e relativa didascalia](https://arxiv.org/html/2306.05685v4) | 2.4, 6.6 | ☑ verificato | ☐ sì |
| Thakur et al. | Nei loro esperimenti giudici con percentuali di accordo simili si distinguono meglio usando il π di Scott, che tiene conto dell’accordo atteso per caso. [Articolo, figura 1 e appendice F](https://arxiv.org/html/2406.12624v6) | 2.5, 6.6 | ☑ verificato | |
| Shi et al. | Su MTBench, quando le risposte hanno qualità vicina, cambia più spesso il vincitore invertendo l’ordine. La tendenza a favorire una specifica posizione varia anche con il giudice. [Articolo, appendice D.1, figura 5](https://arxiv.org/html/2406.07791v9) | 2.4 | ☑ verificato (precisato) | |
| William A. Scott (1955), *Reliability of Content Analysis: The Case of Nominal Scale Coding* | Identificati autore, titolo, rivista e pagine (321–325). L’editore richiede accesso al testo. Resta da localizzare nell’originale la definizione di π e dell’accordo atteso dalle frequenze aggregate dei due annotatori. Nel frattempo la formula è consultabile in Thakur et al., appendice F. [Scheda dell’articolo](https://doi.org/10.1086/266577) · [JSTOR](https://www.jstor.org/stable/2746450) · [Fascicolo Oxford](https://academic.oup.com/poq/issue/19/3) · [Richiesta di copia tramite la biblioteca UNICAM](https://biblioteche.unicam.it/servizi/fornitura-articoli-parti-libro) | 2.5 | chiusa con limite · riesame §§2.5 e 6.6 | |
| Klaus Krippendorff (2011), *Computing Krippendorff’s Alpha-Reliability*, bibliografia aggiornata nel 2013 | A p. 1, α = 1 − disaccordo osservato / disaccordo atteso. Per categorie ordinate la distanza dipende dalle frequenze dei ranghi compresi fra i due giudizi. Definizione a p. 6 ed esempio numerico a p. 8. [Testo dell’autore, University of Pennsylvania](https://www.asc.upenn.edu/sites/default/files/2021-03/Computing%20Krippendorff%27s%20Alpha-Reliability.pdf) | 2.5 | ☑ verificato | |
| Sophie Vanbelle e Adelin Albert (2008), *A bootstrap method for comparing correlated kappa coefficients* | Per confrontare due κ sugli stessi soggetti si estraggono soggetti con reinserimento e si ricalcolano entrambi i coefficienti e la differenza sul medesimo campione. Il §2 riprende il metodo di McKenzie et al., il §3 lo estende a più κ. L’applicazione a π è un adattamento di Orc. [Testo degli autori, §§2–3](https://orbi.uliege.be/bitstream/2268/2259/1/Pre-print.pdf) · [Articolo pubblicato](https://doi.org/10.1080/00949650701410249) · [Protocollo, §6](../docs/PROTOCOLLO.md) | 2.5, 6.6 | ☑ verificato | |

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
