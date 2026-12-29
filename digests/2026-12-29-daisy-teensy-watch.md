# Daisy / Teensy Watch — 2026-12-29

**Scan window:** since the 2026-12-28 successful scan, with overlap. **30-day cutoff:** 2026-11-29 (Europe/Zurich).  
**Repository baseline:** `Denys/embedded-audio-mine` main `2d96e42f764eeb4595ecfe6aa9283a239005cbff`.

## Executive summary

Three material findings qualify:

1. **DaisyBench v0.1.3–v0.1.6** — repeat authorized: substantial DaisySP/SD simulation support, DSP starter projects and a Daisy Pod profile.
2. **SeedBench v0.1.0-alpha.2** — repeat authorized: first Windows installer and a held-out physical Seed3 timing-calibration study.
3. **D-TRK v2.5.0** — old publication's 30-day window had expired; new Teensy 4.1 firmware HEX and meaningful audio-path/UI changes.

PJRC was searched separately. No new PJRC Audio Projects firmware/hardware release qualified. A new PJRC feature article for microDrumSampler is retained on HOLD because its source repository has no current firmware delta and no reproducible build/flash path or editable PCB/schematic evidence.

## 1. DaisyBench v0.1.3–v0.1.6

**Lane:** REF_PASS · material repeat of the 2026-12-28 v0.1.2 alert.  
**Verified releases:** v0.1.3 (2026-12-28 06:22 UTC), v0.1.4 (21:56 UTC), v0.1.5 (23:37 UTC), v0.1.6 (2026-12-29 00:43 UTC).  
**Primary:** [Repository](https://github.com/code-alt/DaisyBench) · [Releases](https://github.com/code-alt/DaisyBench/releases) · [v0.1.5](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.5) · [v0.1.6](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.6) · [Pod/starter commit](https://github.com/code-alt/DaisyBench/commit/e46e70cc15a9e1bb19c820d94375379971b2f8f5) · [Pod outline commit](https://github.com/code-alt/DaisyBench/commit/f6116c4895fddd932784094081c109acab8a1dd9).

### What changed

- **v0.1.3:** DaisySP LGPL effects including `ReverbSc`, `MoogLadder` and `Compressor` now run in the host simulation and compile for Daisy without Makefile changes. Project-local `sdcard/` emulation supports read/write/play/record. The checker reports files/buffers in local or other memory that a real Daisy SD-card DMA path cannot reach. `daisybench-test inspect` lists files left on the card. All but three Electrosmith Seed examples reportedly run unchanged. CMSIS-DSP source files can be built for the board, but `arm_math.h` is still unavailable in the simulation.
- **v0.1.4:** simulation crashes now resolve to the user's source line, including calls into DaisySP/libDaisy.
- **v0.1.5:** starter projects for tone, synth, delay, drum machine and looper, each with a wired board and tests. Adds a Daisy Pod profile with its controls, MIDI input and audio jacks, following Electrosmith schematic/libDaisy definitions.
- **v0.1.6:** adds a Pod-shaped board outline and lets a Pod project start bare.

### Implementation and hardware relevance

The useful new path is not the UI: it is the growing host compatibility layer for DaisySP, SD storage and real project starters. For the Custom Pedals Multi-Delay, inspect the delay/looper starter and use it as a regression harness for parameter sweeps, feedback stability, SD sample loading and effect bypass transitions. Keep all callback deadline, DMA reachability and memory-placement acceptance on physical hardware.

**Build/flash:** documented Rust workspace build/test plus Daisy ARM toolchain bootstrap; GUI and CLI test paths remain available. The release provides a Windows 10/11 x64 ZIP (v0.1.6 asset 150,103,584 bytes). The real-board path is USB DFU via `daisy-link`; the app includes compilers/libDaisy/DaisySP.

**License/caveats:** project MIT; third-party notices remain relevant. Windows-only and unsigned. The Pod profile is derived from the schematic and `daisy_pod.h`, but the author explicitly has not compared it with a physical Pod. No Daisy Field profile. CMSIS `arm_math.h` simulation gap remains.

## 2. SeedBench v0.1.0-alpha.2

**Lane:** REF_PASS · material repeat of the 2026-12-26 alpha.1 alert.  
**Verified release:** 2026-12-28 00:25 UTC.  
**Primary:** [Repository](https://github.com/aycow/seedbench) · [alpha.2 release](https://github.com/aycow/seedbench/releases/tag/v0.1.0-alpha.2) · [timing model and validation](https://github.com/aycow/seedbench/blob/main/docs/development/timing-model.md) · [build guide](https://github.com/aycow/seedbench/blob/main/docs/development/building.md) · [licensing](https://github.com/aycow/seedbench/blob/main/docs/licensing.md).

### What changed

- First Windows 11 x64 installer; the release also carries source ZIP and SHA-256 manifest.
- New M31.1 Seed3 timing-calibration report, comparing predictions against held-out physical measurements.
- The study covers 30 application families, 512 blocks per family and 12 detailed traces per family. Reported median absolute percentage error is **3.68%**, P95 is **11.44%**, largest median-cycle underestimate **16.16%**, and Spearman rank correlation **0.9982**. Digital output fingerprints matched in 15,360/15,360 application runs.
- The 15 original DSP families compiled with `-O2` report 1.82% median error; 15 isolated DaisyExamples callbacks compiled with `-Os` report 6.98%. These groups differ in code and compiler settings.

### Why it matters / adaptation

This changes SeedBench from an explicitly uncalibrated emulator into a useful *bounded callback-cost estimator* for a subset of Seed3 execution paths. It is worth testing as a pre-HIL regression and relative profiling tool, not as an acceptance substitute.

For Multi-Delay: replay the same recorded control/audio fixture against two firmware builds, retain ELF digest/model/profile/trace, compare PCM fingerprints and callback estimates, then validate actual callback cycles with a physical Seed/Field timer or CYCCNT capture. Treat Field as a separate calibration target.

### Scope and caveats

Calibration is specifically for verified 400 MHz Seed3 clock configuration, fixed stereo DMA framing, supported 48/96 kHz paths and internal-memory workloads. It does **not** prove full-system deadline safety, external SDRAM timing, Seed2 timing, or live input latency. Model estimates are not hardware utilization guarantees. Windows installer is unsigned; source and SHA-256 are provided. Original project code is Apache-2.0, but third-party licensing (including SoftFloat's upstream terms) must be checked separately before redistribution or commercial integration.

## 3. D-TRK v2.5.0

**Lane:** STRONG_PASS · previous publication 2026-10-23; 30-day repeat window expired 2026-11-22.  
**Verified release:** 2026-12-28 08:58:14 UTC; commit `0f3bbf6a91e7275ab1bbc6ba0da3eae3a871d657`.  
**Primary:** [Repository](https://github.com/deemonoise/D-TRK) · [v2.5.0 release](https://github.com/deemonoise/D-TRK/releases/tag/v2.5.0) · [release commit/diff](https://github.com/deemonoise/D-TRK/commit/0f3bbf6a91e7275ab1bbc6ba0da3eae3a871d657) · [Teensy output source](https://github.com/deemonoise/D-TRK/blob/main/src/teensy/audio_out.cpp).

### What changed

- New standalone TrimUI Brick Linux groovebox OS, with ALSA low-latency output, USB Audio/MIDI, BLE MIDI Central, USB mass storage, RGB controls and SHA-256-verified atomic OTA.
- Direct WAV SamplePicker from instrument/sample and kit lanes; SONG start/stop from Shift+Play on the hardware and console ports.
- New signal-gated **HP-TPDF dither** via `Synth::renderDithered` on the live audio output path, aimed at reducing low-level truncation harmonics in quiet 808/909 tom tails. Offline rendering and tests deliberately continue to call the undithered renderer to remain bit-exact.
- Source release commit changes 62 files (+8,413/−101).

### Teensy hardware and build

Main DIY target: WT32-SC01 Plus (ESP32-S3 tracker UI) linked over 3 Mbaud UART to a Teensy 4.1 synth board. Audio is via Teensy Audio Shield Rev D / SGTL5000; optional 8 MB PSRAM, microSD, battery/charger and external controls are documented. Release contains `d-trk-v2.5.0-teensy41.hex` (2,416,644 bytes; SHA-256 `c267e82d972d05595910d624cf9bef5673011f507cdf5323bd7dd5fb759ea3c6`).

Build uses PlatformIO:
```sh
pio run -e teensy41
pio run -e wt32
python3 scripts/verify.py
```
First Teensy flash is via USB and PJRC Teensy Loader; later synth updates can be delivered from the tracker. Firmware/tests/scripts/docs are GPL-3.0-only; enclosure and wiring are CERN-OHL-S-2.0. Third-party dependencies retain their own licenses.

### Why it matters / adaptation

The most transferable DSP detail is the explicit separation between the real-time quantized output path and bit-exact offline rendering. For Multi-Delay, test signal-gated TPDF only at the final integer-output conversion and compare low-level decay tails, idle noise, dither spectrum and CPU cost. Do not dither the floating-point feedback loop itself; that changes the noise floor and can accumulate through repeats. The sample picker and per-player architecture are also useful references for independent trigger/sample voices.

**Caveat:** the release notes describe the dither's intended audible improvement but do not provide a new quantitative THD/noise or CPU benchmark. No Daisy target is claimed.

## 4. Leads held or rejected

- **UTZbox/microDrumSampler:** PJRC feature page published 2026-12-23; Teensy 4.0 + Audio Rev D, two trigger inputs, preset switch, raw PCM16/44.1 kHz SD samples, battery monitoring and amp-shutdown output. Repository is AGPL-3.0, but its latest commit is 2026-01-05; no reproducible build/flash path or editable PCB/schematic was verified. HOLD, not an alert.
- **PJRC “Updated 8x8 and 16x16 audio”:** current forum index surfaced the topic as active, but the canonical thread starts 2024-08-03 and the retrieved thread content ends 2024-09-03. Companion board repository's latest commits are October 2026. No new December firmware/hardware delta verified.
- **DaisyFX / MusicBrain:** no material delta after the latest published records.
- **OndaKit:** remains watch-only until the public app opens; inspect generated source, license and target build before promotion.
- Other repeated Daisy leads (USB Audio Toy, BluemchenCsound, Secret/Legio, Corpsesoniq) were checked against current records and did not qualify for a new alert.

## Search audit

Discovery was separated into Daisy Community Projects/Examples, PJRC Audio Projects, GitHub, and independent project/release indexes. Candidate pool included 13 plausible projects across GitHub, Codeberg, Daisy/PJRC forums, project sites and the Altstrument index. Primary release/commit/source evidence was required; forum listing activity and search indexing dates were not treated as release dates. No manufacturer/core-library update was promoted to FOUNDATION_UPDATE.

## TL;DR

- **DaisyBench v0.1.3–v0.1.6:** DaisySP effect/SD emulation, starter delay/looper projects and a schematic-derived Daisy Pod profile; unsigned Windows-only package, Pod not physically compared, no Field target.
- **SeedBench alpha.2:** first installer plus held-out Seed3 callback calibration (3.68% median / 11.44% P95 error); bounded Seed3 internal-memory model, not full-system or SDRAM timing.
- **D-TRK v2.5.0:** Teensy 4.1 HEX, direct SamplePicker/SONG controls and signal-gated HP-TPDF on live output; useful for final-output dither experiments, not the floating feedback loop.
- **Highest practical reuse:** DaisyBench starter regression fixtures; SeedBench relative callback profiling; D-TRK's bit-exact offline vs dithered real-time output split.
- **Limitations:** no physical Daisy Field validation; SeedBench calibration scope is narrow; D-TRK has no new quantitative audio/CPU benchmark; microDrumSampler remains HOLD.
- **GitHub persistence:** PR #89 merged; post-merge main sync and six-file verification completed at `f12e26ef1dca3e930ab8eef7c1e0fa1877fb6400`. No CI is configured. Self-review completed; Copilot review was unavailable because the review quota was exhausted.
