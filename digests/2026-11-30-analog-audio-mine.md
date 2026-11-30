# Weekly Analog Audio Mine — 2026-11-30

## Result

Four projects cleared the promotion gates. All are `PASS`; none has enough quantitative whole-project evidence for `STRONG_PASS`. The best mixed-signal find is Dilshan Jayakody's OSHWA-certified six-channel preamplifier. The best current build-oriented analog find is `mohoyt/output_mixer`. Two older but previously unpublished Jordan Aceto SSI2164 boards complete the shortlist because they combine explicit reuse terms, native EDA, fabrication source and photographed working hardware.

The pinned b:art Dual SSI2130 VCO Core remained an anchor only. The 2026-11-23 selections are blocked through 2026-12-23. `sazuma0219-sudo/pan` and `sazuma0219-sudo/mix-vca`, featured by the repository's Codex weekly stream on 2026-11-25, are blocked through 2026-12-25. No qualifying material revision was found for any blocked item.

## Ranked discoveries

### 1. dilshan/6ch-af-preamplifier — PASS

- **Lane and canonical source:** mixed-signal multichannel preamplifier; <https://github.com/dilshan/6ch-af-preamplifier>; release 1.0 published 2021-11-01; OSHWA record LK000010 certified 2021-11-03.
- **Topology:** six AC-coupled TL074/TL072 unity buffers feed a PT2258 six-channel electronic attenuator. Six post-attenuator inverting stages provide nominal gain of 10 from 2.2 kΩ/22 kΩ networks. A PIC16F886 drives the PT2258 over level-shifted I²C, reads a rotary encoder and mute switch, and drives an HD44780 LCD. A 2×6 VAC transformer, bridge and bulk reservoir create bipolar raw rails; LM317/LM337 regulators establish approximately ±4.5 V analog rails and a 7805 supplies the controller.
- **Documented source, build and licence:** native hierarchical KiCad, PCB layout, schematic PDF, firmware source, wiring KiCad/PDF, finished-hardware video and images, a 258,622-byte v1.0 Gerber release, compiled firmware and full release documentation are public. Hardware is CERN-OHL-W-2.0, firmware is MIT and documentation is CC BY. OSHWA independently records version 1.0.0 and the same licence split. `current_revision_evidence=functional_build`.
- **Documented electrical evidence:** the schematic exposes analog/digital ground domains, I²C level shifting, test pads for analog ground and ±4.5 V, input buffers, coupling capacitors and the post-attenuator gain structure. The PIC16F886 is still listed by Microchip as in production. No measured audio-performance set was located.
- **Engineering inference:** ±4.5 V rails keep the TL07x family in a valid supply range but leave materially less output headroom than ±12 V or ±15 V studio stages. The nominal ×10 post gain means a high PT2258 setting can clip before the output connector. The 1 µF output coupling capacitor forms about a 16 Hz pole at 10 kΩ and about 72 Hz at 2.2 kΩ, so the receiving load must be specified. Six channels, LCD/encoder currents and level-shifted I²C make star points and return-current routing important. Regulator dissipation and transformer regulation should be checked at maximum load and high line.
- **Parts and assembly:** TL072/TL074 and PIC16F886 remain current. PT2258 current production status could not be established from an authoritative current product page, so it is the principal lifecycle risk. The through-hole/SMD mix, large 151.45 × 50.76 mm board, transformer harness, LCD and six-channel wiring make the build medium-to-high burden.
- **Adaptation value:** replace PT2258 with a current multichannel attenuator or six DAC-controlled VCA cells; add zero-cross or ramped mute during preset changes; retain the channelized control abstraction; add per-channel test points and an automated multitone/crosstalk fixture.
- **Unresolved assumptions:** no frequency-response, noise, THD+N, headroom, channel-matching, crosstalk, mute transient, I²C-coupling, thermal or long-term reliability results were found. The build video establishes function, not those specifications.
- **Primary sources:** repository; <https://github.com/dilshan/6ch-af-preamplifier/releases/tag/1.0>; <https://certification.oshwa.org/lk000010.html>; <https://www.microchip.com/en-us/product/PIC16F886>; <https://www.ti.com/product/TL074>.

### 2. mohoyt/output_mixer — PASS

- **Lane and canonical source:** open-hardware mixer/panner/headphone output; <https://github.com/mohoyt/output_mixer>; current repository revision `b710164` dated 2025-03-09, described as corrected v1.1.
- **Topology:** four protected, level-controlled and AC-coupled inputs feed TL072 inverting stages at nominal gain 2. Each channel is resistively split by a pan control into left and right summing buses. Two TL072 amplifiers close feedback around diode-biased complementary BD139/BD140 emitter followers with 2.2 Ω emitter resistors. Separate stereo headphone and line outputs use 47 Ω and 470 Ω series paths respectively.
- **Documented source, build and licence:** CERN-OHL-S-2.0; native KiCad schematic/PCB/project, interactive BOM, two fabrication packages, Gerbers, JLC project data, panel STL, schematic PDF and populated-board/panel photographs are public. The author records and marks fixed three v1 issues: reversed pan, insufficient 1 W resistor clearance and BD139/BD140 overheating attributed to poor-quality devices. `current_revision_evidence=functional_build`.
- **Documented electrical evidence:** input diodes clamp to the ±12 V rails; the supply header has Schottky polarity protection and local bulk/ceramic decoupling; test points expose channel and ground nodes. The source contains no measured audio or thermal data.
- **Engineering inference:** the resistive pan network should be measured for center attenuation and constant-power behavior; its apparent linear law may not preserve perceived loudness. Forty-seven-ohm headphone series resistors protect the discrete stages but produce high source impedance, load-dependent level and weak damping with many modern headphones. The author’s transistor-heating episode makes supplier, pinout, hFE spread, bias current and safe-operating-area verification first-order production checks. Headphone current returns should not share sensitive summing-node return paths.
- **Parts and assembly:** TL072, BD139/BD140, 1N4148 and common passives are broadly available. Three SOIC op amps plus through-hole pots, jacks, power resistors and transistors make assembly moderate. The board is 40 × 99 mm and 8 HP; mechanical alignment and TO-126 clearance deserve a dry fit.
- **Adaptation value:** reuse the protected input and combined line/headphone architecture, but add a defined -3 dB or constant-power pan law, a lower-impedance qualified headphone stage, thermal test points, relay or analog-switch mute and a balanced line option.
- **Unresolved assumptions:** no pan curve, noise, THD+N, crosstalk, maximum level, headphone output impedance, load stability, current draw, transistor temperature or overload recovery measurement was found. The v1.1 heating fix is author-reported and not independently reproduced.
- **Primary sources:** repository; <https://pcbkit.io/boards/mohoyt/output_mixer>; <https://www.ti.com/product/TL074>.

### 3. JordanAceto/Dual_2164_VCA — PASS

- **Lane and canonical source:** SSI2164 VCA; <https://github.com/JordanAceto/Dual_2164_VCA>; source revision `16bc6cf` dated 2022-01-06.
- **Topology:** two independent linear-control VCAs use four cells of an SSM/SSI2164 plus TL072 support amplifiers. Each channel has manual offset, an attenuated CV input, unity gain at +5 V control and an AC/DC input-coupling solder jumper. A precision +5 V reference and op-amp-generated -5 V rail define the control conversion; the signal path uses 30 kΩ-scale current conversion and 100 pF compensation.
- **Documented source, build and licence:** CC BY 4.0; native multi-sheet KiCad, board layout, schematic PDF, BOM HTML, panel KiCad/Gerbers, board renders and a populated module photograph. The README explicitly marks schematic, layout, test build and safe-to-order status complete. BoardRepo independently exposes the source/fabrication extraction. `current_revision_evidence=functional_build`.
- **Documented electrical evidence:** selectable DC coupling supports audio or CV, and the design includes the negative-rail diode recommended for 2164 supply-sequencing protection. The current SSI2164 datasheet specifies ±4 V to ±18 V operation, -33 mV/dB control, up to +20 dB gain, -100 dB attenuation, typical -60 dB feedthrough and no external IC trim; those are device figures, not module measurements.
- **Engineering inference:** the spare-cell linearization is valuable, but absolute zero, unity and channel-to-channel gain depend on reference, resistor and VCA-cell accuracy. DC-coupled use makes output offset and control feedthrough more important than in audio-only service. High-impedance CV nodes, shared reference routing and op-amp/VCA current returns should be kept away from output and power-header currents.
- **Parts and assembly:** SSI2164 is a current SOIC-16 part; TL072 and the remaining parts are common. Assembly is moderate with one fine-pitch analog IC, mixed SMD/through-hole controls and panel alignment. Old KiCad source may require migration before production.
- **Adaptation value:** drive offset/CV summing nodes from a precision DAC for digitally recalled gain and panning; add a zero/calibration routine, output mute, temperature log and a four-channel expansion using the same control model.
- **Unresolved assumptions:** no gain-law, control-feedthrough, noise, THD, DC offset, headroom, channel matching, temperature or load-stability measurements were found. The README’s test-build state does not identify the exact component substitutions in the photographed unit.
- **Primary sources:** repository; <https://boardrepo.com/jordanaceto/dual-2164-vca>; <https://www.soundsemiconductor.com/downloads/ssi2164datasheet.pdf>.

### 4. JordanAceto/SSM2164-SVF — PASS

- **Lane and canonical source:** SSI2164 voltage-controlled state-variable filter/LFO; <https://github.com/JordanAceto/SSM2164-SVF>; source revision `70dd086` dated 2022-01-06.
- **Topology:** two SSI2164-controlled integrator stages and TL072 amplifiers produce simultaneous high-pass, band-pass and low-pass outputs. A third VCA cell controls resonance. Cutoff control combines manual frequency, linear FM and a 1 V/octave path with trim; an optional DPDT timing-capacitor range switch extends operation into super-low-frequency mode. Zener clamps limit self-oscillation amplitude.
- **Documented source, build and licence:** CC BY 4.0; editable hierarchical KiCad schematic and PCB, BOM, Gerbers/drills, panel EDA/Gerbers, renders and a populated module photograph. The README marks schematic, PCB, test build and safe-to-order complete and candidly warns that self-oscillation amplitude is not flat, may die at very low frequencies and yields unequal band-pass amplitude. `current_revision_evidence=functional_build`.
- **Documented electrical evidence:** the schematic exposes 1 V/oct trim, approximately ±2 V cutoff-control range, approximately 0–5 V resonance control, optional class-A/AB 2164 mode resistor, ±12 V power, -5 V reference, local decoupling and the negative-rail protection diode. No quantitative response data are public.
- **Engineering inference:** the 220 pF integrator capacitors and SSI2164 current nodes are sensitive to capacitor dielectric, parasitic capacitance, flux contamination and layout. C0G/NP0 parts and a guarded, clean layout are preferable. The LFO/quadrature use case needs amplitude normalization and phase-error characterization across range; zener limiting trades amplitude stability for nonlinear distortion near oscillation. Cutoff tracking will drift with the VCA gain constant, reference and resistor temperature coefficients.
- **Parts and assembly:** SSI2164 and TL072 remain available. The board is a moderate mixed-technology build with range switch, multiple controls and panel alignment; no exotic discontinued IC is required.
- **Adaptation value:** add dual precision DACs for cutoff and resonance recall, a frequency counter for automated 1 V/oct trim, switchable calibrated audio/LFO capacitor banks, buffered quadrature outputs and an output-level servo if low-frequency oscillation is important.
- **Unresolved assumptions:** no Bode plots, cutoff range, Q law, 1 V/oct tracking, quadrature phase/amplitude error, noise, THD, control feedthrough, temperature behavior, current draw or overload-recovery data were found.
- **Primary sources:** repository; <https://www.soundsemiconductor.com/downloads/ssi2164datasheet.pdf>.

## HOLD, rejected and duplicate log

| Candidate | Outcome | Reason |
|---|---|---|
| `lonesoulsurfer/7_Channel_Mixer` | HOLD / electrical correction | Excellent recent CERN-OHL-S source and real build, but its documented 9 V rail is below TI's 10 V minimum for NE5532. Both schematics place the 10 µF input capacitor with its marked positive terminal toward the nominal 0 V input bus rather than the approximately 4.5 V summing node. The README also calls the first stage non-inverting while the schematic is inverting. Correct or explicitly justify these points before fabrication. |
| `sazuma0219-sudo/pan` and `sazuma0219-sudo/mix-vca` | DUPLICATE | Strong SSI2164 work, but the repository's Codex weekly digest published both on 2026-11-25; hard block through 2026-12-25 absent a material revision. |
| `PancakeLegend/HackSynth` Dark Rabbit Chorus | HOLD / physical evidence | GPL-3.0 PT2399/TL072 chorus has KiCad and Gerbers, but no current-revision physical build or quantitative result was verified. |
| `codeandrelax/PIC-SimpleDigital` | HOLD / physical evidence | MIT PIC/PT2399 digitally controlled effect has substantial board source but lacks current build proof and quantitative audio/control characterization. |
| `DIYSynthMNL/Eurorack-2164-Quad-Exponential-VCA` and `Eurorack-3340-VCO` | HOLD / licence and validation | Useful current schematics and work-in-progress board source; the project pages state prototype/documentation work remains and the 2164 repository says no licence yet. |
| `TOILmodular/EurorackMultiStagePhaser` | HOLD / lineage | Built LM13700 module with GPL repository source, but the stated MFOS upstream circuit lineage carries separate noncommercial terms that were not resolved. |
| Mechlab Stereo Animator and Toshi noiseless PT2399 delay | HOLD / licence | Useful built schematics and commentary, but no explicit reusable hardware licence was verified. |
| Greenface Thor's Arsenal and Something Modular families | HOLD / scope | Source hubs remain useful. Greenface still needs reconciliation of site-level public-domain language with repository licence files; Something Modular lacks a verified per-project editable source/licence package for promotion. |
| `Windfisch/analog-synth`, `shmoergh/moduleur`, `benjiaomodular/MiniVCA` | DUPLICATE / unchanged | Already published in repository history; no qualifying material revision was found. |
| `wsjk/-vocal-fx-processor` | REJECT / dead source | `git ls-remote` failed and the GitHub repository API returned 404 on 2026-11-30; no moved canonical repository was located. |
| SSI2164 datasheet and manufacturer application circuits | FOUNDATION ONLY | Primary device evidence, not independently licensed project hardware. |
| b:art Dual SSI2130 VCO Core | ANCHOR ONLY | Pinned selected similarity anchor; not a new discovery. |

## Discovery audit — `weekly_deep`

- **Due source revalidation:** 123 registry page records met their cadence. Sixty-seven GitHub rows mapped to 66 unique repositories; 65 repositories passed `git ls-remote`, while `wsjk/-vocal-fx-processor` failed and was independently confirmed 404. Three status changes were recorded: diyAudio `active → degraded`, Codeberg MicroDexed releases `active → blocked_by_tool`, and `wsjk/-vocal-fx-processor` `active → dead`. Mod Wiggler and DIYStompboxes remained degraded; FreeStompboxes, Codeberg explorer and SourceHut remained blocked; electro-music and CHORALE remained moved; GitLab project-level failures remained degraded rather than being called dead.
- **Registry growth:** nine reusable page-level sources were added: Dilshan preamplifier repository and OSHWA record; Jordan Aceto Dual 2164 VCA repository and BoardRepo page; Jordan Aceto SSM2164-SVF; lonesoulsurfer mixer; SSI2164 manufacturer datasheet; mohoyt output mixer repository and PCBKit page.
- **Domain coverage:** 53 distinct domains were searched or revalidated; 52 (98.1%) were outside GitHub.
- **Source classes:** 14 — specialist forum, forum archive, personal engineering page, project hub, repository host, alternative forge, university paper/lab, manufacturer datasheet/application note, certification record, evaluation-board hub, fabrication index, support/build-guide hub, legacy archive and commercial/community project page.
- **Query families:** 8 — topology/component, exact-chip, artifact/licence, current-revision/build evidence, host-specific alternative-forge, forum/legacy, language/personal-site and manufacturer/lifecycle.
- **Candidate pool:** 24 distinct project or foundation leads were reviewed: Dilshan six-channel preamp; mohoyt output mixer; Jordan Dual 2164 VCA; Jordan 2164 SVF; lonesoulsurfer mixer; sazuma PAN; sazuma MIX-VCA; Dark Rabbit Chorus; PIC SimpleDigital; TOIL phaser; DIYSynthMNL 2164 VCA; DIYSynthMNL 3340 VCO; hackmodular 3340 VCO; Mechlab Stereo Animator; Toshi noiseless delay; Greenface Thor's Arsenal; Something Modular ORBITAL; Windfisch analog-synth; Shmoergh Moduleur; MiniVCA; Karolina compressor; gtfields SSI2100 board; HAGIWO SSI2190 bank; and SSI2164/SSI2190 manufacturer foundations.
- **Required named surfaces:** GitLab, Codeberg, SourceHut, Hackaday.io, Mod Wiggler, SynthDIY/SDIY, electro-music, DIYStompboxes, FreeStompboxes, PedalPCB, Look Mum No Computer, personal sites, project-download pages, manufacturer hubs and GitHub were searched or revalidated. Access failures are recorded in the registry.
- **First additional lane — manufacturer and lifecycle:** SSI2164 limits/protection, TI TL07x and NE5532 status, Microchip PIC16F886 status, PT2258 lifecycle and relevant Sound Semiconductor foundations were checked after the shortlist. This caught the lonesoulsurfer supply-voltage blocker and improved risk assessment; it produced no fifth promotable project.
- **Second additional lane — 2026 open-hardware, alternative forge and low-SEO board indexes:** recent CERN-OHL audio projects, GitLab/Codeberg/SourceHut results, BoardRepo/PCBKit, forum and personal-site leads were pursued. The lane added the lonesoulsurfer HOLD and source-registry pages but no fifth project meeting all gates.
- **Stop rule:** after four promotions, both required independent lanes and two further search batches returned only duplicates, foundations or items blocked by licence, physical evidence or an electrical correction. The run stopped on documented diminishing return.

## Exact tracker rows written

```csv
repo,lane,first_seen,last_published,repeat_eligible_after,status
dilshan/6ch-af-preamplifier,PASS,2026-11-30,2026-11-30,2026-12-30,published
mohoyt/output_mixer,PASS,2026-11-30,2026-11-30,2026-12-30,published
JordanAceto/Dual_2164_VCA,PASS,2026-11-30,2026-11-30,2026-12-30,published
JordanAceto/SSM2164-SVF,PASS,2026-11-30,2026-11-30,2026-12-30,published
```

Four corresponding selected-project rows and eight common anti-repeat rows were added. All four use `current_revision_evidence=functional_build`.

## Registry additions

| URL | Status | Discriminating value |
|---|---|---|
| <https://github.com/dilshan/6ch-af-preamplifier> | active | Complete OSHWA-certified PT2258/PIC/TL07x mixed-signal source and release package |
| <https://certification.oshwa.org/lk000010.html> | active | Independent version and three-layer licence-scope record |
| <https://github.com/JordanAceto/Dual_2164_VCA> | active | Built editable dual linear SSI2164 VCA |
| <https://boardrepo.com/jordanaceto/dual-2164-vca> | active | Page-level fabrication/BOM/3D extraction |
| <https://github.com/JordanAceto/SSM2164-SVF> | active | Built editable SSI2164 state-variable filter/LFO |
| <https://github.com/lonesoulsurfer/7_Channel_Mixer> | hold | Recent licensed built mixer with a material supply/polarity correction debt |
| <https://www.soundsemiconductor.com/downloads/ssi2164datasheet.pdf> | static_archive | Current primary SSI2164 operating and performance foundation |
| <https://github.com/mohoyt/output_mixer> | active | Built four-channel panner with discrete headphone stage and full manufacturing source |
| <https://pcbkit.io/boards/mohoyt/output_mixer> | active | Low-SEO fabrication and component index for the same canonical board |

## Next-run search debt

1. Find or create a current six-channel volume-control substitution for PT2258 with mute-safe preset changes and measured multichannel response, noise, THD, crosstalk and switching artifacts.
2. Recheck `lonesoulsurfer/7_Channel_Mixer` only after the NE5532 supply minimum, input-capacitor polarity and README/schematic signal-path mismatch are corrected or explicitly justified.
3. Measure `mohoyt/output_mixer` pan law, headphone output impedance, load stability, noise, THD, crosstalk, current and BD139/BD140 thermal spread.
4. Add precision DAC recall and automated gain/feedthrough/offset/temperature tests to the selected Dual 2164 VCA pattern.
5. Characterize the selected SSI2164 SVF with Bode sweeps, 1 V/oct tracking, Q law, quadrature phase/amplitude, noise, THD, feedthrough and multi-temperature data.
6. Continue the prior debts for a licensed SSI2100/SSI2162 dynamics design, public SSI2190 editable implementation, build-proven BBD/compander effect and digitally calibrated analog VCO/VCF.
7. Recover or replace dead and tool-blocked sources without promoting cached forum or aggregator content as primary evidence.

## Feedback and rule-state review

No explicit `weekly_analog` questionnaire answers were present, so ranking weights were not silently changed. `current_revision_evidence` remains useful and was retained: every promoted item is a functional build, while absent quantitative evidence prevented `STRONG_PASS`. No candidate was fabricated, and author/device measurements were not represented as independent whole-project measurements.

### Tuning questions for the next explicit feedback round

1. Should old but complete, built and previously unpublished analog boards rank alongside current 2026 projects, or be capped at `REF_PASS` solely for age?
2. Should OSHWA certification add ranking weight when quantitative electrical measurements are absent?
3. Should a single material electrical blocker move an otherwise complete project to HOLD, as done for the 9 V NE5532 mixer?
4. Should future runs prefer measured performance over topology novelty when only three promotion slots are available?
5. Should noncommercial hardware licences remain eligible for `PASS`, or be capped at `REF_PASS`?
6. Should manufacturer lifecycle uncertainty for a central IC cap a project at `REF_PASS` even when a verified build and replacement strategy exist?
7. Which debt should receive the next deepest lane: dynamics/companders, digitally calibrated VCO/VCF, BBD chorus, or recallable SSI2164/SSI2190 routing?
