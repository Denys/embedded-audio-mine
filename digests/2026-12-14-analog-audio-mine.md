# Weekly Analog Audio Mine — 2026-12-14

## Previous questionnaire feedback applied

No explicit `weekly_analog` questionnaire answers were recorded after the previous committed digest. The broad weekly scope, strict public-circuit and licence gates, 30-day anti-repeat rule, and evidence-class separation therefore remained unchanged.

## Outcome

Three projects cleared the promotion gate. The b:art Dual SSI2130 VCO Core remained a selected similarity anchor only. “Documented” below means present in the cited primary source or repository revision; “inference” is engineering judgment; “unresolved” marks a missing build, measurement, or correspondence check.

| Rank | Project | Lane | Licence | Current-revision evidence | Principal limit |
|---:|---|---|---|---|---|
| 1 | [cpldcpu/TouchSynth](https://github.com/cpldcpu/TouchSynth) | **STRONG_PASS** | MIT whole repository | `measured_build` | One rev 0.1 board; flash calibration persistence, MIDI, touch scan rate, mains-adapter hum and broader validation remain open |
| 2 | [xdylanm/vca-module](https://github.com/xdylanm/vca-module) | **PASS** | MIT whole repository | `measured_build` | No Gerber release and no noise, THD, feedthrough, frequency/headroom, temperature or channel-matching data |
| 3 | [loudest_warning_modules/func](https://gitlab.com/loudest_warning_modules/func) | **PASS** | CC BY-SA 3.0 whole repository | `functional_build` | No module measurements or calibration; AD633 dominates cost and SMD/DIP pinouts differ |

## 1. cpldcpu/TouchSynth — STRONG_PASS

**Lane and canonical source.** Personal engineering blog plus canonical GitHub repository, inspected at commit `992261689cf4d881c64d0cc2684bfc19d8c6c514` (2026-11-28).

**Documented topology and source.** TouchSynth is a 100 × 100 mm four-layer monophonic instrument. A CH32V006 on board 1 drives a TL072 integrator/reset DCO, pulse and sub outputs, GPIO noise, a discrete BC847BS four-pole transistor-ladder VCF with exponential current control and self-oscillation, and a differential-pair VCA. Four 46.9 kHz PWM channels with two-bit dithering generate nominally 12-bit control voltages. An eight-bit R-2R trim DAC corrects VCA feedthrough, and an audio loopback into the MCU ADC supports automated tests and calibration.

The MIT repository contains generated native KiCad 10 schematic/PCB source, the seven-sheet schematic PDF, Python single-source design and fabrication generators, ngspice models and simulations, behavioral model, firmware, bench tooling, a verification plan, a roughly 40-page design report, raw CSV results, photographs, plots and board-1 audio. The production directory itself is gitignored; Gerbers, drill, JLC BOM and CPL are reproducible through `hw/fab.py` rather than committed release artifacts. Licence status: `verified_open_hardware` in practical repository scope, although MIT is a generic rather than hardware-specific licence.

**Documented electrical and calibration evidence.** Board 1 draws 25 mA at 9 V with the MCU running and LEDs off. The DCO measured −0.28 to +0.26 cent over eleven notes C2–C7 relative to the same MCU clock, while the uncalibrated saw amplitude varied −0.9/+1.2%. Filter self-oscillation began at 3.05–3.17 V; tracking measured 2.01 oct/V from 89 Hz to 12.1 kHz. VCA gain followed simulation within −0.23/+0.05 dB over the reported sweep, off attenuation was at least 81 dB, and trim code 104 reduced the default −33 mV CV step to 0 ±2 mV. The 50/100 Hz components measured −82/−79 dB relative to 1.33 Vpp, but broadband 20 Hz–5 kHz noise was marginal at −54 dB against a −60 dB target. These are author measurements from one board, not independent replication. Simulated VCA THD figures are not represented as measured board performance.

**Engineering inference.** The four-layer signal/GND/split-power/signal stack is sensible, but LED/shift-register edges, PWM return currents and the digital-noise GPIO remain likely coupling paths into the ladder, reference and VCA. The report already observes a slow VCA opening tail consistent with transistor self-heating and about 5.8 mV PWM-carrier coupling in experimental DAC mode. Capacitive touch pads also produced ghost touches during long sessions. A production revision should store calibration before enabling the VCA, separate high-current LED/PWM return paths more aggressively, characterize multiple boards and temperatures, and add spectral tests with representative external adapters.

**Parts and assembly.** The author reports 40 BOM lines, 196 machine placements and about USD 3.65 in JLC basic/promotional parts, with MCU, headers and optional MIDI parts hand fitted. BC847BS matched pairs, TL07x/LM324-class amplifiers and the WCH MCU are current parts, but a four-layer 242-part board plus hand-soldered MCU makes assembly moderate rather than beginner-level.

**Adaptation ideas.** Reuse the DCO-loopback-calibration path as a production self-test core; persist pitch, cutoff, VCA and touch calibration with version and temperature metadata; expose the R-2R trim as a DAC-controlled mute/feedthrough correction block; and split the voice into a reusable analog card plus a controller/preset board. A Polykit-like derivative should retain raw test CSVs and acceptance thresholds, not just audio demos.

**Unresolved.** T3 touch scan timing and T14 MIDI were not run; MIDI hardware is optional and unpopulated; absolute pitch inherits MCU-clock error; calibration storage in flash is unfinished; only one rev 0.1 board is documented; broadband noise, mains-adapter susceptibility, long-term drift, ESD and multiple-unit statistics remain open.

**Primary sources:** [repository](https://github.com/cpldcpu/TouchSynth); [engineering article](https://cpldcpu.github.io/2026/11/14/touchsynth/); [board recordings and measured plots](https://cpldcpu.github.io/TouchSynth/); [design report](https://github.com/cpldcpu/TouchSynth/blob/main/docs/report/touchsynth_report.pdf); [verification plan](https://github.com/cpldcpu/TouchSynth/blob/main/docs/verification_plan.md).

## 2. xdylanm/vca-module — PASS

**Lane and canonical source.** PCB/project index discovery followed by canonical GitHub inspection at commit `beef1c1d3b68acb1bec45e683b8d0c0a80d624e1` (2025-11-04).

**Documented topology and source.** This is a 2 HP dual DC-coupled linear Eurorack VCA using the two LM13700 OTA cells. Each positive 0–10 V control input drives a BC557 voltage-to-current stage; 68 kΩ/15 kΩ/100 kΩ scaling targets about 55.3 µA/V and 443 µA at 8 V. The audio path divides a nominal 10 Vpp input to keep the OTA differential input near 10 mV, then a 56 kΩ transimpedance stage targets unity gain at an 8 V envelope. The module runs from ±12 V and the documentation states about 10 mA per rail.

The MIT repository provides native KiCad schematic/PCB/project files for two board variants and a faceplate, schematic PDF, BOM CSV/render, design notebook, theory derivation, assembly and calibration instructions, a populated-module photograph and a measured gain plot/table. There is no tagged Gerber/fabrication archive. Licence status: `verified_open_hardware` in repository scope using generic MIT terms.

**Documented electrical and calibration evidence.** Calibration applies a 440 Hz, 8 Vpp signal plus 1 V DC CV and trims the output mean toward 0 V. The measured table rises from 1.20 Vpp at 1 V CV to 10.72 Vpp at 10 V CV; its fitted gain is `A = 0.017 + 0.13·Vcv`. At 8 V CV the measured gain is 1.06 V/V versus a calculated 1.04 V/V. TI still marks LM13700 active.

**Engineering inference.** The extremely attenuated OTA input trades distortion margin for input-referred noise and resistor-ratio sensitivity. DC coupling makes residual offset, CV feedthrough and thermal drift more important than the single 440 Hz gain sweep shows. The narrow 2 HP mechanics, mixed SOIC LM13700/DIP op amp and jack/pot crowding deserve inspection for hand-solder access, return-current routing and crosstalk. Ferrites and Schottky protection are present, but the published evidence does not establish reverse-power fault behavior or high-frequency stability.

**Parts and assembly.** LM13700 SOIC, BC557, TL074-class op amp, common diodes and passives remain readily obtainable. Assembly is moderate: one SOIC IC, through-hole controls and dense 2 HP mechanics. The missing Gerbers add a KiCad fabrication/export step.

**Adaptation ideas.** Add selectable 5/8/10 V unity ranges, precision DAC control with stored zero/unity calibration, hard mute, per-channel offset test points and an automated sweep for gain law, THD+N, feedthrough, headroom and temperature. The linear V-to-I cell is a clean reusable reference for envelope-driven VCAs and panners.

**Unresolved.** No measurement establishes noise, THD, control feedthrough, audio bandwidth, maximum unclipped level, input/output impedance, thermal drift, channel matching, current tolerance or protection behavior. The photograph and measurement imply a working build but no independent replication was found.

**Primary sources:** [repository](https://github.com/xdylanm/vca-module); [PCBKit index](https://pcbkit.io/boards/xdylanm/vca-module); [design theory](https://github.com/xdylanm/vca-module/blob/main/docs/theory.md); [assembly and measurements](https://github.com/xdylanm/vca-module/blob/main/docs/assembly.md); [TI LM13700](https://www.ti.com/product/LM13700).

## 3. loudest_warning_modules/func — PASS

**Lane and canonical source.** GitLab/alternative-forge lane, inspected at commit `65c85959076feef22da4bc384f24543e2722fe17` (2021-04-11).

**Documented topology and source.** Func places an AD633 four-quadrant multiplier on ±12 V rails with carrier attenuation, simultaneous AC- and DC-coupled modulator inputs, voltage-controlled offset, initial gain, and multiply/divide switching. The same circuit can act as AM/ring modulator, crude VCA, attenuverter, two-input mixer, DC source, squarer/waveshaper, tremolo and intentional soft-clipping distortion.

The CC BY-SA 3.0 repository provides two legacy KiCad revisions, schematic PDF, BOM ODS, version-2 Gerbers/drill/ZIP, panel SVG/PDF/drill drawing, wiring SVG, and front/back/side photographs. The author explicitly states the project is confirmed working. Licence status: explicit reusable whole-repository licence, but Creative Commons is generic rather than hardware-specific.

**Documented component evidence.** Analog Devices marks AD633 and the listed PDIP/SOIC orderable models `PRODUCTION`. The current data sheet specifies ±8 to ±18 V supplies, four-quadrant operation, 10 V scale factor, typical Y-input nonlinearity below 0.1%, output-referred noise below 100 µV RMS over 10 Hz–10 kHz, 1 MHz bandwidth and 20 V/µs slew rate. Those are IC specifications, not measurements of this module.

**Engineering inference.** Divide mode and deliberate overdrive can push the surrounding op amps, clamps or AD633 inputs outside the most linear region; exact headroom depends on pot settings and source levels. A multiplier module is especially sensitive to carrier/modulator DC offsets and bleed, so ground impedance, pot wiring and front-panel cable routing matter. The old two-layer layout should be checked for decoupling loop area and input/output separation before a production run. AD633 thermal dissipation is modest at ±12 V but its offset/gain drift and the module’s passive tolerances will affect null depth.

**Parts and assembly.** Passives and panel hardware are ordinary, while the AD633 is current but comparatively expensive. The repository warns that SOIC and DIP pinouts differ, so adapter-based substitutions are unsafe without a purpose-designed mapping. Assembly burden is moderate and includes front-panel wiring.

**Adaptation ideas.** Recast the block as a calibrated bipolar VCA/ring-mod card with input/output scaling options, carrier-null and symmetry trims, test points, and a DAC-controlled offset for preset recall. A modern revision should publish KiCad-current sources, a transfer-function sweep, carrier rejection, THD+N, noise, bandwidth and thermal-null data.

**Unresolved.** No module-level supply current, gain error, carrier rejection, CV feedthrough, noise, THD, bandwidth, clipping threshold, offset-temperature drift or calibration procedure was found. Physical photographs establish function but not the electrical limits.

**Primary sources:** [GitLab project](https://gitlab.com/loudest_warning_modules/func); [version-2 source](https://gitlab.com/loudest_warning_modules/func/-/tree/master/hardware/version_2); [Analog Devices AD633 product page](https://www.analog.com/en/products/ad633.html); [AD633 data sheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad633.pdf).

## HOLD, rejected and duplicate log

| Candidate | Decision | Reason |
|---|---|---|
| [Circle Circuits Motherboard](https://github.com/Circle-Circuits/motherboard) | HOLD / strong fabrication reference | CERN-OHL-P archive is unusually complete for a configurable Big Muff platform, but topology novelty is low and no gain, noise, frequency-response, clipping, current or bypass measurements were found. |
| [kgiorgi/synthy](https://github.com/kgiorgi/synthy) | HOLD / current-revision physical proof | MIT KiCad, BOM, Gerbers and timer simulation exist for the USB-powered 555/4017 sequencer, but the repository shows renders/test instructions rather than unambiguous populated-board evidence or measurements. |
| [zetapersei/modular-sound-synthesizer](https://github.com/zetapersei/modular-sound-synthesizer) | HOLD / source-only | GPL-3.0 hierarchical KiCad covers VCO, PAiA 4730 VCF, VCA, ADSR, LFO, noise, mixer and keyboard encoder, but the README explicitly says build/test state is unspecified. |
| [Ramon-Esteve/polyphonic-synth](https://github.com/Ramon-Esteve/polyphonic-synth) | HOLD / lineage | Valuable breadboard VCO bring-up and measurement trail, but analog blocks derive from mki x es.EDU; repository MIT terms do not alone resolve upstream hardware rights or establish a finished integrated instrument. |
| [Windfisch/analog-synth](https://github.com/Windfisch/analog-synth) | DUPLICATE / unchanged | Published 2026-07-01 and rechecked previously; no new complete-system evidence justified another promotion. |
| [gligli/overcycler](https://github.com/gligli/overcycler) | DUPLICATE / unchanged | Published 2026-07-12; current resurfacing did not add a qualifying material delta. |
| [DIYSynthMNL/Eurorack-PT2399-Delay](https://github.com/DIYSynthMNL/Eurorack-PT2399-Delay) | DUPLICATE/HOLD | Previously published and repeatedly held; current project still lacks explicit licence, released Gerbers and consolidated BOM. |
| [PolyUAnalog](https://github.com/PhysicsDptAngers/polyUAnalog), [HackableDelay](https://github.com/benjiaomodular/HackableDelay), MusicBrain VCF8-kern and Dolphins | 30-day block | Ranked 2026-11-16; no material revision overrode the block ending 2026-12-16. |
| Anthracite, HAGIWO SSI2190 bank, eHandPan and Super Synthesis | 30-day block | Ranked 2026-11-23; no material revision overrode the block ending 2026-12-23. |
| Dilshan 6ch preamp, mohoyt output mixer, Dual 2164 VCA and SSM2164-SVF | 30-day block | Ranked 2026-11-30; no material revision overrode the block ending 2026-12-30. |
| b:art Dual SSI2130 VCO Core | Anchor only | Pinned selected similarity anchor; not a new discovery. |

## Discovery audit

- **Profile:** `weekly_deep`.
- **Revalidation:** 166 due pages were checked. 128 returned HTTP 2xx; 38 timed out and retained prior status because no contrary death/move evidence was found. The legacy `https://library.pcbkit.io/boards/` row changed `active → moved` after HTTP 404; `https://pcbkit.io/boards/` was added as the current index. Existing dead, moved, degraded and blocked history was preserved.
- **New reusable pages:** nine rows: TouchSynth repository, engineering article and measured-project page; xdylanm VCA repository and PCBKit page; GitLab Func; Circle Motherboard; Synthy PCBKit page; current PCBKit board index.
- **Domains:** 47 distinct domains were searched or revalidated; 42 (89%) were outside GitHub. Coverage included GitLab, Codeberg, SourceHut, Hackaday.io, Mod Wiggler, SynthDIY/SDIY, electro-music, DIYStompboxes, FreeStompboxes, PedalPCB, Look Mum No Computer, personal engineering sites, PCBKit/HardLabs/BoardRepo, university/research pages and primary manufacturer sites.
- **Source classes:** repository hosts; alternative forges; forums; personal engineering blogs; project hubs/build logs; link directories/RSS; legacy/self-hosted archives; university/lab pages; manufacturer product/datasheet/application/evaluation-board hubs; vendor/community pages.
- **Query families:** topology/component; artifact-led; host-specific; lineage/backlink; language/legacy; current-revision/release; licence and physical-evidence; manufacturer-lifecycle.
- **Candidate pool:** 24 serious project/foundation leads: TouchSynth; xdylanm VCA; Func; Circle Motherboard; Synthy; modular-sound-synthesizer; Ramon-Esteve polyphonic-synth; Windfisch analog-synth; overcycler; DIYSynthMNL PT2399 delay; DIYSynthMNL 2164 VCA; Dark Rabbit Chorus; TouchTone555; PolyUAnalog; HackableDelay; MusicBrain VCF8-kern; Dolphins; Anthracite; HAGIWO SSI2190 bank; eHandPan; Super Synthesis; lonesoulsurfer mixer; SSI2100/2162 foundation; AD633/LM13700 foundation.
- **Post-shortlist lane 1 — manufacturer/lifecycle:** Analog Devices, TI, WCH and Sound Semiconductor confirmed the core component foundations; no newer reference design displaced a complete project. AD633 packages remain production and LM13700 active.
- **Post-shortlist lane 2 — alternative forge/forum/personal/archive:** GitLab, Codeberg, SourceHut, Mod Wiggler, DIYStompboxes, electro-music, Hackaday and personal-site searches produced Func plus HOLDs, duplicates and inaccessible pages, but no fourth candidate that met the same combined licence/build/evidence threshold.
- **Stop rule:** after the three-item shortlist, the manufacturer batch and the independent alternative-forge/forum/personal batch produced no additional promotable project. The minimum pool and coverage requirements were already exceeded, so diminishing returns were met without publishing filler.

## Exact tracker rows

```csv
cpldcpu/TouchSynth,STRONG_PASS,2026-12-14,2026-12-14,2027-01-13,published,"MIT measured CH32V00x-controlled analog monosynth with generated KiCad, fabrication generator, firmware, ngspice, raw bench data and board recordings; DCO, ladder VCF and trimmed differential-pair VCA validated on one rev 0.1 board; flash calibration persistence, MIDI, scan timing, multi-unit and broader noise/thermal validation remain."
xdylanm/vca-module,PASS,2026-12-14,2026-12-14,2027-01-13,published,"MIT measured dual LM13700 DC-coupled linear VCA with native KiCad, panel, BOM, theory, assembly, calibration and gain sweep; no Gerber release or noise, THD, feedthrough, bandwidth, headroom, thermal or matching data."
loudest_warning_modules/func,PASS,2026-12-14,2026-12-14,2027-01-13,published,"CC BY-SA 3.0 confirmed-working AD633 multiplier/divider for AM, VCA, mixing, waveshaping and distortion with legacy KiCad, BOM, Gerbers, panel and photos; no module measurements or calibration and AD633 cost/pinout require care."
```

## Exact selected-project rows

```csv
cpldcpu/TouchSynth,https://github.com/cpldcpu/TouchSynth,selected,digest_ranked,"Analog,Mixed-Signal,CH32V006","dco,ladder-vcf,vca,pwm-control,r2r-trim,calibration,kicad,measurements,mit","Rare measured low-cost analog voice integrates automated loopback calibration and reproducible design-to-test tooling","Reuse the DCO loopback, VCA trim and raw-data acceptance workflow for digitally assisted analog voice cards and preset-controlled instruments",verified,"One measured rev 0.1 board; production outputs generated rather than committed; broadband noise marginal; flash calibration persistence, MIDI and broader validation open"
xdylanm/vca-module,https://github.com/xdylanm/vca-module,selected,digest_ranked,"Analog,Eurorack,LM13700","dual-vca,linear-control,dc-coupled,kicad,bom,calibration,measurements,mit","Compact measured OTA VCA cell joins derivation, source and calibration in a reusable reference","Add selectable CV ranges, DAC recall and automated gain, feedthrough, THD, noise, headroom, matching and temperature tests",verified,"Measured build and MIT source; no Gerbers or broad electrical characterization"
loudest_warning_modules/func,https://gitlab.com/loudest_warning_modules/func,selected,digest_ranked,"Analog,Eurorack,AD633","multiplier,ring-mod,vca,waveshaper,mixer,kicad,gerbers,cc-by-sa","Obscure fabrication-complete four-quadrant multiplier exposes several reusable analog functions from one block","Modernize EDA and add calibrated bipolar scaling, carrier-null trim, DAC offset and transfer/noise/feedthrough measurements",verified,"Confirmed working; explicit CC BY-SA 3.0 repository licence; no quantitative module measurements"
```

## Prompt improvement for next run

**Improved.** The run separated generated fabrication outputs from committed releases, treated IC data-sheet performance separately from module measurements, and distinguished measured, functional and source-only current revisions.

**Weak or failed.** Codeberg, SourceHut and several forums timed out or blocked automated retrieval; the current compressor, SSI2100/2162 BBD/compander and fully measured SSI2190/2164 mixer lanes remain thin. VCA and Func evidence is author-only.

**Next-run delta.** Prioritize independently built analog hardware, current compressors, BBD/compander systems and digitally calibrated VCO/VCF cards. Require multi-unit or temperature evidence before giving `STRONG_PASS` to a second calibration-centric design. Recheck TouchSynth only after flash persistence, another board, MIDI/scan tests, a hardware revision or substantial new electrical measurements.

## Feedback / Tuning Questionnaire

Reply compactly, for example `Q1=B Q2=A Q3=C Q4=B Q5=A Q6=D Q7=B`.

1. **Overall direction:** A continue; B deeper circuit verification; C too module-heavy; D too conservative.
2. **Boost next:** A complete instruments; B reusable VCO/VCF/VCA blocks; C compressors/mixers/preamps; D BBD/PT2399/FV-1 hybrids.
3. **Licence policy:** A hardware-specific licences only for PASS; B keep explicit generic licences eligible; C allow exceptional unclear-licence REF_PASS.
4. **Physical evidence:** A require a current functional build for PASS; B allow fabricated/unassembled exceptional source; C retain total-evidence scoring.
5. **Measurement bar:** A require at least one quantitative board result for PASS; B keep measurements as scoring; C require noise/THD/headroom for STRONG_PASS.
6. **Manufacturability:** A boost released Gerbers/BOM/CPL; B boost hand-build simplicity; C boost low-cost/current parts; D keep balanced.
7. **Search expansion:** A personal blogs; B GitLab/Codeberg/SourceHut; C forums/archives; D manufacturer/university pages.

