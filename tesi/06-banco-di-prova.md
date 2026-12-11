# 6. Il banco di prova: come si misura la qualita'

<!-- Fonti principali: `docs/PROTOCOLLO.md` §2 e §6-7, `docs/TESI_master.md` §5.12. -->

## 6.1 Scelta dei compiti
<!--
- Fonti WebGen-Bench e ArtifactsBench, licenze, commit delle copie; pre-filtri; regola di completezza; sorteggio con
  seme 20261021; ordine registrato. ▣ Tabella dei 5 compiti e dei compiti scartati con il motivo (PROTOCOLLO §2).
- Esclusi giochi e compiti non verificabili: limite dichiarato.
-->

## 6.2 Il prompt uguale per tutti
<!-- Testo del compito, cornice comune, contratto delle rotte, data-testid, datetime-local (`webprompt.py`, `campaigns/r1_prompt/`). -->

## 6.3 Esecuzione e rendering senza rete
<!--
- Immagine renderer, tre larghezze (375, 768, 1440), screenshot tagliati a 4000 px.
- Controlli automatici: errori JavaScript, ∑ sbordo `scrollWidth > clientWidth + 1`, axe-core critical/serious.
- Ripetibilita' verificata (TESI_master §5.12 punto 3).
-->

## 6.4 «Funziona»
<!--
- Script d'interazione per compito, scritto prima; passi dipendenti; passi non valutabili.
- ∑ funziona = passi superati / passi valutabili × 100; 0 se il sito non parte. Esempio: B su 000040, 14 su 18 = 77,8.
- «Funziona-server»: test diretti sulle rotte. Taratura: 0 sul sito vuoto, 100 sul riferimento.
-->

## 6.5 «Piace»: il giudice a coppie
<!-- GPT-6.1 Sol via Codex CLI, cieco, due ordini, ∑ media; metadati registrati (TESI_master §5.12 punto 5). -->

## 6.6 Validazione del giudice con voti umani (R1.10)
<!-- In stesura collegare il π usato qui alla definizione del §2.5. Per la formula citare Thakur et al., appendice F. Riesaminare Scott (1955) se nel frattempo è disponibile il testo integrale. -->
<!--
- Regola scritta prima dei voti (PROTOCOLLO §6): ∑ π, ∑ Δ = π(giudice-umani) − π(umani-umani), bootstrap su 10.000
  ripescaggi, soglie. ▣ Tabella dell'esito.
- Esito non conclusivo per dati insufficienti (3 votanti utili, 44 coppie in comune); riclassificazione decisa DOPO
  aver visto i numeri: dirlo esplicitamente.
-->

## 6.7 Prova su Vibe Design Arena (R1.12)
<!--
- ∑ riferimento umano = media di m/n; ∑ Δ = accordo del giudice − riferimento. Esito: 0,507 contro 0,637, Δ −0,130
  → giudice non accettato, «piace» secondaria e descrittiva. Limiti dichiarati (PROTOCOLLO §6).
-->

## 6.8 I margini τ
<!-- τ_funziona = 10 e τ_piace = 1, con motivazioni e limiti (PROTOCOLLO §7). -->
