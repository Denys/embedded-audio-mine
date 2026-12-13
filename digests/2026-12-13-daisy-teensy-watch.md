# Daisy / Teensy Watch — 2026-12-13

## Executive summary

Cinque aggiornamenti superano la soglia: **DaisyFX v0.7.0**, **PZD Groovebox v4.2.0**, **LILLA v7.8.0**, **MusicBrain fw-0.5.122** e **TŒRN firmware 3.05**. I primi quattro sono repeat entro 30 giorni, autorizzati solo perché introducono delta materiali verificati: architettura di catene e configurazioni, USB audio/editor bidirezionale, doppia granularità del blocco audio e correzione misurata di un filtro Korg-35. TŒRN non è bloccato e aggiunge un trasmettitore MIDI clock ancorato all'hardware GPT2.

Data di esecuzione: **2026-12-13** (Europe/Zurich); cutoff anti-repeat: **2026-11-13**; overlap dall'ultima scansione riuscita: **2026-12-09**.

## Previous questionnaire feedback applied

None recorded. Nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; README, AGENTS, regole correnti, tracker canonici, digest Watch del 9 dicembre e storia Codex/portable-weekly verificati sul `main` a `dfd8609`.
- **Superfici distinte:** forum Electro-Smith Daisy Projects/Examples; PJRC Audio Projects e thread correlati; release/commit GitHub; Altstrument e host alternativi emersi dalle comunità.
- **Copertura:** 160 slot Exa in query separate, oltre a confronti GitHub tra tag/commit e lettura diretta di sorgenti, build, licenze e asset; più di 15 candidati plausibili.
- **Date:** fissate soltanto su release, commit e file primari. Reply recenti, listing e date dell'indice non sono stati trattati come nuovi firmware.
- **Stop rule:** dopo i primi candidati qualificati sono state eseguite due corsie aggiuntive indipendenti (forum e repository oscuri Daisy/Teensy); non hanno prodotto un sesto candidato con evento post-overlap verificato.
- **Accesso:** Exa disponibile senza reconnect o rate limit.
- **Registry:** ispezionato; nessuna nuova pagina dinamica necessaria per questa pubblicazione.

## 1. perspective-amplification/DaisyFX v0.7.0 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v0.7.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v0.7.0), pubblicata il **2026-12-12 15:23:56 UTC**.
- **Delta che autorizza il repeat:** rispetto alla v0.1.0 pubblicata il 6 dicembre, il confronto mostra **98 commit** e una nuova architettura: catene di effetti descritte in JSON, compiler `chainc.py`, record binari, configurazioni caricabili, storage QSPI a slot con CRC, protocollo di controllo v5 e test host estesi.
- **Implementazione:** alberi serie/parallelo composti da effetti primitivi, valori fissi, macro e mapping condizionali/reciproci; cinque compound storici sono diventati factory chain senza classi dedicate. Il formato conserva type key, ID e range per caricare i preset esistenti.
- **Build/flash/test:** GNU Make C++20 per `PLATFORM=stereo` e `PLATFORM=amp`, `BOOT_SRAM`, flash DFU tramite bootloader Daisy. La release contiene due BIN, notice e manifest. Le catene sono coperte da host test e dichiarate accettate all'ascolto sul pedale.
- **Hardware/elettronica:** Daisy Seed su hardware DaisyPlatform; firmware GPL-3.0-or-later, hardware companion CERN-OHL-S-2.0.
- **Perché vale l'esame:** è una separazione pulita fra primitive DSP, descrizione del grafo, persistenza e UI/protocollo: riutilizzabile senza duplicare classi per ogni combinazione.
- **Adattamento Multi-Delay:** descrivere linee, filtri e rami feedback in un formato dichiarativo; compilare una configurazione di fabbrica e validare a runtime budget, ID e range. Provare il port su **Daisy Field** come target di riferimento, ma il repository non offre build o mapping Field.
- **Caveat:** nessuna misura pubblica di worst-case callback, latenza o memoria per catene arbitrarie; l'ascolto hardware è dell'autore e non sostituisce test indipendenti.
- **Fonti:** [repository](https://github.com/perspective-amplification/DaisyFX), [release](https://github.com/perspective-amplification/DaisyFX/releases/tag/v0.7.0), [chain design](https://github.com/perspective-amplification/DaisyFX/blob/v0.7.0/docs/design/chains.md), [JSON format](https://github.com/perspective-amplification/DaisyFX/blob/v0.7.0/docs/design/chain-json.md), [build/validation](https://github.com/perspective-amplification/DaisyFX/blob/v0.7.0/docs/design/build-and-validation.md).

## 2. Peteranthony1st/PZD-Daisy-Pod-Groovebox v4.2.0 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v4.2.0](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.2.0), pubblicata il **2026-12-09 19:14:26 UTC**.
- **Delta che autorizza il repeat:** sette commit dopo v4.0.8 aggiungono un editor Web completo, USB Audio/MIDI/MSC proprietario e integrazione song/scene/performance; non è un ritocco UI.
- **Implementazione:** editor bidirezionale per tutti gli engine, tastiera/pad/accordi, griglia song e scene; firmware USB composito 48 kHz stereo 24 bit con pacchetti OUT esattamente da 48 frame e ingresso adattivo da 47/48/49 frame; modalità mass-storage separata per la SD e PID distinti.
- **Build/flash:** sorgenti Make/libDaisy; release con bootloader, `main.bin`, editor, guide ed SD template. Flash da unità USB o SD dopo provisioning del bootloader.
- **Hardware/elettronica:** Daisy Pod; licenza PolyForm Noncommercial 1.0.0.
- **Perché vale l'esame:** concentra controllo, audio USB, MIDI e accesso SD nello stesso firmware, con un editor che usa lo stato reale del dispositivo.
- **Adattamento Multi-Delay:** adottare endpoint USB separati per editor/MIDI/audio e un protocollo unico per parametri, preset e stato; verificare il controllo del fill del ring prima di riusare il trasporto.
- **Caveat:** release dichiarata “active testing”; nessuna misura indipendente di jitter, fill del ring, late block o stress simultaneo editor+audio+SD. Nessun target Field.
- **Fonti:** [repository](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox), [release](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.2.0), [USB device](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.2.0/src/usb_device.cpp), [design](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.2.0/DESIGN.md).

## 3. SandroGrassia/Lilla_Audio_Sampler v7.8.0 — PASS (repeat materiale)

- **Evento verificato:** release [v7.8.0](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.8.0), pubblicata il **2026-12-09 23:26:30 UTC**.
- **Delta che autorizza il repeat:** rispetto a v7.7.1 introduce due build reali dello stesso firmware: **128 campioni / 2,90 ms** e **64 campioni / 1,45 ms**; il confronto comprende cinque commit, due HEX e adeguamenti a player, delay, sampler, routing e regression fixture.
- **Implementazione/build:** due environment PlatformIO `lilla_128` e `lilla_64`, entrambi Teensy 4.1/600 MHz, differenziati da `AUDIO_BLOCK_SAMPLES`; asset HEX e guide inclusi. Licenza GPL-3.0-only.
- **Perché vale l'esame:** rende esplicito il trade-off fra granularità del controllo/latenza e overhead, invece di nasconderlo in una costante locale.
- **Adattamento Multi-Delay:** costruire due profili di block size e confrontare modulazione, tap-tempo, memoria e picchi CPU sullo stesso scenario; su Daisy Field sarebbe un esperimento di porting, non compatibilità dimostrata.
- **Caveat:** la release non pubblica misure A/B di CPU, underrun, SD throughput o latenza end-to-end, né prova di ascolto indipendente della variante 64.
- **Fonti:** [repository](https://github.com/SandroGrassia/Lilla_Audio_Sampler), [release](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.8.0), [release notes](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/v7.8.0/docs/release-notes-7.8.0.md), [PlatformIO](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/v7.8.0/platformio.ini).

## 4. MarkWestbroek/MusicBrain fw-0.5.122 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [fw-0.5.122](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.122), pubblicata il **2026-12-12 22:35:43 UTC**.
- **Delta che autorizza il repeat:** la pubblicazione precedente riguardava la scheda analogica VCF8; questa è una release firmware Teensy 4.1 con HEX e una correzione DSP misurata, quindi un nuovo valore d'implementazione.
- **DSP:** il drive è stato spostato prima del filtro; la tanh nella retroazione torna a pendenza unitaria e la risonanza massima usa K=2,15. Nel test WASM l'auto-oscillazione inizia circa a 0,93 e, a risonanza 1, misura 0,999× la cutoff e RMS 0,27, coerente con il riferimento ngspice ≈0,29. La kernel TPT/ZDF a 2× oversampling è condivisa da modulo MS-20, sampler e tape-strip.
- **Build/flash:** asset `mmb-fw-0.5.122.hex` da 5,3 MB, Teensy Loader o editor Web; sorgente MIT.
- **Perché vale l'esame:** mostra una verifica utile tra modello analogico, implementazione WASM e firmware sul medesimo kernel, correggendo un errore strutturale della non linearità nel loop.
- **Adattamento Multi-Delay:** collocare drive e saturatore in punti distinti del feedback, poi verificare frequenza e soglia dell'auto-oscillazione in host/WASM prima del target; il filtro può diventare tone/shaper nel bus di feedback.
- **Caveat:** la stessa sorgente stima 64 `tanh` per frame per otto voci×quattro canali, circa 25–50% CPU su Teensy 4.1; le misure pubblicate sono dell'autore e non una validazione indipendente hardware.
- **Fonti:** [repository](https://github.com/MarkWestbroek/MusicBrain), [release](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.122), [kernel Korg35](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.122/firmware/lib/mmb-dsp/mmb_dsp/korg35.h).

## 5. Soundpauli/TŒRN firmware 3.05 — STRONG_PASS

- **Evento verificato:** commit [a7eea63e](https://github.com/Soundpauli/toern/commit/a7eea63e27b1f65cc2c2cbe40341365c7e13057e) del **2026-12-09 11:35:12 UTC**, con due HEX firmware 3.05.
- **Implementazione:** il clock MIDI 0xF8 non passa più dal timer PIT condiviso: GPT2 a 24 MHz genera direttamente il byte sulla pin 35, con coda real-time prioritaria, coda normale da 512 byte e guard window che impedisce a note/CC di occupare UART vicino al tick. Start/Continue e UI BPM/clock sono stati riallineati.
- **Build/hardware:** PlatformIO per Teensy 4.1/SGTL5000, varianti standard e Modulr; firmware software MIT, hardware CC BY-NC 4.0.
- **Perché vale l'esame:** è un esempio concreto di separazione fra traffico musicale normale e deadline del clock, spostata su periferica hardware invece di affidarsi al scheduling generale.
- **Adattamento Multi-Delay:** usare una coda real-time separata per clock/transport e misurare l'errore del tick sotto carico DSP/UI; utile per tap-tempo, divisioni e cambio scena del delay.
- **Caveat:** soluzione fortemente legata a IMXRT1062, LPUART5 e pin mux del TŒRN; i test verificano la logica, ma il commit non pubblica istogrammi di jitter su analizzatore.
- **Fonti:** [repository](https://github.com/Soundpauli/toern), [commit](https://github.com/Soundpauli/toern/commit/a7eea63e27b1f65cc2c2cbe40341365c7e13057e), [PlatformIO](https://github.com/Soundpauli/toern/blob/a7eea63e27b1f65cc2c2cbe40341365c7e13057e/platformio/platformio.ini), [licenza](https://github.com/Soundpauli/toern/blob/a7eea63e27b1f65cc2c2cbe40341365c7e13057e/LICENSE).

## HOLD / rejected

- **deemonoise/D-TRK v2.2.3:** migliora l'editing fine degli envelope a pochi millisecondi, ma il delta resta una correzione di quantizzazione UI e non giustifica un nuovo alert.
- **Daisy Community Garden:** nuova superficie utile, ma è un indice/core manufacturer e resta `FOUNDATION_UPDATE`; non sostituisce un progetto community verificato.
- **Ninety-Days/DaisyPodUsbAudio:** l'ultimo commit corregge soltanto la documentazione 400/480 MHz; esplicitamente non cambia il firmware o la release.
- **neilalbrock/daisy-pod e maxmakesmagic/voicechanger:** progetti tecnicamente interessanti, ma gli ultimi commit verificati sono di ottobre e settembre; nessun evento post-overlap.
- **Forum Daisy/PJRC:** i risultati più recenti erano listing, reply o richieste senza nuovo artifact firmware datato.

## Analysed resources

Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; GitHub release/commit search; DaisyFX; PZD Groovebox; LILLA; MusicBrain; TŒRN; D-TRK; Daisy Community Garden; DaisyPodUsbAudio; neilalbrock/daisy-pod; voicechanger; DaisyPodUsbAudio; O_C-Phazerville; EtherAudio; Codeberg; SourceHut; GitLab; Altstrument.

## Tracker updates

- `data/published-repo-log.csv`: cinque record aggiornati e bloccati fino al **2027-01-12** salvo ulteriore delta materiale.
- `data/selected-projects.csv`: invariato; DaisyFX, TŒRN e MusicBrain hanno già anchor selezionati, mentre PZD e LILLA non richiedono una nuova eccezione.
- `data/common-anti-repeat-index.csv`: cinque righe daily rigenerate dalle fonti canoniche.
- `data/prompt-evolution-state.yaml`: scan, cutoff/overlap, selezioni e recheck aggiornati.

## Prompt improvement for next run

- **Migliorato:** confronto esplicito tag-to-tag/commit e separazione fra nuove feature UI, architettura riusabile e misura DSP.
- **Debole:** PZD e LILLA non pubblicano ancora timing/underrun A/B indipendenti; TŒRN non pubblica una distribuzione di jitter.
- **Regola proposta:** per un repeat su block size, USB o clock, richiedere asset flashabile più almeno una delle tre prove: test deterministico, misura temporale o validazione hardware esplicita.
- **Recheck:** tutti e cinque bloccati fino al 2027-01-12 salvo nuovo delta materiale; D-TRK solo con DSP/storage/hardware/measurement delta.
- **Field:** resta il target di riferimento per prove di adattamento; nessuno dei cinque contiene una build Field verificata.
