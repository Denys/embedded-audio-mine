# Daisy / Teensy Watch — 2026-12-26

## Executive summary

Due aggiornamenti qualificati:

1. **MarkWestbroek/MusicBrain firmware v0.5.123–v0.5.125 — STRONG_PASS, repeat materiale autorizzato.** Tre release Teensy 4.1/PSRAM del 24 dicembre; la v0.5.125 riduce in modo documentato l'aliasing di Tube Amp e Fuzz.
2. **aycow/SeedBench v0.1.0-alpha.1 — REF_PASS, nuovo progetto.** Workbench Windows/Renode per eseguire ELF Daisy, cablare controlli virtuali, renderizzare WAV e analizzare trace/memoria.

Nessun nuovo firmware Teensy/Daisy Field indipendente oltre questi. Nessuna compatibilità Daisy Field viene presunta.

Data run: **2026-12-26** (Europe/Zurich); cutoff anti-repeat: **2026-11-26**; overlap: **2026-12-25**.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza inferita. Baseline di confronto: digest Daisy/Teensy del 2026-12-24 e Codex weekly del 2026-12-17.

## Pre-flight / discovery audit

- Main sincronizzato e verificato a `bc8308006066803503f981f972a8604119a8e64f`. Letti README, AGENTS, digest rules v0.3, hidden-gems protocol, common anti-repeat policy, feedback-tuning loop, prompt-evolution state, source registry, publication log, selected-projects, common index, digest 2026-12-24/23 e Codex weekly 2026-12-17 più `repo_feature_history.json`.
- **Anti-repeat:** MusicBrain già pubblicato il 2026-12-13 per v0.5.122; ripetizione autorizzata soltanto per le tre release nuove e il delta DSP/porting del 2026-12-24. SeedBench non compare nei tracker precedenti.
- **Daisy:** Projects/Examples, homepage, Altstrument recent/device index e GitHub. Il post Bell è datato 2026-12-17; il thread USB Audio Toy è del 2026-12-21 ed era già pubblicato il 23 dicembre. Corpsesoniq ha ora un repository hardware, ma non firmware source/build: resta HOLD. Il thread enclosure è del 2 dicembre e non costituisce un nuovo progetto hardware datato oggi.
- **PJRC:** Audio Projects e related threads ricercati separatamente; Exa ha recuperato la discussione multi-channel USB, ma il thread di riferimento è storico (2022) e non è un nuovo firmware. Il nuovo Audio Guestbook è una discussione senza delta firmware/build verificato. Il lead ADC capture non ha prodotto un artefatto primario sufficiente.
- **GitHub/releases:** controllati tag/release, asset, commit, sorgenti DSP, README, build/flash e licenze. MusicBrain release API/HTML e asset HEX verificati; SeedBench repository, release API, source ZIP/checksum, README, build guide, compatibility, architecture, timing model, licensing e notices verificati.
- **Exa:** ricerca e fetch usati. La skill Exa non è presente nella skill library disponibile; schema tool verificato direttamente. Non ho dichiarato una scansione PJRC completa basata solo su listing: le query per thread specifici sono state eseguite.
- **Stop rule:** ulteriori lead non hanno superato la soglia di delta primario, build/flash e licenza. Nessun FOUNDATION_UPDATE necessario.

## 1. MarkWestbroek/MusicBrain firmware v0.5.125 — STRONG_PASS (repeat materiale)

**Release dates (UTC, 2026-12-24):**
- [v0.5.123](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.123) — 15:41: GitHub Actions release; commit tag `2384cd7`.
- [v0.5.124](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.124) — 16:44; commit tag `9516602`.
- [v0.5.125](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.125) — 23:38:34; commit [`34258368f8aaa912e91be9c5d8a837a182d398b7`](https://github.com/MarkWestbroek/MusicBrain/commit/34258368f8aaa912e91be9c5d8a837a182d398b7).

La pagina release ufficiale elenca le tre versioni come stable e i relativi file `.hex`; la release v0.5.125 espone asset `mmb-fw-0.5.125.hex` (5.4 MB). Flash tramite PJRC Teensy Loader o dal pannello Teensy → Firmware dell'editor.

**Delta tecnico**
- **v0.5.123 — CV semantics:** COMP T+/D+ ora sommano al valore del knob secondo la convenzione `KnobCv`, con scala sul range del parametro; il vecchio comportamento interpretava direttamente la CV come dB e poteva rendere inefficace la compressione. Aggiunte sul pannello Level CV di Plaits e Accent CV di Peaks; tempo reso uniforme a 20–300 BPM. Firmware e WASM aggiornati, test `wasmCompCv.test.ts`; il contratto segnala il remap per le patch interessate.
- **v0.5.124 — mono normalling:** l'uscita OUT con solo L collegato porta L anche a R; inserire un jack in R interrompe il normal. Implementato in `AudioModule::inputNormal()`/costruzione AudioGraph e nel simulatore; plugin PatchEngine allineati. Test RMS plugin: L-only produce 0.295/0.295; R-only 0/0.295. Il rendering offline WASM resta esplicitamente non aggiornato.
- **v0.5.125 — anti-aliasing:** Tube Amp porta l'intera catena (due triodi, tone stack, finale) dentro un solo oversampler 4×; filtri interstadio a 18 kHz e ADAA sulle tre non-linearità. Fuzz usa LPF 14 kHz tra i due stadi e ADAA. `adaa.h` implementa `fastLog`, `fastExp`, `logCoshFast` e `tanhFast` senza chiamate di libreria nel sample path; `SoftLimit` ora garantisce ±1.
- **Misure spettrali dichiarate dall'autore:** Tube Amp alias massimo sotto 10 kHz: −38 → −69 dB con sinusoide 3457 Hz; −70 → −93 dB con saw A3. Fuzz: −44 → −61 dB (sinusoide), −65 → −76 dB (saw). Tube Amp mantiene livello entro 0.01 dB e armoniche fino a 16 kHz entro 0.3 dB nel test riportato; latenza del Tube Amp 16 invece di 48 campioni.
- Test citati: `sim/wasmAlias.test.ts`, `bitcheck/check.sh tube`, `bitcheck/check.sh oversample`, Vitest 1772 e `pio run`.

**Hardware / build / licenza**
- Target dichiarato: Teensy 4.1 con PSRAM; firmware HEX scaricabile. README descrive uso Teensy Loader, USB audio e SD per bank. Sorgenti C++/CMake/PlatformIO e MIT License presenti.
- Il commit modifica 14 file (+257/−55). `tube.h`, `drive.h`, `adaa.h` sono sorgenti effettivi, non solo note di release.

**Perché vale l'esame**
- È un caso utile di riduzione aliasing su catene non lineari multiple: non basta sovracampionare ogni stadio separatamente, perché i prodotti spettrali appena sopra Nyquist possono ripiegarsi nel successivo stadio non lineare.
- L'ADAA di primo ordine è implementata con stato per stadio/canale e fallback per piccoli delta d'ingresso; l'oversampler comune riduce i punti di down/up-sampling tra stadi.
- La nuova convenzione CV e il normalled output sono anche un riferimento di semantica coerente fra firmware, editor e simulator.

**Adattamento Multi-Delay / Daisy Field**
- Portare `Adaa1` come opzione per saturazioni/soft clip nel feedback path e negli output drive; confrontare ADAA 1st order, 2×/4× oversampling e combinazione dei due.
- Usare il metodo di misura: sine/saw a frequenze critiche, FFT con alias band separata, confronto livello/armoniche e test di stato vicino a zero.
- Per il delay, non copiare l'ADAA indiscriminatamente su ogni blocco: il suo costo e il suo comportamento di filtraggio vanno misurati sul target. Daisy Field rimane target di adattamento da validare, non piattaforma dichiarata compatibile.
- Adottare il modello `knob + CV × range` e testare esplicitamente patch backward compatibility.

**Caveat**
- Le release notes dichiarano che v0.5.125 **non era ancora stata flashata** dall'autore e il tempo di calcolo sul Teensy non è stato misurato; la stima ~26% è una stima per conteggio operazioni, non benchmark.
- Le misure aliasing sono riportate dall'autore; non sono state replicate indipendentemente in questa run.
- Il rendering offline WASM è ancora non allineato alla nuova normalizzazione OUT v0.5.124.
- Non assumere che il costo CPU di ADAA sia accettabile su Daisy senza benchmark.

**Fonti primarie**
- [MusicBrain releases index](https://musicbrain.nl/releases)
- [v0.5.123 release notes / HEX](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.123)
- [v0.5.124 release notes / HEX](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.124)
- [v0.5.125 release notes / HEX](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.125)
- [v0.5.125 commit diff](https://github.com/MarkWestbroek/MusicBrain/commit/34258368f8aaa912e91be9c5d8a837a182d398b7)
- [adaa.h](https://github.com/MarkWestbroek/MusicBrain/blob/main/firmware/lib/mmb-dsp/mmb_dsp/adaa.h) · [tube.h](https://github.com/MarkWestbroek/MusicBrain/blob/main/firmware/lib/mmb-dsp/mmb_dsp/tube.h) · [drive.h](https://github.com/MarkWestbroek/MusicBrain/blob/main/firmware/lib/mmb-dsp/mmb_dsp/drive.h) · [LICENSE](https://github.com/MarkWestbroek/MusicBrain/blob/main/LICENSE).

## 2. aycow/seedbench v0.1.0-alpha.1 — REF_PASS

**Evento verificato:** repository creato 2026-12-25 02:12:18 UTC; primo commit `22667db61dee479530ac3c7571c13454efeeeeb5`; release source-only [v0.1.0-alpha.1](https://github.com/aycow/seedbench/releases/tag/v0.1.0-alpha.1) pubblicata 2026-12-25 02:21:56 UTC. Release asset: `SeedBench-0.1.0-alpha.1-Source.zip` (3,666,491 B) e `SHA256SUMS.txt`; ZIP SHA-256 `59dc27f159b5fd778ee7e980eeb159e35a94a8ce9e6661e3d525577078d605f9`.

**Cosa fa**
- Workbench Windows 11 x64 che carica ELF ARM little-endian compilati normalmente per Daisy e li esegue in Renode su profili Seed3 o Seed2 DFM.
- Virtual controls: pot, encoder, switch, button, LED, expression; controlli cablati ai pin ADC/GPIO letti dal firmware; sequenze di controllo registrabili e riproducibili su build successive.
- Audio offline: WAV stereo PCM16 48 kHz fino a 10 s, attraverso il percorso codec/SAI/DMA/interrupt e la callback del firmware; confronto waveform/spectrum/levels ed export WAV.
- Debug: simboli, memoria flash/RAM/SDRAM, pin, registri, interrupt, DMA e trace limitati; SeedTiming analizza function hotspots e flame graph.
- Gli esempi includono SDRAM delay, biquad e room ambience; non richiedono una shim specifica SeedBench per il firmware utente.

**Architettura e build**
- C++/libDaisy ELF → loader/segment mapping → Cortex-M7 Renode → modelli GPIO/ADC/SAI/DMA/NVIC → callback audio; UI Rust, worker Python, analyzer Rust separato.
- Build Windows: Python 3.14 x64, Rust MSVC, Visual Studio C++ Build Tools, Windows SDK, Git, GNU Make; bootstrap installa Renode 1.17.1 e Arm GNU toolchain 10-2020-q4-major. Esempi richiedono libDaisy v8.1.0 pinned e sei submodule, con licenze proprie.
- Comandi documentati: `python scripts/bootstrap.py`, `python scripts/desktop.py build`, `python scripts/desktop.py run`; per gli esempi `bootstrap.py --examples`. Release è source-only, nessun installer o firmware precompilato.
- Licenza del lavoro originale Apache-2.0; third-party notices/licensing scope espliciti. Renode, libDaisy, toolchain, ST USB components e altre dipendenze mantengono i propri termini.

**Perché vale l'esame**
- È un tentativo concreto di portare la callback Daisy in un ambiente desktop ripetibile senza modificare il firmware per la simulazione.
- Controlli virtuali e replay di input possono accelerare regressioni su mapping ADC, encoder, bypass, parametri, stati DSP e sequenze di controllo.
- Il WAV offline consente A/B DSP ripetibili e golden-vector checks prima di passare a hardware.

**Adattamento al nostro flusso / Daisy Field**
- Usare SeedBench come host regression/reference per gli ELF compatibili Seed3/Seed2 DFM e per fixture audio 48 kHz; affiancare test host C++/MATLAB e poi hardware-in-loop sul Daisy Field.
- Non dichiarare Field support: il profilo Field non è documentato. Per arrivarci servirebbe un board profile e peripheral/wiring model validato, seguito da confronto contro una board reale.
- Per il Multi-Delay: creare test deterministici di knob/CV sweep, bypass, tempo/feedback changes, saturazione e dry/wet, salvando input WAV e output di riferimento.

**Caveat**
- Alpha sperimentale, source-only, Windows 11 x64; Linux/macOS non qualificati.
- Non è un simulatore cycle-accurate: costi istruzione/periferica, cache, DMA contention e timing sono modelli incompleti e non calibrati. Il demand gauge non dimostra headroom o deadline reali.
- Full bootloader, USB enumeration, flashing e device USB non supportati; SRAM/QSPI handoff solo parziale.
- Streaming live sperimentale; rendering offline limitato a PCM16 stereo 48 kHz/10 s.
- I test esempi dipendono da libDaisy e submodule: controllare licenze prima di distribuire build.
- Nessuna build o esecuzione SeedBench è stata lanciata in questa run; verifica effettuata sui sorgenti, release e istruzioni.

**Fonti primarie**
- [Repository](https://github.com/aycow/seedbench) · [Release v0.1.0-alpha.1](https://github.com/aycow/seedbench/releases/tag/v0.1.0-alpha.1) · [README](https://github.com/aycow/seedbench/blob/main/README.md)
- [Build guide](https://github.com/aycow/seedbench/blob/main/docs/development/building.md) · [Architecture](https://github.com/aycow/seedbench/blob/main/docs/development/architecture.md) · [Firmware compatibility](https://github.com/aycow/seedbench/blob/main/docs/compatibility/firmware.md)
- [Timing model caveats](https://github.com/aycow/seedbench/blob/main/docs/development/timing-model.md) · [Licensing scope](https://github.com/aycow/seedbench/blob/main/docs/licensing.md) · [Third-party notices](https://github.com/aycow/seedbench/blob/main/THIRD_PARTY_NOTICES.md).

## HOLD / esclusioni

- **Corpsesoniq Rev1:** forum del 16–17 dicembre e repository con KiCad schematic/PCB, Gerbers, production BOM/CPL e MIT hardware license. Però non ci sono firmware source, build/flash path o release; resta HOLD fino alla pubblicazione del firmware e alla verifica del device end-to-end. [Repo](https://github.com/ericscorpse/corpsesoniq-rev1) · [thread](https://community.daisy.audio/t/corpsesoniq/10074).
- **Bell:** thread del 17 dicembre è demo video/linguaggio in sviluppo; nessun compiler/release pubblico verificato. [Thread](https://community.daisy.audio/t/new-video-lets-program-a-synth-with-a-new-language-weve-been-developing/10078).
- **USB Audio Toy:** già pubblicato il 23 dicembre; nessun nuovo delta.
- **PJRC multi-channel USB:** thread di base del 2022; attività recente non prova una nuova release. [Thread](https://forum.pjrc.com/index.php?threads/usb-interface-for-multi-channel-outputs-not-just-stereo.70176/).
- **ADC capture lead:** listing PJRC Blog Project Submission non accompagnato in questa run da repo/source/hardware primario verificabile; HOLD.
- **Audio Guestbook:** discussione recente ma nessuna nuova build o firmware verificato.

## Prompt improvement for next run

- **Miglioramento:** Altstrument recent/device index ha fatto emergere SeedBench, progetto appena creato e non ancora popolare; verificare sistematicamente le date di repository/release e leggere il README e le note di limitazione prima di promuovere emulatori.
- **Debolezza:** PJRC XenForo search/indexing è incoerente e talvolta restituisce pagine forum generiche; Exa thread-specific search ha permesso di distinguere la discussione USB storica da attività recente. Per lead Blog Project Submission richiedere link repository o asset prima di investire ulteriore tempo.
- **Nuova proposta, non regola permanente:** classificare emulatori come REF_PASS quando esistono ELF path, periferiche/audio callback, build source e limiti documentati; mai usare timing model non calibrati come prova di performance hardware.
- **Recheck queue:** SeedBench dopo una release con profilo board aggiuntivo o timing calibration; Corpsesoniq dopo firmware source/build e una release con test hardware; Bell solo dopo beta/compiler pubblici.
- **Regression guard:** non confondere virtual audio/render con cycle-accurate hardware validation; non promuovere carrier board senza firmware path quando il firmware è parte essenziale del prodotto.
- **Next-run delta:** cercare nuove versioni SeedBench e verificare se l'autore pubblica una calibrazione con misure reali su Seed3; monitorare MusicBrain per un benchmark Teensy reale di ADAA.

## TL;DR

- **MusicBrain v0.5.123–.125 (24 dicembre):** nuova semantica CV/OUT e soprattutto ADAA + oversampler condiviso; Tube Amp alias −38→−69 dB e Fuzz −44→−61 dB nei test dichiarati dall'autore. Teensy CPU non misurata.
- **SeedBench v0.1.0-alpha.1 (25 dicembre):** nuovo workbench Renode per ELF Daisy, controlli virtuali, WAV offline, debug e memory/timing trace; ottimo riferimento per regression test, non per certificare timing.
- **Riutilizzo:** ADAA per saturazione/feedback del Multi-Delay; SeedBench per test DSP deterministici prima del test reale Daisy Field.
- **Limiti:** SeedBench Windows-only e non cycle-accurate; nessuna compatibilità Field; Corpsesoniq resta HOLD perché manca il firmware.
- **GitHub:** PR workflow in corso; stato merge/verifica da dichiarare solo dopo le operazioni.
