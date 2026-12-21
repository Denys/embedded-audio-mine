# Weekly Analog Audio Mine — 2026-12-21

## Previous questionnaire feedback applied

No explicit `weekly_analog` questionnaire answers were present in the persisted state. No preferences were inferred. The existing gates remained unchanged: public circuit source, explicit hardware licence for open-hardware promotion, 30-day cross-stream anti-repeat, and separate documented facts / engineering inference / unresolved assumptions.

## Outcome

**No project cleared the promotion gate this week.** This is a deliberate zero-rank result, not a shortage of search results. The most promising leads had circuit material but lacked an explicit hardware licence, or had an explicit licence but lacked enough public circuit/fabrication evidence. No filler was promoted.

The highest-value near miss is [DIYSynthMNL/Eurorack-2164-Quad-Exponential-VCA](https://github.com/DIYSynthMNL/Eurorack-2164-Quad-Exponential-VCA): its AS2164 four-channel architecture and engineering notes are unusually useful, but the project README explicitly lists the licence, BOM, Gerbers and final panel as not yet available. It is therefore **HOLD**, not open hardware.

## Ranked projects

None.

## High-value HOLD / watchlist

### 1. [DIYSynthMNL/Eurorack-2164-Quad-Exponential-VCA](https://github.com/DIYSynthMNL/Eurorack-2164-Quad-Exponential-VCA) — HOLD: licence and release completeness

**Documented.** AS2164 in PDIP-16; four exponential VCAs; normalled audio and CV chains; per-channel CV attenuator plus manual offset; bidirectional CV LEDs; TL074 transimpedance output stages; optional four-channel sum; ±12 V supply. The README includes a Rev 0.1.4 schematic PDF, Falstad simulations, prototype-panel STL, photographs, a verification procedure, and an unusually useful comparison of the design's resistor/capacitor choices against the AS2164 datasheet. It explicitly says the licence, BOM, Gerbers and final front panel are not yet available, and the PCB is still in progress.

**Engineering inference.** This is a strong reference for a low-cost quad VCA card, especially the per-channel manual bias, normalled CV/audio chain and optional mix output. The documented 100 kΩ signal input and 100 kΩ transimpedance feedback are materially higher than the datasheet's 30 kΩ reference; the author's own note flags the omitted 500 Ω input damper and different compensation. Before copying, check stability/noise with the actual AS2164 model and inspect the full schematic, not just the README block diagram. The 0–5 V CV path only gives roughly 27 dB attenuation at 3 V under the stated 110 mV/dB scaling; it does not deliver the full 90–110 dB chip mute range. Class A bias is the lower-distortion, higher-idle-current choice.

**Unresolved.** No published BOM, manufacturing files, final board, quantified noise/THD/channel matching/bleed or completed assembly guide. Hardware licence is explicitly absent. The AS2164's headline matching/noise claims are device-level specifications, not measurements of this module.

### 2. [gehel/synth](https://github.com/gehel/synth) — HOLD: licence and source audit

**Documented.** The repository contains KiCad project areas for VCO, VCF, VCA, LFO, mixer, noise and controller boards. HardLabs' board index identifies a 4-layer VCO with OP275/TL072/TL074/LM13700/TL071 and SSM2210, 94 components and test points; a 2-layer LM13700 LFO with 92 components; and a 4-layer LM13700 VCA with 78 components. HardLabs exposes part-level BOM information and direct source links.

**Engineering inference.** The VCO's SSM2210 matched dual transistor and test points suggest a more serious oscillator implementation than a minimal 3340 breakout. The 4-layer VCO/VCA layouts deserve review for expo-pair thermal coupling, high-impedance pitch nodes, reference decoupling and OTA control-current routing. The LFO's 4.7 MΩ / 3 MΩ timing and skew nodes are contamination/leakage sensitive. These are schematic/layout review targets, not verified faults.

**Unresolved.** The repository landing page exposes no root README or explicit hardware licence in the inspected listing; individual schematics, revision state, calibration and build evidence were not fully audited. Do not infer licensing from the HardLabs gallery's generic “open source” label.

### 3. [jypma/modsynth](https://github.com/jypma/modsynth) — HOLD: no explicit licence verified

**Documented.** The repository describes a collection of KiCad Eurorack designs and a KiBot/Docker export flow for schematic, PCB and Gerber generation. It includes an AS3340 VCO with octave selection, linear/exponential FM, PWM, temperature-compensation trim and a detailed calibration sequence; a PT2399 delay derived from the Encore design with a MOSFET current source intended to make delay-time regulation independent of the anti-latch-up circuit; a dual four-channel mixer; a quad attenuverter; ADSR, Steiner VCF and VCA references; and a merged shopping BOM.

**Engineering inference.** The AS3340 calibration is the most reusable piece: separate reference/scale trims, tempco null, waveform symmetry/rounding and octave checks are a useful test procedure template. The PT2399 delay's separated delay-current and latch-up functions are a useful hybrid-control direction. The automated KiBot export is also a practical pattern for reproducible schematic/PCB documentation.

**Unresolved.** No root licence file was found in the inspected repository. Several included modules are transcriptions/derivatives of third-party designs, so upstream licence and attribution scope must be resolved per module. The export script uses an older KiCad 8 container and writes most production outputs to ignored directories; the generated artefacts are not necessarily committed. The VCO README itself records obsolete-revision rework and a 1 V reference drift TODO.

### 4. [ConDarth/modulin](https://github.com/ConDarth/modulin) — HOLD: licence unclear; temperature drift admitted

**Documented.** The author reports a completed mostly-analog instrument with VCO, VCF, VCA, LFO and envelope blocks, plus input/output processing and power. The implementation relies heavily on BC548A and TL074 with common discrete parts. The README openly documents a tuning drift approaching a semitone in the third octave over a 60–80 °F ambient change, three reversed potentiometer polarities and a difficult-to-access tuning adjustment.

**Engineering inference.** The value is the end-to-end instrument integration and honest thermal/mechanical postmortem, not a precision oscillator reference. The temperature result strongly motivates a measured tempco/thermal-coupling study rather than simply increasing trim range.

**Unresolved.** Explicit hardware licence was not found; the public README and images do not establish that all editable circuit/PCB source is present or reusable.

### 5. [nickajeglin/Eurorack-pcbs](https://github.com/nickajeglin/Eurorack-pcbs) — HOLD: licence and provenance

**Documented.** The author reports a VCA ready to build with DigiKey BOM and a VCO ready to build with DigiKey BOM (V2.0; V1.0 requires rework). The repository includes easy-to-solder THT/1206 designs and faceplate drill templates. The author states that the project is likely at its final commit and that some source material was lost. The README also admits the V1 mixer supply-rail error, an LFO low-frequency stall, and that permission had not been obtained for some derivative designs.

**Engineering inference.** The VCA/VCO BOMs and VCO V2.0 are worth source-level follow-up, but the explicit provenance caveat makes the VCS/LFO derivatives unsuitable for reuse without permission. The power-header/rework notes should be treated as revision-specific errata.

**Unresolved.** No explicit repository hardware licence was verified. The README's “ready to build” status is not equivalent to independent electrical validation.

### 6. [SiGNAL Modular Synthesizer](https://hackaday.io/project/203016-signal-modular-synthesizer) — HOLD: documentation-only source

**Documented.** The Hackaday page lists two SSI2131 VCOs, a diode-ladder low-pass VCF, differential-pair VCA, 555 monostable envelope, relaxation LFO, PT2399 delay, op-amp mixer/LPF and a Class-A stereo output/panner. It lists nine files, including module-level PDF schematics and a report link. Boards are described as two-layer KiCad designs with aluminium PCB faceplates.

**Engineering inference.** This is an unusually broad student-built analog module set; the combination of SSI2131 oscillators with a discrete diode ladder and differential-pair VCA could be useful as a voice-card architecture reference. The Class-A output stage and shared digital display/control should trigger a review of supply-current return paths and analog/digital coupling.

**Unresolved.** No explicit hardware licence, editable KiCad source, BOM, Gerber package, measured performance or detailed build evidence was verified. PDF schematics alone do not make this open hardware.

### 7. [brer-rabbit/zoxnoxious](https://github.com/brer-rabbit/zoxnoxious) — HOLD: 30-day cross-stream repeat

**Documented.** The repository has GPL-3.0 metadata and KiCad voice cards for AS3340, AS3372 VCF/VCA, SSI2130/AS3394 dual voice and a Pole Dancer multimode filter, with a Raspberry Pi/VCV Rack host and autotune deep-dive material.

**Reason.** It was featured in the Codex weekly history on 2026-12-01. The 30-day hard repeat window has not expired. Additionally, verify whether the GPL-3.0 repository licence clearly covers hardware design files, or whether a distinct hardware licence is supplied, before future promotion.

### Other HOLD / rejected leads

- **MAD 1.1 — Modular Audio Devices** ([Hackaday](https://hackaday.io/project/99863-mad-11-modular-audio-devices)): impressive Teensy control/audio ecosystem with AS3340 VCO, AS3320 VCF and AS3360 dual VCA. However, the project page has no downloadable files or explicit licence; the logs describe prototype defects and delayed board revisions. HOLD.
- **DIY Modular Analog Synthesizer** ([Hackaday](https://hackaday.io/project/206761-diy-modular-analog-synthesizer)): new low-SEO personal project, but still at first oscillator-learning/build stage; no circuit-source release, PCB, BOM or licence. Watch only.
- **MSynth Polivoks VCO** ([primary schematic PDF](https://cdn.hackaday.io/files/1891248091481216/MSynth-Polivoks-VCO.PDF)): useful complete schematic with octave selection, 1%/0.1% resistor networks, FM/1 V-octave conditioning and trim points; no explicit licence, editable EDA, BOM, build evidence or calibration results verified. HOLD.
- **MFOS Modular Synth Hackaday build** ([project](https://hackaday.io/project/47158-mfos-modular-synth)): useful KiCad transcription and Gerber archive lead; derived MFOS design lineage/licence and current revision/build evidence unresolved. HOLD.
- **AnalogSynthChip** ([Hackaday](https://hackaday.io/project/159795-analogsynthchip)): old DIP-28 analog VCO concept, no current source package or licence evidence. HOLD.
- **Cello-like mostly analog synth** ([Hackaday log](https://hackaday.io/project/161618-cello-like-mostly-analog-synth/log/153824-vco-vca-vcf)): MCU-derived oscillator outputs via CS4344 DACs are interesting but the rest of the analog blocks lack complete electronic documentation. REF lead only.
- **DIYSynthMNL AS2164 VCA** was not a duplicate of the prior DIYSynthMNL PT2399 delay publication; the exact AS2164 repo is new to the trackers, but its explicit no-licence/no-BOM/no-Gerber status blocks promotion.
- **HardLabs gehel VCO/LFO/VCA boards** are not ranked separately from their source repository. The gallery is a discovery index, not the hardware author or licence authority.
- **DIYStompboxes PT2399 threads** (dual delay, three-chip reverb, tap-tempo, LFO ticking and latch-up) remain forum discovery signals. They contain valuable troubleshooting, but no new primary-licensed and fully sourced project was verified.
- **3374 VCO / alanbog** remains a selected similarity reference, not a new discovery.
- **TouchSynth, xdylanm/vca-module and Loudest Warning Func** are hard repeats from 2026-12-14 and were not eligible this week.

## Manufacturer / foundation findings

- [Sound Semiconductor](https://www.soundsemiconductor.com/) currently exposes AN701 filter design, AN702 one-knob compressor, AN703 compandor, and EVB2130 / EVB2140 / EVB2190 resources. These are primary design references, not automatically open-hardware projects.
- [THAT Corporation design support](https://thatcorp.com/design-support/) remains a useful source for preamp, VCA, RMS detector and dynamics topologies, SPICE models and demo systems. Its design-note index now displays an EOL notice for several ICs and an SSM2164 alternative note pointing to the THAT2162 dual Blackmer VCA. Check current lifecycle and availability before choosing a part.
- [Spin Semiconductor AN-0001](https://www.spinsemi.com/Products/appnotes/spn1001/AN-0001.pdf) explains the FV-1's two sine and two ramp LFOs and how a modulated delay-memory read pointer creates chorus/flanging. Useful topology reference, not a licence to copy the manufacturer's reference design.
- Coolaudio V2164D/M documentation gives a useful device-level baseline (including typical noise, THD, channel separation and gain matching), but those datasheet figures must not be attributed to a finished module without board-level measurements.

## Discovery audit

**Profile:** `weekly_deep`.

**Candidate pool:** 20 plausible project/architecture leads reviewed before ranking; 0 promoted.

**Domain coverage:** 23 distinct domains searched or independently checked; 22/23 (95.7%) outside GitHub. Domains included GitHub, GitLab, Codeberg, SourceHut, Hackaday.io, HardLabs, Mod Wiggler, SynthDIY/SDIY, electro-music, Look Mum No Computer Discourse, DIYStompboxes, FreeStompboxes, PedalPCB, Electric Druid, North Coast Synthesis, Eddy Bergman, PCBKit, Sound Semiconductor, THAT Corporation, Spin Semiconductor, TI and Music Tribe/Coolaudio document hosting.

**Source classes:** repository/code hosts; specialist forums; personal engineering blogs; project/build-log hubs; curated synth resource directories; PCB/BOM index; manufacturer product/document hubs; datasheets/application notes/evaluation boards.

**Independent query families:** topology/component-led (AS2164, LM13700, SSI213x/214x/216x, AS3340, PT2399); artifact-led (KiCad, schematic PDF, BOM, Gerber, calibration); host-specific (GitLab/Codeberg/SourceHut/Hackaday/GitHub); lineage/backlink (derivative circuits, original authors, build logs); manufacturer lifecycle/application-note verification.

**Revalidation:** due pages directly or through primary/indexed evidence included HardLabs board gallery, Hackaday synthesizer hub, Sound Semiconductor product/download hubs, THAT design-note hub, Spin Semiconductor FV-1 note, and DIYStompboxes indexed thread surfaces. Sound Semiconductor, THAT and Hackaday pages were confirmed live. DIYStompboxes remains degraded because search-indexed threads were available but direct forum retrieval was not completed. Mod Wiggler and Look Mum No Computer were not directly revalidated in this pass; preserve prior statuses and recheck next run. Codeberg and electro-music were blocked by the current retrieval tool; SourceHut was not directly accessible. Do not infer that those services are dead.

**New registry rows:** HardLabs board gallery; THAT Corporation design-support hub; SiGNAL Hackaday project page; recent DIY Modular Analog Synth project page; Spin Semiconductor FV-1 AN-0001.

**Status changes:** no page was proven dead or moved this run. The DIYStompboxes row remains `degraded` with a fresh note that indexed results are visible but direct access is not confirmed. Existing blocked/moved histories were preserved.

**Post-shortlist lanes:** (1) manufacturer/lifecycle and primary application-note lane (Sound Semiconductor, THAT, Spin, Coolaudio/TI); (2) alternative-forge/forum/archive and project-hub lane (GitLab, Codeberg, SourceHut, Hackaday, specialist pedal/synth forums, HardLabs). Neither produced a project that passed both circuit-source and licence gates. The no-promotion stop is supported by two independent batches returning no new eligible project, not by the first few search results.

## Tracker and selected-project state

No ranked items; therefore no rows are proposed for `data/published-repo-log.csv`, `data/selected-projects.csv`, or `data/common-anti-repeat-index.csv`. HOLD items remain research leads only.

## Prompt improvement for next run

- **Improved:** exact-part discovery through HardLabs surfaced a multi-board LM13700 synth repository and exposed a useful board-level BOM index; primary repository/licence checks prevented false promotion.
- **Weak:** alternative forge direct access and forum pagination remain unreliable; several high-value candidates expose PDFs or PCB layouts without explicit hardware licences.
- **Next-run search debt:** revisit DIYSynthMNL only after it adds a hardware licence, BOM and fab-ready PCB; audit gehel/synth board-level schematic and licence scope; resolve jypma/modsynth upstream licences and module provenance; check whether SiGNAL publishes native EDA/BOM/licence; follow the new Hackaday student project only after actual circuit release; revalidate Mod Wiggler, SourceHut and electro-music; search for licensed AS2164/SSI2164 quad VCA implementations and SSI2140/SSI2190 filters with measured hardware.
- **Rule delta:** no durable gate change. Keep the primary circuit and explicit licence gates; do not let an index's “open source” label substitute for the original repository's licence.

## Feedback / Tuning Questionnaire

Reply with codes such as `Q1=B Q2=A Q3=C`; silence will not be interpreted as feedback.

1. **Q1 — Next-run balance:** A) more reusable circuit blocks; B) complete analog instruments; C) equal mix.
2. **Q2 — Topology priority:** A) modern SSI/AS/ALFA parts; B) discrete/classic OTA/ladder; C) BBD/PT2399/FV-1 hybrids; D) no boost.
3. **Q3 — Licence gate:** A) strict explicit hardware licence only; B) keep exceptional source-available projects in REF_PASS with licence clearly marked; C) no change.
4. **Q4 — Evidence priority:** A) measured noise/THD/tracking/calibration; B) editable EDA/BOM/Gerbers; C) completed build evidence; D) balanced.
5. **Q5 — Source-lane boost:** A) personal engineering blogs; B) specialist forums; C) alternative forges; D) manufacturer design notes; E) balanced.
6. **Q6 — Project scale:** A) Eurorack/submodules; B) pedals/desktop; C) standalone instruments; D) no preference.
7. **Q7 — Digital assistance:** A) autotune/MCU calibration; B) DAC-controlled trims/routing/presets; C) purely analog; D) no boost.
8. **Q8 — Output depth:** A) shorter shortlist; B) deeper HOLD/source audit when no item passes; C) more circuit-level calculations.

## TL;DR

- **Nessuna promozione questa settimana:** i candidati migliori hanno ancora licenze hardware assenti o sorgenti di fabbricazione incomplete.
- Il near-miss più interessante è il [quad VCA AS2164](https://github.com/DIYSynthMNL/Eurorack-2164-Quad-Exponential-VCA): buona architettura e analisi del gain law, ma niente licenza, BOM o Gerber.
- [jypma/modsynth](https://github.com/jypma/modsynth) offre VCO AS3340 con calibrazione dettagliata e delay PT2399; resta HOLD finché non si chiariscono licenze e provenienza dei circuiti.
- [gehel/synth](https://github.com/gehel/synth) merita audit schematico: VCO/LFO/VCA su LM13700 e SSM2210, ma licenza non verificata.
- Le note di Sound Semiconductor, THAT e Spin sono ottime basi tecniche, non progetti open hardware. Nessun tracker di pubblicazione è stato modificato.
