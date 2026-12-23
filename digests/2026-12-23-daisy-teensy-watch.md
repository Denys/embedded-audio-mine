# Daisy / Teensy Watch — 2026-12-23

## Executive summary

Due aggiornamenti qualificati: **DaisyFX v1.8.1** (repeat materiale rispetto all'alert del 22 dicembre) e **Daisy Seed 3 USB Audio Toy v0.1.0** (nuovo progetto). Nessun nuovo firmware Teensy 4.x sopra soglia. Nessuna compatibilità Daisy Field viene presunta.

Data run: **2026-12-23** (Europe/Zurich); cutoff anti-repeat: **2026-11-23**; overlap dalla scansione precedente: **2026-12-22**.

## Pre-flight / discovery audit

- **Base repository:** main verificato a abeaddf06a6296183def2c9dc8874097e1876a25; letti README, AGENTS, regole v0.3, hidden-gems protocol, common anti-repeat policy, feedback-tuning loop, prompt-evolution state, source registry, publication/selection trackers e common index.
- **Storico:** digest più recente 2026-12-22 e digest 2026-12-18; Codex weekly del 2026-12-17 e repo_feature_history.json controllati. DaisyFX era già pubblicato il 22 dicembre a v1.3.0; la ripetizione è autorizzata solo per il delta materiale v1.4.0–v1.8.1.
- **Superfici:** Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; GitHub release, compare, source e assets; Altstrument recent/version pages; Codeberg; pagine Daisy ufficiali; Synth Anatomy; SparkFun; Reddit come discovery leads.
- **Copertura:** 9 domini distinti e almeno 5 classi di fonte (forum, repository/forge, release/API, progetto personale, vendor/community pages); 4 famiglie di query (Daisy forum, PJRC, GitHub release/commit, alternative-host/version index). Candidate pool di 12 lead: DaisyFX, USB Audio Toy, D-TRK, Daisy Pod experiments, Spore, Bell, Corpsesoniq, Daisy Seed IDE, PZD, Synth_Dexed, Teensy Audio Guestbook e Seed3 bring-up.
- **Accesso:** Exa disponibile. La lettura diretta della categoria PJRC Audio Projects ha restituito CRAWL_HTTP_403; la ricerca indicizzata resta disponibile. Il thread Audio Guestbook è una discussione storica riattivata da nuovi reply, non una nuova release verificata.
- **Date:** release GitHub, tag, commit e asset verificati sulle pagine/API primarie; date d'indicizzazione e reply isolati non sono stati usati come prova di firmware nuovo.
- **Stop rule:** ulteriori query su Daisy Seed3, Teensy 4.1 e host alternativi non hanno prodotto un terzo candidato con firmware/build/licenza e delta sufficienti.
- **Source registry:** aggiornate Daisy Projects e Altstrument recent; aggiunte la pagina primaria USB Audio Toy, il relativo thread Daisy e la sezione PJRC con accesso degradato.

## 1. perspective-amplification/DaisyFX v1.8.1 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v1.8.1](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.8.1), pubblicata **2026-12-22 21:19:56 UTC**. Il release.json dichiara la data 2026-12-22 e pubblica due BIN:
  - amp: 347,416 B, SHA-256 775be7a90890794513b2e05b1ed126878ebcd7b3dffc374b29802710762c6bb6;
  - stereo: 336,440 B, SHA-256 392538ddb98a8551109c50b3ad921f7ed49633a58febf32c30d4aa645b586d64.
- **Delta che autorizza il repeat:** rispetto a v1.3.0 (già segnalata il 22 dicembre), il confronto [v1.3.0…v1.8.1](https://github.com/perspective-amplification/DaisyFX/compare/v1.3.0...v1.8.1) mostra 33 commit e 90 file cambiati. Non è un bump cosmetico:
  - v1.4.0 (21 dicembre): split blocks, con effetti mono distinti per canale L/R, protocollo v20 e chain format v2; il commit documenta test sui due build e primo risultato sul pedale.
  - v1.5.0 (22 dicembre): nuovi Filter e Detune, più Tone per il delay. Filter è un SVF con HP/LP/BP/Notch/Peak/Low Shelf/High Shelf; HP/LP possono usare due sezioni per 24 dB. Detune usa linee stereo in SDRAM, tap variabile fino a ±50 cent, delay massimo 50 ms, interpolazione Hermite a 4 punti e crossfade di 15 ms.
  - v1.6.0: metronomo/tempo LED in mono, controllo expression volume dall'app e protocollo v21.
  - v1.7.0: restore defaults e configurazione dei suoni predefiniti legata al firmware.
  - v1.8.0: cab impulse responses nel build amp, protocollo v23.
  - v1.8.1: ultimo BIN pubblicato; la release arriva dopo la revisione delle configurazioni integrate.
- **Implementazione DSP riusabile:** il cab IR usa overlap-save uniformemente partizionato, CMSIS-DSP real FFT da 128 punti e blocchi audio da 48 campioni; IR massimo 2,048 campioni (~42.7 ms a 48 kHz). La documentazione riporta 43 KB complessivi di spettri/history collocati in DTCM e misura dell'autore del 22 dicembre: **128 µs per blocco da 1 ms in DTCM**, 179 µs in RAM_D2 e 589 µs in external RAM. Il cambio IR attenua il cab per 5 ms, legge/trasforma il nuovo IR nel foreground e poi riapre il path: non è un crossfade fra due IR.
- **Build/flash:** GNU Make + ARM GNU toolchain; make PLATFORM=stereo, make PLATFORM=amp, make PLATFORM=stereo program-dfu. I font display vanno predisposti separatamente. Software GPL-3.0-or-later. Il progetto hardware [DaisyPlatform](https://github.com/perspective-amplification/DaisyPlatform) pubblica EasyEDA Pro e meccanica con CERN-OHL-S-2.0.
- **Perché vale l'esame:** unisce routing split stereo, pitch-shift/detune a buffer, filtri SVF e una convolver partitioned con placement DTCM esplicitamente misurato. È materiale concreto per un effect graph Multi-Delay, non solo una collezione di algoritmi.
- **Adattamento Multi-Delay:** valutare split blocks per catene L/R indipendenti; portare il Detune come voice wet parallela al delay; usare la convolver come riferimento per un futuro IR/early-reflection block. La misura DTCM/RAM_D2/SDRAM è utile per fissare budget di memoria e worst-case CPU prima di aggiungere effetti.
- **Caveat:** il build è per Daisy Seed e controller Perspective, non Daisy Field. Il dato di 128 µs è una misura dell'autore sul proprio pedale, non una replica indipendente; il cab IR è solo nel build amp e il path richiede DTCM, mentre external RAM peggiora molto il tempo. Nessuna compatibilità Field dichiarata.
- **Link primari:** [release v1.8.1](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.8.1), [compare v1.3.0…v1.8.1](https://github.com/perspective-amplification/DaisyFX/compare/v1.3.0...v1.8.1), [Filter source](https://github.com/perspective-amplification/DaisyFX/blob/v1.8.1/effects/filtereffect.cpp), [Detune source](https://github.com/perspective-amplification/DaisyFX/blob/v1.8.1/effects/detuneeffect.cpp), [Cab convolver](https://github.com/perspective-amplification/DaisyFX/blob/v1.8.1/effects/cabconvolver.cpp), [audio/effects architecture](https://github.com/perspective-amplification/DaisyFX/blob/v1.8.1/docs/design/audio-and-effects.md), [measurement procedure](https://github.com/perspective-amplification/DaisyFX/blob/v1.8.1/docs/measurement-check.md).

## 2. ziggurat29/daisyseed3usbaudiotoy v0.1.0 — STRONG_PASS

- **Evento verificato:** prima release [v0.1.0](https://github.com/ziggurat29/daisyseed3usbaudiotoy/releases/tag/v0.1.0), pubblicata **2026-12-21 23:37:17 UTC**; thread originale [Daisy Community Projects](https://community.daisy.audio/t/composite-usb-example-using-tinyusb-daisy-seed-usb-audio-toy/10088) del 21 dicembre. Release API conferma BIN QSPI ds3usbaudiotoy.bin (145,944 B) e build ds3usbaudiotoy-nobl.bin (99,561 B), oltre a ELF/HEX.
- **Cosa implementa:** app libDaisy per Daisy Seed 3 che sostituisce il device USB libDaisy con TinyUSB 0.21.0 e presenta **due CDC + un MIDI + un USB Audio** sullo stesso cavo. Le due CDC servono a OPL/DRO streaming e console; MIDI riceve note e SysEx per caricare sound bank; USB Audio offre playback e recording line-in/line-out e miscela il PCM host con il synth OPL3.
- **USB/audio architecture verificata nei sorgenti:** TinyUSB configurato con 2 CDC, 1 MIDI e 1 AUDIO; UAC1 stereo 16 bit/48 kHz, playback OUT e recording IN indipendenti, feedback endpoint asincrono e FIFO con target di circa 4 ms. L'audio clock del device è master; il feedback comunica al PC la velocità effettiva, mentre il FIFO assorbe la differenza fra clock host e codec. L'audio IRQ è più urgente dell'IRQ USB (priorità 0 contro 1); le callback di classe vengono completate nel main loop tramite tud_task().
- **Limite USB importante:** il codice inizializza il core integrato come **Full Speed 12 Mbit/s**, non High Speed 480 Mbit/s. Il budget dichiarato è 7 endpoint IN, 4 OUT e 4 KB FIFO; resta spazio limitato per aggiungere classi.
- **Build/flash:** git clone --recursive; Docker toolchain ARM GCC 14.2.1; ./build.sh libdaisy e ./build.sh. Il build standard è BOOT_SRAM: bootloader carica l'app da QSPI in RAM. L'autore riporta dropouts con esecuzione XIP da QSPI. Flash via ./flash.sh dfu con dfu-util oppure SWD con ST-LINK, STM32CubeProgrammer e loader Seed3. La variante no-bootloader usa il packer esterno daisypack e non è il percorso normale.
- **Hardware/target:** Daisy Seed 3, non Daisy Seed/Field legacy; non usa SDRAM e l'autore dichiara che gira anche sulla variante Seed3 da 1 MiB. Non è una nuova carrier board: è un esempio firmware sul modulo Seed3.
- **Licenza:** MIT per i file del progetto; libDaisy, ST HAL e gli altri submodule mantengono le rispettive licenze, da verificare prima di vendorizzare singoli file.
- **Perché vale l'esame:** è un esempio reale e leggibile di composite USB embedded che unisce MIDI, CDC diagnostica e audio class-compliant, con clock feedback, gestione FIFO, priorità IRQ e budget endpoint espliciti. È una base utile per pensare a un Multi-Delay con controllo MIDI, configurazione/diagnostica CDC e interfaccia audio USB.
- **Adattamento Multi-Delay:** riusare la struttura descrittori/classi e separare control plane (CDC/MIDI/main loop) dal data plane audio (IRQ/DMA). Per Daisy Field occorre prima verificare il port USB, pin/clock e compatibilità TinyUSB/libDaisy; non dichiarare il firmware Seed3 compatibile.
- **Caveat:** VID:PID 1209:000C è un test ID condiviso, dichiarato dall'autore per uso privato: non va riutilizzato in prodotti. Il device è Full Speed/UAC1 16-bit, non un'interfaccia hi-res. Il firmware conta underrun e packet miss; l'autore documenta un hub USB specifico che provoca burst di packet loss isocroni abbastanza lunghi da svuotare il buffer. La build usa un fork libDaisy integration con PR non ancora integrate: fissare i commit dei submodule prima di basare un prodotto.
- **Link primari:** [repository](https://github.com/ziggurat29/daisyseed3usbaudiotoy), [release/assets](https://github.com/ziggurat29/daisyseed3usbaudiotoy/releases/tag/v0.1.0), [USB descriptors](https://github.com/ziggurat29/daisyseed3usbaudiotoy/blob/main/src/usb/usb_descriptors.c), [TinyUSB config](https://github.com/ziggurat29/daisyseed3usbaudiotoy/blob/main/src/usb/tusb_config.h), [USB audio path](https://github.com/ziggurat29/daisyseed3usbaudiotoy/blob/main/src/usb/usb_audio.c), [flash script](https://github.com/ziggurat29/daisyseed3usbaudiotoy/blob/main/flash.sh), [license](https://github.com/ziggurat29/daisyseed3usbaudiotoy/blob/main/LICENSE).

## Candidati esclusi / HOLD

- **D-TRK v2.4.0 (22 dicembre):** la release aggiunge un build Nintendo Switch; le note dichiarano che firmware WT32-SC01 Plus e Teensy 4.1 restano invariati da v2.3.0. Non è un nuovo delta Teensy.
- **PJRC Audio Projects:** il thread Audio Guestbook è stato riportato come attivo oggi, ma è una discussione storica riattivata da reply; non è emersa una nuova release, sorgente o revisione hardware. La pagina di categoria diretta ha restituito HTTP 403 a Exa.
- **Daisy Pod experiments:** ultimi commit verificati del 30 ottobre riguardano layout/display Max for Live, non un nuovo firmware DSP.
- **Spore:** ultima release verificata v0.5.4 del 12 ottobre; nessun delta nel periodo.
- **Bell:** demo recente, ma beta/build non pubblici. **Corpsesoniq Seed3:** hardware interessante, ma firmware, sorgenti e build path pubblici ancora insufficienti.
- **Daisy Seed IDE:** progetto utile già noto, ma nessun nuovo rilascio verificato in questa finestra.

## Tracker / next-run debt

- data/published-repo-log.csv: DaisyFX aggiornato con repeat materiale v1.4.0–v1.8.1; USB Audio Toy aggiunto come nuovo STRONG_PASS.
- data/selected-projects.csv: DaisyFX reference aggiornata; USB Audio Toy aggiunto come reference eccezionale per composite USB.
- data/hidden-gems-source-registry.csv: Daisy Projects e Altstrument recent rivalidati; aggiunti USB Audio Toy, thread Daisy e sezione PJRC con stato degraded.
- data/common-anti-repeat-index.csv: aggiornato per riflettere le nuove righe canoniche e la selezione USB Toy.
- Nessuna modifica alle regole stabili o al prompt-evolution state: nessun feedback esplicito e nessuna nuova regola durevole giustificata.
- Recheck: DaisyFX solo dopo un nuovo delta DSP/architettura/misura; USB Audio Toy dopo nuovi commit o test host/USB; Bell solo con beta pubblica; Corpsesoniq solo con firmware/build source; Seed3 USB stack da rivalutare per eventuali nuovi esempi TinyUSB o classi MSC/MTP.

## TL;DR

- [DaisyFX v1.8.1](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.8.1): split stereo chains, Filter/Detune, delay Tone e cab IR partitioned; 128 µs/blocco misurati dall'autore in DTCM contro 589 µs in external RAM.
- [Daisy Seed 3 USB Audio Toy v0.1.0](https://github.com/ziggurat29/daisyseed3usbaudiotoy/releases/tag/v0.1.0): esempio TinyUSB con 2 CDC + MIDI + UAC1 playback/recording asincrono, build e BIN reali.
- **Riuso Multi-Delay:** DaisyFX per split routing/detune/convolution; USB Toy per separare MIDI/CDC control plane dall'audio USB real-time.
- **Limiti:** nessun target Daisy Field; USB Toy è Full Speed 12 Mbit/s, VID:PID solo test e hub specifici possono causare burst di packet loss; DaisyFX IR richiede DTCM.
- **Persistenza:** digest, tracker e source registry aggiornati tramite PR dedicata; esito merge e verifica da riportare solo dopo controllo remoto.
