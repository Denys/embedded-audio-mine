# Daisy / Teensy Watch — 2026-12-27

## Executive summary

Due finding qualificati, entrambi nel flusso Daisy:

1. **TetsuyaMiwa/bluemchen-csound — PASS.** Prima release pubblica v1.0.0 il 2026-12-26 e annuncio sul forum Daisy nello stesso giorno. Firmware Csound 7 per kxmx_bluemchen con accesso a encoder/OLED, pot, CV, MIDI UART, microSD e audio stereo. Source, Makefile e istruzioni DFU presenti; testato dall'autore su hardware.
2. **Eight4aWish/eurorack_daisy_patch_init — REF_PASS, repeat materiale autorizzato.** Il repository era già stato pubblicato il 22 dicembre per Joy/Wish; il commit `a28419e` del 26 dicembre aggiunge però un nuovo target hardware: Secret sul Noise Engineering Legio 6HP. BSP/build target basato su open-legio, con separazione delle opzioni compiler per preservare il controllo `isfinite()` del chaos engine. Build e host test documentati; non ancora provato su modulo.

Nessun nuovo firmware Teensy qualificato. Nessun nuovo target Daisy Field dimostrato.

Data run: **2026-12-27** (Europe/Zurich); cutoff anti-repeat: **2026-11-27**; overlap: **2026-12-26**.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza inferita.

## Pre-flight / discovery audit

- Main sincronizzato prima del lavoro: `6801e27ae32e8d2565e75e40c27e2db7f3ecca52`.
- Letti README, AGENTS, digest rules v0.3, hidden-gems protocol, common anti-repeat policy, feedback-tuning loop, prompt-evolution state, source registry, publication log, selected-projects, common index, digest 2026-12-26 e Codex weekly 2026-12-17 con feature history.
- Anti-repeat: nessuna pubblicazione precedente per `TetsuyaMiwa/bluemchen-csound`. `Eight4aWish/eurorack_daisy_patch_init` era stato pubblicato il 22 dicembre per Joy/Wish; la ripetizione è autorizzata esclusivamente per il nuovo target Legio del 26 dicembre, delta hardware/build concreto. Secret v1.3.0 è stato escluso come release perché pubblicato il 17 dicembre.
- Daisy discovery: Projects & Examples, Software, Reverbose/Altstrument recent index e GitHub releases/commits. Il thread Csound è del 26 dicembre 06:33 UTC; repo release v1.0.0 pubblicata 05:56 UTC; commit iniziale 05:24 UTC.
- Teensy/PJRC: forum home, Audio Projects e related threads; nessun nuovo progetto con release/source/build delta verificabile dal 26 dicembre. Thread recenti su guestbook e multi-zone controller non dimostrano un nuovo firmware pubblicato.
- GitHub primary verification: file sorgente, Makefile, build/load guide, licenza per-file e release API Csound; commit diff, submodule pin, Makefile, README e host-test source per Legio.
- Exa Search skill non è installata nella skill library disponibile; sono stati usati direttamente gli strumenti Exa search/fetch disponibili. Nessun errore di connessione Exa.
- Stop rule: dopo due batch indipendenti, i restanti lead (STR500, Joy/Sorrow, Corpsesoniq, Teensy guestbook) non hanno un delta nuovo nella finestra o non soddisfano la soglia. Nessun FOUNDATION_UPDATE.

## 1. BluemchenCsound v1.0.0 — PASS

**Evento verificato:** release `v1.0.0` pubblicata il 2026-12-26 05:56:35 UTC; annuncio forum alle 06:33 UTC.

- [Daisy Community announcement](https://community.daisy.audio/t/csound-on-kxmx-bluemchen-daisy-seed/10101)
- [Repository](https://github.com/TetsuyaMiwa/bluemchen-csound)
- [Release v1.0.0](https://github.com/TetsuyaMiwa/bluemchen-csound/releases/tag/v1.0.0)
- [Build and load guide](https://github.com/TetsuyaMiwa/bluemchen-csound/blob/main/BUILD-AND-LOAD.md)
- [macOS setup](https://github.com/TetsuyaMiwa/bluemchen-csound/blob/main/SETUP-INSTRUCTIONS-MAC.md)
- [Makefile](https://github.com/TetsuyaMiwa/bluemchen-csound/blob/main/BluemchenCsound/Makefile)
- [Csound integration source](https://github.com/TetsuyaMiwa/bluemchen-csound/blob/main/BluemchenCsound/bluemchen_csound.cpp)

### Implementazione

Il progetto integra Csound 7.0 nel modulo kxmx_bluemchen basato su Daisy Seed e fornisce una classe hardware dedicata. Le risorse esposte al Csound engine includono:

- 2 ingressi e 2 uscite audio;
- 2 potenziometri e 2 CV bipolari ±5 V;
- encoder rotativo con push, toggle e tempo di pressione;
- OLED I²C 64×32;
- MIDI UART TRS Type A in ingresso (Note, CC, Program Change, pitch bend, channel pressure e poly pressure);
- microSD con WAV PCM16/PCM24 mono/stereo, lettura e scrittura.

Il Makefile usa `BOOT_QSPI`, linker script custom STM32H750 e static library Csound. La guida descrive installazione iniziale di un bootloader Csound, build con `make` e flashing con `make program-dfu`. Non è presente un BIN nella release: è source-build, non firmware one-click.

### Note elettroniche / real-time

- La mappatura pin del BSP è esplicitamente per Seed Rev3/Rev4: encoder D27/D26/D28, pot D16/D15 e CV D21/D18.
- ADC con oversampling 32×.
- Audio block configurato a 48 campioni.
- Il firmware usa un buffer fra Daisy e Csound per isolare il callback da OLED e SD; l'autore segnala comunque possibili rumori se il buffer non assorbe il carico.
- Round-trip dichiarato circa 20 ms a 48 kHz con `ksmps=48…160`; valori maggiori aumentano la latenza.
- OLED aggiornata al massimo a 5 Hz e solo quando cambia il contenuto.
- FAT32; hot-swap SD non supportato.

### Perché vale l'esame

È un'integrazione poco comune di un ambiente di sintesi/processing ad alto livello su un MCU Cortex-M7, con un BSP hardware concreto anziché un semplice esempio audio callback. Il valore maggiore non è la latenza per un pedalino, ma l'architettura di adattamento: callback Csound, file I/O FatFS, input MIDI/CV e UI lenta separati dal flusso audio.

### Adattamento

Per il Custom Pedals Multi-Delay non porterei Csound nel sample path. Studiare invece:
1. il wrapper BSP separato dal motore DSP;
2. la gestione dei controlli e MIDI fuori dal callback;
3. il buffering e il comportamento in caso di blocco SD/OLED;
4. Csound come prototipazione/reference model desktop, confrontando poi i kernel C++ ottimizzati sul Daisy Field.

### Caveat / licenza

- Licenze per-file: integrazione originale CC0-1.0, file derivati da Csound LGPL-2.1-or-later, BSP MIT; Csound e libDaisy mantengono le rispettive licenze.
- Build documentata e testata su Apple Silicon macOS 27.3.1; Windows/Linux non testati.
- La guida richiede Csound static library distribuita separatamente e `midiBuffer.h` dalla distribuzione Csound; non tutto il toolchain è incluso nel repository.
- L'autore dichiara test su hardware reale, ma non pubblica misure indipendenti di jitter, deadline, rumore, THD o underrun. La latenza di circa 20 ms è dichiarata, non verificata da noi.
- Nessuna compatibilità Daisy Field: target kxmx_bluemchen/Seed Rev3-4.

## 2. Secret on the Noise Engineering Legio — REF_PASS

**Delta verificato:** commit [a28419e0d4aa065eb58801226d3f686503827104](https://github.com/Eight4aWish/eurorack_daisy_patch_init/commit/a28419e0d4aa065eb58801226d3f686503827104), 2026-12-26 08:06:20 UTC. È un repeat materiale del repository pubblicato il 22 dicembre: il nuovo target Legio è il delta che giustifica l'eccezione.

- [Repository](https://github.com/Eight4aWish/eurorack_daisy_patch_init)
- [Legio target README](https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/legio_chaos)
- [Legio Makefile](https://github.com/Eight4aWish/eurorack_daisy_patch_init/blob/main/legio_chaos/Makefile)
- [Noise Engineering open-legio](https://github.com/noiseeng/open-legio)

### Implementazione

Il commit aggiunge `legio_chaos/`: Secret, oscillatore a 24 attrattori caotici, portato sul modulo Legio 6HP. Il core DSP `common/chaos_core` è condiviso e invariato; cambia il BSP e il mapping dei controlli.

- Due knob con CV per CHAOS e TAME; encoder per selezione modello/CHAR/TUNE/envelope; due switch a tre posizioni; gate e V/Oct.
- Target STM32H750 a 480 MHz, 48 kHz, blocchi da 24 campioni.
- Submodule open-legio pinned a `11be646`, toolchain GCC 13.3.1 e linker script dedicato.
- Immagine dichiarata 110,692 byte su 131,072 byte di flash interna.
- Separazione delle translation unit e dei flag: board con `-ffast-math`; engine con IEEE float `-O2`. Il commit spiega che fast-math potrebbe eliminare la guardia `isfinite()` usata per rilevare la divergenza degli attrattori.
- `make test-host` prova panel logic e finitezza dei 24 modelli su griglia di knob/TAME/V-Oct.

### Perché vale l'esame

È un esempio concreto di porting di un DSP fra board Cortex-M7 differenti mantenendo il core comune e isolando BSP, linker, toolchain e opzioni compiler. Le ottimizzazioni aggressive non devono invalidare le guardie numeriche del DSP.

### Adattamento

Per il nostro firmware: tenere il DSP indipendente dalla board e trattare callback size, sample rate, memory map, compiler flags e driver come configurazione esplicita per target. Aggiungere test host per NaN/Inf, range estremi, divergenza e continuità di transizione fra algoritmi.

### Caveat

- Il commit dichiara che è una **prima build non ancora eseguita su un modulo**. Il test-host non valida timing, audio output, CV o I/O fisico.
- Due ingressi audio Legio non sono ancora utilizzati; niente FREEZE e nessuna persistenza utente.
- Non c'è una release BIN dedicata al target Legio al momento della verifica.
- MIT per codice originale e open-legio; dipendenze mantengono le rispettive licenze. Il repository contiene anche firmware derivati con licenze diverse (es. Sorrow GPL): non trattare l'intero repository come uniformemente MIT.
- Nessuna compatibilità Daisy Field.

## Esclusioni rilevanti

- **Secret v1.3.0:** release reale ma pubblicata il 17 dicembre; esclusa dalla finestra di novità. È qualificato soltanto il nuovo target Legio del 26 dicembre.
- **Joy v1.5.0 / Wish v1.1.0:** release del 18 dicembre; non ripubblicate.
- **STR500:** ultimo commit verificato 11 dicembre; nessun nuovo delta dopo la scansione del 26.
- **Corpsesoniq:** hardware source disponibile ma firmware/build path ancora non pubblicati.
- **Teensy Audio Guestbook / multi-zone controller:** thread recenti, nessun firmware source/release nuovo verificato.

## Prompt improvement for next run

- Migliorato: discovery incrociata forum → repo → release/commit ha trovato un progetto Csound a bassa visibilità e un target port significativo, nonostante nessuna nuova release Teensy.
- Debolezza: progetti con BSP/toolchain esterni richiedono un controllo esplicito delle dipendenze non redistribuite; BluemchenCsound non ha un asset BIN.
- Search debt: ricontrollare Legio soltanto quando compare prova di test su hardware o release; ricontrollare BluemchenCsound per benchmark audio/underrun o build Linux/Windows.
- Nessuna modifica permanente alle regole: non trasformare un singolo caso Csound in un boost generale per framework interpreter-heavy.

## Optional tuning questionnaire

1. Q1 Direzione: A continuare; B più source review; C soglia novità più alta; D più progetti hardware.
2. Q2 Boost: A DSP kernels; B audio I/O/USB; C strumenti di prototipazione; D UI/control architecture.
3. Q3 Evidenza: A source/build sufficiente; B richiedere BIN; C richiedere misure indipendenti; D richiedere build fisico.
4. Q4 Target: A Daisy Seed/Patch/Field/Pod; B includere Eurorack Seed carrier; C includere MCU audio adiacenti.
5. Q5 Novità: A progetti appena pubblicati; B ripetizioni solo con delta materiale; C architetture mature anche senza release.
6. Q6 Hardware: A firmware-first; B EDA/BOM; C entrambe.
7. Q7 Output: A breve; B più analisi DSP; C più note elettroniche.
8. Q8 Discovery: A Daisy forum; B PJRC; C alternative hosts; D siti personali e release indexes.

## TL;DR

- [BluemchenCsound v1.0.0](https://github.com/TetsuyaMiwa/bluemchen-csound/releases/tag/v1.0.0): Csound 7 su Daisy Seed/kxmx_bluemchen con audio stereo, CV, MIDI, OLED e microSD; build DFU documentata. Utile come BSP e riferimento di prototipazione, non come motore real-time per il Multi-Delay.
- [Secret on Legio](https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/main/legio_chaos): nuovo target H750 con core DSP condiviso e separazione compiler flags; build e host tests presenti, ma non ancora provato su hardware.
- **Riutilizzo pratico:** isolare BSP/controlli dal core DSP e testare le guardie numeriche sotto le opzioni compiler effettive.
- **Limiti:** Csound richiede dipendenze esterne e ha circa 20 ms di round-trip dichiarati; Legio non ha ancora validazione fisica; nessun target Daisy Field.
- **Persistenza:** PR #84 merged; main verificato sul merge commit `31296a8b`. Nessun CI configurato.
