# Daisy / Teensy Watch — 28 dicembre 2026

## Executive summary

Un nuovo tool Daisy merita la pubblicazione: **DaisyBench v0.1.1–v0.1.2**, workbench Windows che unisce circuit editor con controlli elettrici, esecuzione host del firmware C++, test audio/MIDI e flashing USB su una Daisy Seed reale. Il delta che giustifica l'alert non è la rifinitura UI di v0.1.2: è il percorso di build/send/verify su hardware introdotto in v0.1.1.

OndaKit ha pubblicato un teaser tecnico sostanziale ma l'app resta in beta chiusa fino a gennaio: lo tengo in watch, non come release promossa. Nessun nuovo artefatto Teensy qualificato in questa finestra.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata nel prompt-evolution state. Criteri di novità, licenza e verifica primaria invariati.

## Pre-flight e anti-repeat

- Letti README, AGENTS, regole v0.3, hidden-gems protocol, anti-repeat policy, feedback loop, prompt state, source registry, publication log, selected projects e common index.
- Consultati digest Daisy/Teensy 26 e 27 dicembre e Codex weekly digest/history più recente (17 dicembre).
- Main sincronizzato: `fd8f5c8db08d9f41e3074cf4672477a1e9ebe6fe`.
- Ultimo scan completato il 27 dicembre alle 03:16 UTC. DaisyBench v0.1.1 pubblicato alle 06:19:51 UTC e v0.1.2 alle 07:39:57 UTC: entrambi successivi allo scan.
- Cutoff anti-repeat: **28 novembre 2026**. DaisyBench non compare nei tracker o digest recenti; SeedBench, MusicBrain, PZD, BluemchenCsound e Legio restano anti-repeat salvo delta materiale già trattato.
- DaisyBench è un tool, non uno standalone instrument: **REF_PASS / bonus architecture**, non open-hardware instrument.

## 1. code-alt/DaisyBench v0.1.2 — REF_PASS

**Evento e delta verificati**

- Repository creato il 27 dicembre 2026 alle 01:26 UTC.
- Commit [dc17b7e](https://github.com/code-alt/DaisyBench/commit/dc17b7e9ec720e6c38dd10200e52d94149d8bc41), 27 dicembre 05:23:15 UTC: aggiunge `daisy-link`, editor integrato e invio firmware a una Daisy Seed reale.
- [Release v0.1.1](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.1), 06:19:51 UTC: autore dichiara test su Seed3 per invio, backup e bootloader con app da 272 KB.
- [Release v0.1.2](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.2), 07:39:57 UTC: Windows ZIP da 140.2 MB. Le modifiche specifiche v0.1.2 sono soprattutto tab/editor UI, non il motivo dell'alert.
- Licenza progetto MIT; le dipendenze incluse mantengono le proprie licenze/notices.

**Architettura**

1. `board-core`: schema board JSON, pin map Daisy Seed, import netlist KiCad ed electrical rule checker per rail short, over/undervoltage, output conflict, floating input, pull-up I²C, power/ground, LED senza resistenza, pin mode e conflitti periferiche.
2. `mcu-runtime`: compila firmware C++ con shim desktop libDaisy, carica DLL e fa hot-reload mantenendo l'audio.
3. `sim-devices`: pot, expression, CV, pulsanti, encoder, LED, SSD1306, I²C/SPI e automazioni ripetibili.
4. `audio-loopback`: test headless, rendering WAV, segnali di prova e live audio/MIDI tramite CPAL/Midir. La documentazione dichiara audio thread senza allocazioni, lock o attese e include `tests/realtime_safety.rs`.
5. `daisy-link`: build tramite Makefile del progetto, USB DFU, scrittura/read-back compare/avvio e bootloader Electrosmith per app oltre 128 KB; disponibile anche CLI `daisybench-flash`.

**Build e flash**

Release: [v0.1.2 Windows ZIP](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.2).

```powershell
scripts\daisy-kit.ps1
cargo run --release -p daisybench
cargo test --workspace
cargo run --release -p audio-loopback --bin daisybench-test -- firmware\expression_delay
cargo run --release -p audio-loopback --bin daisybench-live -- firmware\expression_delay --input sine
daisybench-flash build firmware\expression_delay
daisybench-flash send firmware\expression_delay
```

Richiede Windows 10/11, Rust MSVC e Visual Studio C++ Build Tools se compilato da sorgente. Il pacchetto include compiler/librerie, è unsigned e genera warning Windows. L'autore dichiara send/bootloader provati su Seed3. L'installazione driver USB è testata con device simulato, non con una seconda unità fisica.

**Perché vale l'esame / adattamento**

È un workflow più completo del semplice emulator preview: collega modello circuito/pin, test automatici firmware, audio/MIDI live, hot reload e flashing fisico. Per il Multi-Delay:
- usare `board.json` e pin/net checks come preflight del wiring;
- creare test host deterministici per knob sweep, bypass, tempo/feedback, saturazione e transizioni wet/dry;
- salvare input WAV e golden output per confronto MATLAB/Simulink e poi Daisy Field;
- mantenere build/control fuori dal callback e verificare che l'audio thread non allochi, locki o attenda.

**Confronto con SeedBench**

Non sono duplicati tecnici: SeedBench esegue ELF ARM in Renode, ma timing non calibrato e senza flashing reale. DaisyBench usa una shim host per lo stesso sorgente C++ e offre live audio/MIDI e DFU su Seed. SeedBench è più vicino all'emulazione MCU; DaisyBench al loop edit-test-flash. Entrambi richiedono validazione fisica.

**Caveat**

- Target hardware provato dall'autore: Daisy Seed3. Nessun profilo Daisy Field, Patch, Pod o Seed2 dimostrato.
- Shim host non cycle-accurate: il timing host non è una misura di deadline Cortex-M7.
- Checker elettrico = modello connessioni/limiti, non SPICE, SI/PI, EMC o safety review.
- Non produce Gerber/BOM/PCB; importa netlist KiCad e verifica board model.
- Windows-only, ZIP 140.2 MB unsigned. Build, test e flash non eseguiti da questo monitor (NOT_RUN).

**Fonti primarie**
- [Repository](https://github.com/code-alt/DaisyBench) · [v0.1.1](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.1) · [v0.1.2](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.2)
- [Commit daisy-link / Seed3 flash](https://github.com/code-alt/DaisyBench/commit/dc17b7e9ec720e6c38dd10200e52d94149d8bc41)
- [daisy-link](https://github.com/code-alt/DaisyBench/tree/main/crates/daisy-link) · [audio-loopback](https://github.com/code-alt/DaisyBench/tree/main/crates/audio-loopback) · [board-core](https://github.com/code-alt/DaisyBench/tree/main/crates/board-core)
- [LICENSE](https://github.com/code-alt/DaisyBench/blob/main/LICENSE) · [release workflow](https://github.com/code-alt/DaisyBench/blob/main/.github/workflows/release.yml)

## Watch / HOLD

### OndaKit — teaser 26 dicembre, non release pubblica

[Forum thread](https://community.daisy.audio/t/ondakit-no-code-visual-firmware-studio-turn-drag-and-drop-patches-into-real-real-c-firmware/9672) · [sito/demo](https://ondakit.com/) · [100 moduli](https://ondakit.com/modules) · [licenze](https://ondakit.com/licenses).

Il thread originale di agosto descriveva 59 moduli; il sito aggiornato ne mostra 100 in 12 gruppi e un synth interattivo browser. La generazione dichiarata produce C++ libDaisy/DaisySP, Makefile e setup script; build locale e DFU WebUSB sono documentati. Il post del 26 dicembre dice però che l'app completa aprirà a tutti a gennaio.

Valore: graph-to-C++ e preview DSP browser sono pertinenti a un futuro workflow visuale. Blocco: app ancora beta chiusa, nessun sorgente/licenza pubblica dell'app verificata e nessuna release pubblica datata. Preview usa DaisySP-LGPL; il sito documenta relinking kit e licenze dipendenze. Watch soltanto; hardware dichiarato: Seed/Touch 2 testati, Pod parziale.

### Darren Gibbs / hmsl-daisy — GitLab, non promosso

[Repository](https://gitlab.com/darrenji/hmsl-daisy) · [commit history](https://gitlab.com/darrenji/hmsl-daisy/-/commits/main).

Firmware live-codable HMSL/pForth per Daisy Patch e Hermetic Alchemy Lab V2: scheduler sincronizzato al sample counter, MIDI sample-accurate, synth 8 voci, filtri SVF/ladder, CV/gate, SD e test host/HIL. Guida: `make selftest`, `make BOARD=patch|alchemy`, bootloader e `make flash`. I commit più recenti visibili arrivano al 24 dicembre, prima dello scan del 27; progetto Eurorack e file LICENSE non recuperato direttamente. La riga esistente nella source registry è stata aggiornata come lead da rivalutare; non pubblicato.

### Altri esclusi

- **PJRC/Teensy:** nessuna nuova release firmware/hardware Teensy 4.x con delta verificato dopo lo scan precedente. MicroDexed Touch v2.0.21 è del 12 dicembre; MusicBrain v0.5.123–.125 del 24 dicembre è già stato pubblicato il 26.
- **Corpsesoniq:** hardware KiCad/Gerber/BOM già noto; firmware source/build path ancora assente.
- **SeedBench, PZD, DaisyFX, BluemchenCsound, Legio:** hard anti-repeat o già pubblicati; nessun nuovo delta post-scan.
- **gen-dsp:** backend Daisy presente, ma release verificate di ottobre; nessun delta nella finestra.

## Discovery audit

- Angoli distinti: Daisy Community Projects/Software; PJRC Audio Projects; GitHub release/commit/source; GitLab; Codeberg; Altstrument recent/device index; OndaKit site; MusicBrain release index.
- Domini: community.daisy.audio, forum.pjrc.com, github.com, gitlab.com, codeberg.org, altstrument.org, ondakit.com, musicbrain.nl.
- Famiglie query: forum topic/section; release e commit; repo/manifest/build/licenze; toolchain/emulator/host-test; firmware non-GitHub.
- Candidate pool: DaisyBench, OndaKit, hmsl-daisy, SeedBench, Daisy Seed IDE, DaisyPatcher, MusicBrain, PZD, BluemchenCsound, Secret/Legio, Corpsesoniq, DaisyPodUsbAudio, USB Audio Toy, MicroDexed, gen-dsp.
- Revalidati: Daisy Projects, PJRC Audio Projects, Altstrument recent, OndaKit. PJRC retrieval resta degradato/incoerente; la ricerca indicizzata non ha prodotto nuova release Teensy qualificata.
- Source registry: aggiunto DaisyBench; revalidata la riga esistente hmsl-daisy; aggiornate le voci Daisy forum, PJRC, Altstrument e OndaKit.
- Stop rule: batch indipendenti aggiuntivi senza un secondo candidato con evento post-scan e artefatti sufficienti.
- Search debt: OndaKit dopo apertura pubblica; hmsl-daisy solo con licenza recuperata e delta post-27 dicembre; DaisyBench dopo profilo Field o test/CI multipiattaforma.

## GitHub persistence

- PR [#86](https://github.com/Denys/embedded-audio-mine/pull/86) merged: digest, publication log, selected references, common anti-repeat index, source registry and monitor state.
- PR [#87](https://github.com/Denys/embedded-audio-mine/pull/87) merged: correction of the pre-existing hmsl-daisy source-registry row and digest provenance; duplicate removed.
- Post-merge main synchronized and reread. Final main commit: `2b4d4a65e78645da51c677a5a4d646d6a91799ff`. Digest TL;DR, publication/selection rows, anti-repeat rows and single hmsl-daisy source row verified.
- No CI checks are configured. Self-review comments submitted on both PRs; no firmware build, simulation or hardware flash performed by this monitor.

## Prompt improvement for next run

- Distinguere ELF/Renode, shim host C++ e test HIL: non chiamarli tutti “emulatori”.
- PJRC direct retrieval degradato: mantenere ricerca forum-specific e usare reply come lead, non prova di release.
- Proposta temporanea: tool con circuit ERC + host audio regression + flashing reale può entrare in REF_PASS anche se non standalone; non abbassare il gate hardware open-source.
- Regression guard: tool host non certifica timing MCU, EMI, analog front-end o safety. Ogni report deve indicare il confine host/hardware.
- Recheck: OndaKit gennaio; DaisyBench Field/CI; hmsl-daisy licenza e delta successivo al 27 dicembre.

## TL;DR

- **DaisyBench v0.1.1/v0.1.2:** workbench Daisy con circuit checker, host C++ audio/MIDI regression e DFU reale su Seed3; delta decisivo: flashing integrato del 27 dicembre. MIT, Windows-only, nessun Field target.
- **OndaKit:** teaser 26 dicembre, da 59 a 100 moduli e preview browser; app pubblica prevista a gennaio, ancora beta chiusa e licenza dell'app non verificata.
- **Riutilizzo:** board/pin preflight e test host deterministici per controlli Multi-Delay; mantenere Daisy Field come verifica reale di timing/audio.
- **Teensy:** nessuna nuova release qualificata dopo lo scan precedente; MusicBrain non ripetuto.
- **Limiti:** shim host non cycle-accurate; ERC non è SPICE/EMC; hmsl-daisy Eurorack e licenza irrisolta.
- **Persistenza:** PR #86 e correzione PR #87 merged; main riletto e verificato a `2b4d4a65e78645da51c677a5a4d646d6a91799ff`; nessun CI configurato.
