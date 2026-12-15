# Daisy / Teensy Watch — 2026-12-15

## Executive summary

Due risultati superano la soglia: **DaisyFX v1.1.0**, come repeat materiale a meno di 24 ore dal digest precedente, e **OpenRig for ToneX One v1.5.11 / firmware v1.3.68**, come riferimento adiacente Cortex-M7 con riuso diretto per delay/freeze. DaisyFX qualifica perché aggiunge una release con asset, protocollo/configurazione sostanzialmente rivisti e misure sul pedale stereo; OpenRig qualifica per un firmware bare-metal aperto, build/flash riproducibili, test DSP e un delta esplicito su delay, freeze e Dynamic EQ.

Data di esecuzione: **2026-12-15** (Europe/Zurich); cutoff anti-repeat: **2026-11-15**; overlap: **2026-12-13**.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; README, AGENTS, regole, tracker canonici, digest Watch del 13–14 dicembre e storia Codex/portable verificati sul `main` a `a3948ac`.
- **Superfici distinte:** forum Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; release/commit GitHub; Codeberg, GitLab, SourceHut, Altstrument, Hackster, Hackaday e pagine indipendenti.
- **Copertura:** 120 slot Exa nella passata principale, più due batch indipendenti post-qualifica e confronti tag-to-tag GitHub; oltre 10 candidati plausibili.
- **Date:** fissate solo da release, commit e pagine primarie. Listing, reply recenti e date d'indicizzazione sono rimasti segnali di scoperta.
- **Stop rule:** due batch indipendenti successivi hanno prodotto OpenRig come secondo qualificato; un'ulteriore revisione dei risultati non ha prodotto un terzo evento recente sopra soglia.
- **Accesso:** Exa disponibile senza reconnect o rate limit.

## 1. perspective-amplification/DaisyFX v1.1.0 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v1.1.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.1.0), pubblicata il **2026-12-14 17:24:28 UTC**; confronto primario [v1.0.0…v1.1.0](https://github.com/perspective-amplification/DaisyFX/compare/v1.0.0...v1.1.0).
- **Delta che autorizza il repeat:** **15 commit** dopo v1.0.0. Gli effetti con buffer ora cancellano gradualmente l'audio trattenuto quando vengono lasciati, evitando che delay/reverb vecchi riappaiano al ritorno; i sound sulla stessa chain mantengono invece le tail. Protocollo v18 distingue il primo boot dopo un upload tramite marker in backup SRAM: la soglia di rifiuto CPU dell'85% vale al primo avvio, mentre una configurazione già accettata può restare fino al 92% con warning.
- **Implementazione e test:** aggiunti `effects/retainedaudio.h`, `core/config/uploadmarker.h`, esempi `load-ladder.json` e `full-pools.json`, nuovi test host per effect/factory-chain/config/store e una procedura di misura. Sul target stereo l'autore registra transizioni dry fino a **38 µs**, nessun burst audio precedente, tail preservate sulla stessa chain; la configurazione piena costruisce 25 entry con **116 KiB heap liberi**, 103 KiB usati dagli effetti e circa 29.8 MiB di RAM esterna. Release con BIN `stereo` e `amp`, più manifest e notice.
- **Hardware/licenza:** Daisy Seed/STM32H750 su piattaforma stereo e variante amp; GPL-3.0-or-later. Build GNU Make + `arm-none-eabi`, flash DFU documentato.
- **Perché vale l'esame:** combina gestione deterministica delle tail, protezione dal replay di buffer stantii e una politica di ammissione CPU che non invalida una configurazione già provata solo per variazioni di misura al boot.
- **Adattamento Multi-Delay:** separare `clear-on-leave` da `tail-preserve` per scena/chain; misurare il costo di ogni topologia dopo upload, salvare un marker di configurazione accettata e applicare due soglie (ammissione/keep). Usare **Daisy Field** come target di test dedicato, senza affermare compatibilità.
- **Caveat:** le misure sono dell'autore e sul target stereo; hardware amp non disponibile e non validato. Nessun target/build Daisy Field.

## 2. askitcommv-bit/openrig-tonex-one v1.5.11 / FW v1.3.68 — STRONG_PASS (adiacente Cortex-M7)

- **Evento verificato:** release [v1.5.11](https://github.com/askitcommv-bit/openrig-tonex-one/releases/tag/v1.5.11), pubblicata il **2026-12-14 16:19:32 UTC**, commit/tag [d3bec27](https://github.com/askitcommv-bit/openrig-tonex-one/commit/d3bec270d11c297e6f9f8dfe5465d4110adc1c0e); confronto [v1.4.96…v1.5.11](https://github.com/askitcommv-bit/openrig-tonex-one/compare/v1.4.96...v1.5.11).
- **Cosa cambia:** firmware bare-metal **v1.3.68** per i.MX RT1061/Cortex-M7. Il delay aggiunge ducking sul solo wet, feedback fino al 96% con soft limiting, mix fino al 100% e default intorno a 370 ms; la variante Dual Delay a due tap evita tap muti e dimezza circa il costo della 4-Tap Modulated. Audio Freeze diventa un pad granulare: cattura 2.7 s mono, scarta l'attacco, usa finestre Hann/WSOLA, stereo motion e crossfade al retrigger. Aggiunti Dynamic EQ a quattro bande, wet cut 12 dB/oct per delay/reverb e correzione dell'uscita bilanciata destra sfasata di un campione.
- **Implementazione e prove:** sorgenti C in `tonex-one/nam-a2/fw/`, script `build_and_boot.py`, linker dedicato e app Rust; test nuovi per delay multi-tap, freeze, Dynamic EQ, wet cuts e whammy, più sei suite di invarianti nei crate condivisi. L'autore riporta il freeze granulare a **8–16% CPU medio, 21% massimo** sul pedale. Il percorso di installazione prova prima il firmware in RAM, esegue backup, poi installa; gli asset Windows/macOS/Android hanno SHA-256.
- **Hardware/licenza:** hardware commerciale TONEX ONE, firmware indipendente non ufficiale; repository MIT. Nessun PCB aperto perché il target hardware è esistente.
- **Perché vale l'esame:** è un riferimento raro in cui DSP, firmware, controller, recovery e test convivono; il delta delay/freeze è direttamente trasferibile come architettura, anche se non come port drop-in.
- **Adattamento Multi-Delay:** portare il rilevatore/envelope del ducking nel wet path lasciando intatto il feedback; aggiungere guardia soft sopra la zona di auto-oscillazione; offrire 2-tap/4-tap con budgeting CPU esplicito; usare il freeze granulare come modalità separata del buffer lungo. Validare il port su **Daisy Field** con callback, SDRAM e transitori misurati.
- **Caveat:** non è Daisy né Teensy; i.MX RT1061 e mappa memoria differiscono dallo STM32H750. Le misure sono dell'autore; il flash custom può invalidare garanzia o bloccare il pedale, quindi non è una raccomandazione di installazione.

## HOLD / rejected

- **PZD v4.3.1, MusicBrain fw-0.5.122:** nessuna release successiva a quella già pubblicata.
- **LILLA v7.8.1:** era già disponibile prima della scansione precedente e il delta resta incrementale; nessun nuovo evento che giustifichi un repeat.
- **TouchBends v0.9.1:** release del 19 novembre già tracciata e dentro il blocco anti-repeat; nessun nuovo delta.
- **open-stomp effect SDK:** merge del 12 dicembre, precedente all'overlap; note dichiarano build 75 non ancora flashata. Mantenuto come recheck, non riempitivo retroattivo.
- **p4-teensy-audio:** commit principale del 9 novembre, fuori cutoff, e target ESP32-P4 non Teensy.
- **Forum Daisy/PJRC:** thread correnti erano supporto o resurfacing senza nuovo artifact verificato.

## Analysed resources

Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; GitHub release/commit search; Codeberg; GitLab; SourceHut; Altstrument; Hackster; Hackaday; DaisyFX; OpenRig; PZD; MusicBrain; LILLA; TouchBends; open-stomp; p4-teensy-audio; DaisySeedProjects; RFID Interactive Music System; LOOM; MicroDexed-touch; current forum audio threads.

## Tracker updates

- `data/published-repo-log.csv`: DaisyFX aggiornato come repeat materiale v1.1.0; OpenRig aggiunto come STRONG_PASS adiacente.
- `data/selected-projects.csv`: OpenRig aggiunto come riferimento eccezionale per delay/freeze/recovery Cortex-M7.
- `data/common-anti-repeat-index.csv`: righe canoniche aggiornate con blocco fino al **2027-01-14**, salvo delta materiale.
- `data/prompt-evolution-state.yaml`: scan, overlap/cutoff, selezioni, recheck e debt aggiornati.
- `rules/hidden-gems-source-registry.csv`: DaisyFX verificato su v1.1.0; OpenRig registrato come sorgente primaria attiva.

## Prompt improvement for next run

- **Migliorato:** la corsia post-qualifica ha trovato un riferimento adiacente con riuso concreto, senza diluire il focus Daisy/Teensy.
- **Debole:** entrambe le evidenze prestazionali sono misure dell'autore; manca una replica indipendente e manca il port Field.
- **Regola proposta:** per target adiacenti, richiedere contemporaneamente sorgente/build/licenza, almeno un delta DSP verificabile nel diff, test o misura sul target e una mappa di adattamento concreta verso Daisy/Teensy.
- **Recheck:** DaisyFX e OpenRig bloccati fino al 2027-01-14 salvo release/hardware/measurement o architettura materiale.
- **Field:** Daisy Field resta il riferimento di adattamento, non una compatibilità dichiarata.

## Questionnaire

1. Vuoi mantenere target Cortex-M7 adiacenti come OpenRig solo quando il delta è direttamente trasferibile al Multi-Delay?
2. Preferisci che i prossimi digest separino sempre misure dell'autore da repliche indipendenti in una riga dedicata?
3. Per il Multi-Delay, ha priorità il ducking wet-only o la gestione tail/clear tra scene?
4. Vuoi promuovere open-stomp soltanto dopo il primo test hardware o già su una release SDK stabile?
5. Per Daisy Field, preferisci una matrice minima obbligatoria: callback, SDRAM, underrun, transiente e long soak?
6. I riferimenti su hardware commerciale con firmware aperto devono restare nel digest principale o in una sezione adiacente?

## TL;DR

- **DaisyFX v1.1.0 (14 dicembre):** [release](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.1.0) con tail preservate/clear dei buffer, protocollo v18, soglie CPU 85/92% e misure sul pedale stereo.
- **OpenRig v1.5.11 / FW v1.3.68 (14 dicembre):** [release](https://github.com/askitcommv-bit/openrig-tonex-one/releases/tag/v1.5.11) con delay ducking wet-only, feedback 96% protetto, dual-delay più leggero e freeze granulare misurato.
- **Riuso più utile:** per Multi-Delay, combinare tail policy di DaisyFX con ducking/CPU tiering di OpenRig; adattamento da verificare su Daisy Field.
- **Limiti:** nessun build Field; misure degli autori, amp DaisyFX non provato e OpenRig su hardware TONEX/i.MX RT1061.
- **Persistenza:** PR principale [#74](https://github.com/Denys/embedded-audio-mine/pull/74) fuso; digest e tracker canonici verificati su `main` al commit `72fe704`.
