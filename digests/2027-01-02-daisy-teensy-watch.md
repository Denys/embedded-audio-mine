# Daisy / Teensy Watch — 2 gennaio 2027

**Run locale:** 02/01/2027, Europe/Zurich. **Cutoff anti-repeat:** 03/12/2026. **Main di partenza:** `d0cbde57ac163d2b67dccb0e5c9c57652ed77b56`.

## Executive summary

Due aggiornamenti qualificati: **PZD Daisy Pod Groovebox v4.3.6** e **Corrode per Daisy Patch Init**. PZD aggiunge un trasporto tape-style a livello dell'intero progetto e loop audio da 38,4 secondi. Corrode chiarisce la licenza del firmware da GPL-3.0 a MIT e separa hardware CERN-OHL-S-2.0 da faceplate/brand riservati.

PZD era già stato pubblicato il 31 dicembre, ma non era entrato nel digest del 1 gennaio; viene recuperato come repeat materiale. Corrode è stato individuato tramite Altstrument e verificato sul repository GitHub trasferito a `butteranvil/corrode`. Nessun altro candidato ha superato il gate.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza è stata inferita. Esecuzione schedulata non-interattiva: questionario non allegato.

## 1. PZD Daisy Pod Groovebox v4.3.6 — tape transport e loop da 38,4 s

**Lane: STRONG_PASS · repeat materiale autorizzato**

- [Repository](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox)
- [Release v4.3.6](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.3.6)
- [Commit f854edc](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/f854edca3a281ee815d76e509e5a027a94fcfd60) — 31/12/2026 08:24:06 UTC
- [TapeReel implementation](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/tape_reel.h)
- [Looper buffer/playhead](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/looper_layer.h)
- [Audio callback and SDRAM allocation](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/main.cpp)
- [Performance format and migration](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/performance_store.cpp)

### Delta verificato

**Trasporto tape-style sull'intero progetto**

- Global Speed ora va da −12 a +12 semitoni, quindi da 0,5× a 2×.
- L'encoder esegue scrub continuo; B1 afferra/rilascia il nastro, B1 tenuto riavvolge e B2 tenuto avanza rapidamente.
- La variazione di velocità coinvolge loop audio, MIDI, motori di sintesi e clock: il progetto si muove come un unico trasporto.
- `src/tape_reel.h` implementa un modello block-rate con componente motore e componente manuale. Parametri dichiarati nel sorgente: transizione motore 0,35 s, winding 4×, 75 ms di nastro per detent, smoothing manuale 70 ms, presa del motore 60 ms e hold 200 ms.
- Il cambio di velocità non è time-stretching: pitch e durata cambiano insieme, come su un registratore a nastro.

**Loop più lunghi e memoria**

- Ogni traccia audio arriva a 38,4 s a 48 kHz, stereo, 16 bit.
- `main.cpp` usa buffer SDRAM `int16_t` da 1.843.200 campioni per canale e quattro layer. Solo i buffer principali occupano circa **28,1 MiB**; il backup Undo condiviso aggiunge circa **7,0 MiB**.
- La conversione da float a 16 bit permette di raddoppiare la durata mantenendo il budget dei buffer precedente.
- `looper_layer.h` usa un playhead `double`: oltre 2²⁰ campioni, un float perde risoluzione frazionaria e può far slittare un loop rispetto al beat a velocità prossime a 1×.
- Il formato performance v18 memorizza i buffer 16 bit; i salvataggi v11–v17 in float vengono convertiti in lettura. Firmware precedenti rifiutano i file v18.

### Build, flash e hardware

- Target documentato: **Daisy Pod / STM32H750**, non Daisy Field.
- Il Pod usa SDRAM per loop ed effetti, QSPI esterna per il firmware e microSD FAT32 per performance e sample.
- Build: clone con submodules, compilazione di libDaisy e DaisySP/DaisySP-LGPL, quindi `make` in `src/`.
- Flash: `main.bin` via USB virtual drive o SD FAT32 con bootloader v6.4; il release include anche il bootloader.
- Asset verificati nella release: `main.bin` 1,5 MB; `sdcard-template.zip` 36,9 MB; bootloader 127,1 kB; editor, manuali e STL del case.

### Perché vale la pena

Il valore più alto per il nostro Custom Pedals Multi-Delay non è copiare il firmware, ma studiare:

1. **Tape feedback/read-head control:** una variazione continua di velocità che cambia il pitch degli echi, con scrub e arresto controllato.
2. **Smoothing e trasporto:** separazione tra velocità del motore e intervento manuale, aggiornata a blocchi e con transizioni finite.
3. **Precisione del playhead:** uso di coordinate frazionarie in double quando il buffer e la durata rendono insufficiente la precisione float.
4. **Budget memoria:** 16-bit SDRAM e backup condiviso sono un riferimento per loop lunghi, ma vanno ricalcolati sul layout e sulle risorse reali del Daisy Field.

### Caveat

- La release è marcata dall'autore come **in active testing**. Non ho eseguito build, flash o ascolto sul Pod; non esiste una replica indipendente del nuovo trasporto.
- Licenza effettiva: **PolyForm Noncommercial 1.0.0**. L'autore consente di vendere la musica prodotta, ma l'uso commerciale del firmware/codice o la vendita di hardware che lo esegue richiedono una licenza separata. Non è una base da copiare direttamente in un prodotto commerciale.
- Nessuna compatibilità Daisy Field dichiarata o verificata.

## 2. Corrode — licenza firmware MIT e hardware CERN-OHL-S

**Lane: REF_PASS · material licence/reuse update**

- [Canonical repository](https://github.com/butteranvil/corrode) (repository trasferito da house-of-houses/corrode a butteranvil/corrode)
- [Material commit f44bc17](https://github.com/butteranvil/corrode/commit/f44bc17f0889e1fba60a106a49a52333efd8eb3f) — 01/01/2027 09:26:32 UTC
- [Firmware MIT relicense commit 54395c1](https://github.com/butteranvil/corrode/commit/54395c189207aaaf50066e8200812ca07c6e88c0) — 31/12/2026 14:10:25 UTC
- [AGENTS/build instructions](https://github.com/butteranvil/corrode/blob/master/AGENTS.md)
- [Makefile](https://github.com/butteranvil/corrode/blob/master/Makefile)
- [Firmware LICENSE](https://github.com/butteranvil/corrode/blob/master/LICENSE)
- [Hardware licence](https://github.com/butteranvil/corrode/blob/master/hardware/LICENSE)
- [Faceplate rights notice](https://github.com/butteranvil/corrode/blob/master/hardware/faceplate/LICENSE)

### Delta verificato

- Commit 54395c1 cambia la licenza firmware da GPL-3.0 a **MIT** e aggiunge il copyright/notice di Robin Schmidt per le parti adattate da Open303.
- Commit 11cebf5 aggiunge il credito Open303 vicino al DSP.
- Commit f44bc17 chiarisce la separazione: firmware/tools/docs MIT; hardware sotto **CERN-OHL-S-2.0**; disegni faceplate, nome e logo Butter Anvil riservati.
- L'ultimo commit a243049 del 1 gennaio rinomina CLAUDE.md in AGENTS.md; è documentazione operativa, non il motivo della promozione.
- L'indice Altstrument mostra correttamente f44bc17, ma la pagina progetto è rimasta indietro e mostra 71077a4 del febbraio 2026. Il repository canonico ora è butteranvil/corrode; il full SHA e la data sono stati verificati via GitHub API.

### Implementazione e build

Corrode è una voce acid TB-303 per il **Daisy Patch Init** stock, basata su Open303:

- C++17 bare-metal, DaisyPatchSM, audio callback a 48 kHz con blocchi da 48 campioni.
- CV V/Oct, cutoff, envelope mod e accent; due gate input; due gate output; CV envelope output; USB MIDI note/CC.
- Oscillatore saw/square, envelope, slide/glide, diode-ladder-style filter, drive e fast-math.
- DSP separato in dsp/, app/control/MIDI in src/; submodules libDaisy e DaisySP.
- Build documentata: git submodule update --init --recursive, compilare libDaisy/DaisySP, poi make; make DEBUG=1 per debug e make program-dfu per flash USB DFU.
- Test C++ host presenti per envelope, fast math, filter e pitch; non eseguiti in questa scansione.
- Nessuna release GitHub o firmware BIN pubblicato.

### Hardware e licenze

- hardware/bom.md richiede soltanto il modulo stock Daisy Patch Init e un cavo USB; ST-Link è opzionale.
- Non c'è una PCB custom, schematico o Gerber del progetto. La licenza CERN-OHL-S copre eventuali hardware design in hardware/, ma non c'è ancora una board proprietaria da fabbricare.
- hardware/faceplate/LICENSE riserva disegni, nome e logo: non usare né vendere una faceplate derivata da quei disegni senza permesso.
- Root firmware MIT, con notice Open303; libDaisy e DaisySP mantengono le rispettive licenze.

### Perché vale la pena

Il valore è soprattutto nella separazione tra DSP Open303, wrapper hardware Patch.Init, controlli CV/Gate e MIDI. La licenza MIT rende il codice firmware molto più semplice da valutare per riuso rispetto al precedente GPL-3.0, pur mantenendo l'attribuzione Open303 e le licenze delle dipendenze.

**Adattamento al Custom Pedals Multi-Delay:** non è un delay algorithm. Può servire come riferimento per separare un kernel DSP dal BSP, mappare CV/MIDI su parametri e gestire I/O hardware. Un port su Daisy Field richiede un BSP diverso e verifica esplicita di codec, pin, livelli CV e timing.

### Caveat

- README pubblicizza External Audio Input, ma src/corrode.cpp rileva il livello d'ingresso e poi chiama engine_.Process() senza instradare external_in; il commento TODO conferma che il routing non è implementato.
- dsp/open303.cpp dichiara 2× oversampling ma lascia un TODO per il filtro anti-aliasing corretto. Non trattare la qualità aliasing come validata.
- Nessun firmware precompilato/release, nessun test hardware indipendente, nessun custom PCB.
- Target Patch.Init, non Daisy Field.

## Candidati controllati ma non promossi

- **Corrode / Altstrument:** il dettaglio Altstrument resta stale (`71077a4`, 06/02/2026), ma il full SHA `f44bc17f...` è stato verificato nel repository trasferito `butteranvil/corrode`; la promozione si basa sui commit GitHub, non sulla sola data dell'indice.
- **Daisy Projects & Examples:** la categoria mostra ancora OndaKit del 26 dicembre come primo topic rilevante; il Daisy Seed 3 USB Audio Toy è già pubblicato dal 23 dicembre e non ha un nuovo delta verificato.
- **PJRC Audio Projects:** ricerca separata eseguita; il fetch diretto della sezione ha restituito HTTP 403. Il thread generale “Merry Christmas” annuncia una futura beta con una nuova funzione, ma non ne specifica ancora il contenuto e non è un artefatto Audio Projects.
- **MusicBrain:** nessuna release successiva a v0.5.136 verificata.
- **DaisyFX, DaisyBench, Flowerbox, Bonecrusher e ProgPedals:** nessun delta successivo alle rispettive pubblicazioni che superi la soglia.

## Search audit

- Profilo: `daily_broad`; ricerca con overlap dal 31/12/2026.
- Domini consultati: 9+ tra community.daisy.audio, forum.pjrc.com, github.com, musicbrain.nl, altstrument.org, reverbose.com, bell.daisy.audio, daisy.audio e siti di progetto.
- Classi: forum specialistici, repository/commit/release, project index alternativi, pagine di progetto e documentazione hardware.
- Famiglie query: Daisy Projects/Examples; PJRC Audio Projects; release/commit GitHub; indici firmware e host alternativi; verifica source/build/licenza.
- Candidate pool: 13 lead plausibili; due aggiornamenti promossi (PZD firmware e Corrode licence/source).
- Registry: aggiornate le pagine dinamiche Daisy/PJRC, PZD e altstrument; aggiunta la release v4.3.6 e registrata la discrepanza Corrode.
- Limite: accesso diretto PJRC Audio Projects HTTP 403; nessuna assenza di risultati è dedotta dal solo listing.
- Stop rule: corsie Daisy forum, PJRC e alternative-index completate; gli altri lead erano già pubblicati, non aggiornati o senza artefatto verificabile.

## Prompt improvement for next run

- Ricontrollare direttamente le release dei repository pubblicati di recente: questo recupera delta sostanziali che una ricerca ampia può perdere.
- Un hash breve mostrato da un indice alternativo non basta: riconciliare sempre commit e repository canonico.
- Tenere separati sorgente compilabile, release flashabile, test host e validazione fisica.

## GitHub persistence

PR #99 e PR #101 sono stati squash-merged nel main. PR #101 ha prodotto `b15b7da1778fbbd948585c6acb2cdb3f58752902`; dopo il merge, main è stato sincronizzato e digest, publication log, selected projects, anti-repeat index, source registry e prompt state sono stati riletti dal branch principale. La verifica post-merge è completata. Nessun CI era configurato.

## TL;DR

- **Corrode:** firmware MIT dopo il relicense GPL-3.0 del 31/12; hardware CERN-OHL-S, faceplate/brand riservati. Source/build DFU presenti, ma nessun BIN o custom PCB.
- **PZD v4.3.6:** tape vari-speed/scrub/rewind/fast-forward sull'intero progetto; release 31/12/2026, commit `f854edc`.
- **Loop:** 38,4 s stereo a 48 kHz con buffer SDRAM 16 bit e playhead double; riferimento utile per tape delay e memoria, non una prova di compatibilità Field.
- **Riuso migliore:** studiare `TapeReel` e la gestione del trasporto block-rate per un feedback delay a velocità variabile.
- **Limiti:** release in active testing, nessuna replica hardware indipendente; PolyForm Noncommercial vieta il riuso commerciale del codice senza permesso.
- **GitHub:** [PR #99](https://github.com/Denys/embedded-audio-mine/pull/99) e [PR #101](https://github.com/Denys/embedded-audio-mine/pull/101) merged; main sincronizzato e verificato a `b15b7da1`.
