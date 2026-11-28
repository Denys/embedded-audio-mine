# 2026-11-21 - Weekly Portable Audio DSP GitHub Digest

> Scope: computer-first synths, effects, DSP libraries, and building blocks with realistic Daisy Seed or Teensy 4.x portability
> Ranking: stars x 2 + forks x 3 + recency + portability + value - desktop penalties
> Portability: Direct = mostly ready, Refactor = extractable, Stretch = high-value but costly
> Rotation: previous digest repos need fresh activity; repos with fewer than 3 total digest appearances cannot repeat inside 30 days

---

## Top 10 Repos

| # | Repo | Stars | Last Push | Topic | Portability | Note |
|---|------|-------|-----------|-------|-------------|------|
| 1 | [dimtass/DSP-Cpp-filters](https://github.com/dimtass/DSP-Cpp-filters) | 188 | 2026-10-17 | Filters | Direct | Returning - Header-only biquads cover all-pass, shelving, Linkwitz-Riley, Butterworth, band-stop, and constant-Q EQ forms already exercised on a Cortex-M4. |
| 2 | [jpcima/stone-phaser](https://github.com/jpcima/stone-phaser) | 51 | 2022-04-14 | Faust effect | Direct | Returning - The Faust core models a Small-Stone-style four-all-pass phaser with color-dependent sweep ranges, feedback bass cut, and a stereo LFO phase offset. |
| 3 | [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark) | 21 | 2026-11-21 | DSP library | Refactor | Re-entry: updated - The MIT, header-only C++20 library exposes setup-thread-allocated tape, Koren triode/tone-stack, and Jiles-Atherton transformer models and ships an exceptions-free embedded profile. |
| 4 | [jatinchowdhury18/CrossroadsEffects](https://github.com/jatinchowdhury18/CrossroadsEffects) | 34 | 2020-04-08 | Faust effect | Direct | Returning - Crossroads evolves gain-and-delay effect topologies offline and emits Faust, making it a useful source of generated comb, FIR, soft-clip, and delay structures rather than a runtime dependency. |
| 5 | [synthalorian/open-synth](https://github.com/synthalorian/open-synth) | 5 | 2026-11-16 | VST3 synth | Refactor | Returning - Its Apache-licensed DSP folder includes a fixed-pool procedural drum engine covering 16 percussion types plus a stereo fixed-array analog delay, independent of the optional sample ROMpler. |
| 6 | [jpcima/fverb](https://github.com/jpcima/fverb) | 18 | 2022-01-10 | Faust effect | Direct | Returning - Its single Faust file implements a Dattorro-style stereo reverb with staged diffusion, modulated feedback delays, damping, and left/right decorrelation. |
| 7 | [Zamyk/ZamykAudio](https://github.com/Zamyk/ZamykAudio) | 1 | 2026-11-21 | DSP library | Refactor | Returning - The MIT C++ core combines scalar filters and LFOs with ducking, reverse and ping-pong delays, phase-vocoder pitch effects, tube preamp, phaser and chorus modules behind span-based effect interfaces. |
| 8 | [jdjforecast/prismatic-forge-oss](https://github.com/jdjforecast/prismatic-forge-oss) | 0 | 2026-11-18 | JUCE synth | Stretch | New - The wavetable voice implements mip/frame interpolation, phase modulation, sub-sample hard-sync resets and up to 14 unison lanes, alongside separate granular, drum and effect modules. |
| 9 | [YSYourSoftware/YourSound](https://github.com/YSYourSoftware/YourSound) | 0 | 2026-11-17 | VST3 synth | Refactor | Returning - The engine separates a morphable stored wavetable player, polyphony controller, ADSR state, and block renderer from its plugin and ImGui layers. |
| 10 | [alanmarcero/openSausage](https://github.com/alanmarcero/openSausage) | 1 | 2026-11-20 | JUCE effect | Refactor | New - Its standalone MIT waveshaper implements first- and second-order ADAA variants plus asymmetric bias and hysteresis state, providing a more distinctive saturation kernel than a plain tanh clipper. |

---

## Highlights & Port Ideas

**1. [dimtass/DSP-Cpp-filters](https://github.com/dimtass/DSP-Cpp-filters)** Stars 188 - pushed 2026-10-17 - Portability Direct
> DSP C++ audio filters

Why it ports: The filter families are header-only sample processors and the repository documents a real-time Cortex-M4 test, leaving only callback and parameter plumbing. Evidence: lib/biquad.h, lib/biquad_modified.h, lib/filter_common.h, lib/filter_config.h.

Added value: Header-only biquads cover all-pass, shelving, Linkwitz-Riley, Butterworth, band-stop, and constant-Q EQ forms already exercised on a Cortex-M4.

Port idea: Lift the header-only coefficient and sample functions into a fixed Daisy/Teensy block, recalculate only on parameter changes, and flush denormals.

**2. [jpcima/stone-phaser](https://github.com/jpcima/stone-phaser)** Stars 51 - pushed 2022-04-14 - Portability Direct
> A classic analog phaser effect, made with DPF and Faust

Why it ports: DSP evidence is already visible in portable source paths with little host/UI coupling. Evidence: dsp/stone_phaser.dsp, dsp/stone_phaser_stereo.dsp, tools/chirpsynth/chirpsynth.dsp.

Added value: The Faust core models a Small-Stone-style four-all-pass phaser with color-dependent sweep ranges, feedback bass cut, and a stereo LFO phase offset.

Port idea: Generate the mono Faust kernel first, keep the four all-pass stages and feedback HPF, then add the stereo phase-offset path only after profiling.

**3. [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark)** Stars 21 - pushed 2026-11-21 - Portability Refactor
> Header-only C++20 audio DSP for real-time and offline processing. Filters, effects, analog circuit models, automatic dynamics, stereo tools, analysis and EBU R128 metering. Dependency-free DSP core with optional VST3, CLAP and Audio Unit adapters.

Why it ports: Individual header models keep allocation in prepare(), but C++20, dynamic setup storage, calibration work, and optional heavyweight processors require a deliberately small firmware subset. Evidence: Effects/TapeMachine.h, Effects/TubePreamp.h, Effects/TransformerModel.h, Core/AudioBuffer.h.

Added value: The MIT, header-only C++20 library exposes setup-thread-allocated tape, Koren triode/tone-stack, and Jiles-Atherton transformer models and ships an exceptions-free embedded profile.

Port idea: Port one TransformerModel or TubePreamp block, preallocate its channel state, start at 1x oversampling, and leave convolution, phase-vocoder, and 64-grain processors out of the firmware build.

**4. [jatinchowdhury18/CrossroadsEffects](https://github.com/jatinchowdhury18/CrossroadsEffects)** Stars 34 - pushed 2020-04-08 - Portability Direct
> At the crossroads of programming your own audio effects, and letting your audio effects be programmed for you.

Why it ports: DSP evidence is already visible in portable source paths with little host/UI coupling. Evidence: faust_scripts/Two-pole-test.dsp, faust_scripts/bench.dsp, faust_scripts/evolve_struct.dsp, faust_scripts/evolve_struct_FIR_filter.dsp.

Added value: Crossroads evolves gain-and-delay effect topologies offline and emits Faust, making it a useful source of generated comb, FIR, soft-clip, and delay structures rather than a runtime dependency.

Port idea: Run the genetic search on a computer, keep only the emitted Faust topology, then compile that fixed kernel for the MCU and bound every evolved delay.

**5. [synthalorian/open-synth](https://github.com/synthalorian/open-synth)** Stars 5 - pushed 2026-11-16 - Portability Refactor
> 🎹 Open-source synthesizer — JUCE 8/C++20 engine, sample ROMpler, 5,600 presets. Standalone + VST3 + CLAP. This is the wave.

Why it ports: The procedural drum and delay sources are separable from JUCE and the sample ROMpler, but their voice count and per-sample transcendental math need an MCU-specific pass. Evidence: dsp/drum_synth.cpp, dsp/fx_analog_delay.cpp.

Added value: Its Apache-licensed DSP folder includes a fixed-pool procedural drum engine covering 16 percussion types plus a stereo fixed-array analog delay, independent of the optional sample ROMpler.

Port idea: Extract the procedural drum pool and one stereo delay, cap simultaneous voices, replace per-sample exp/pow calls with tables or recurrences, and omit the filesystem-backed sample layer.

**6. [jpcima/fverb](https://github.com/jpcima/fverb)** Stars 18 - pushed 2022-01-10 - Portability Direct
> Plugin version of reverb effect to include in sfizz

Why it ports: DSP evidence is already visible in portable source paths with little host/UI coupling. Evidence: fverb.dsp.

Added value: Its single Faust file implements a Dattorro-style stereo reverb with staged diffusion, modulated feedback delays, damping, and left/right decorrelation.

Port idea: Generate static C++, budget the predelay and eight diffusion/tank delays at 48 kHz, then reduce maximum predelay or modulation interpolation if SRAM or cycles are tight.

**7. [Zamyk/ZamykAudio](https://github.com/Zamyk/ZamykAudio)** Stars 1 - pushed 2026-11-21 - Portability Refactor
> c++ realtime audio processing library

Why it ports: The DSP modules are separate from PortAudio, SDL and file-I/O adapters, but core effects use dynamic CircularBuffer and unique_ptr ownership that must become bounded caller-owned storage. Evidence: ZamykAudio/include/ZAudio/AnalogFilter.h, ZamykAudio/include/ZAudio/AudioDelay.h, ZamykAudio/include/ZAudio/PitchShiftEffect.h, ZamykAudio/include/ZAudio/TubePreampEffect.h.

Added value: The MIT C++ core combines scalar filters and LFOs with ducking, reverse and ping-pong delays, phase-vocoder pitch effects, tube preamp, phaser and chorus modules behind span-based effect interfaces.

Port idea: Port AnalogFilter plus one delay or modulation effect, replace CircularBuffer and effect ownership with caller-provided fixed storage, and omit PortAudio, SDL, file codecs and phase-vocoder paths initially.

**8. [jdjforecast/prismatic-forge-oss](https://github.com/jdjforecast/prismatic-forge-oss)** Stars 0 - pushed 2026-11-18 - Portability Stretch
> Prismatic Forge: a free, open-source AI-assisted synth plug-in (VST3 / AU, macOS, JUCE)

Why it ports: The DSP folder is separable from the plugin UI, but the complete engine combines 14-lane unison, large mipmapped wavetables, oversampled FM, samples and granular effects; only a reduced voice is credible on Cortex-M7. Evidence: Source/dsp/Oscillator.h, Source/dsp/Wavetables.h, Source/dsp/Voice.cpp, Source/dsp/fx/GranularFx.h.

Added value: The wavetable voice implements mip/frame interpolation, phase modulation, sub-sample hard-sync resets and up to 14 unison lanes, alongside separate granular, drum and effect modules.

Port idea: Extract one oscillator and envelope with one or two unison lanes, freeze a small mipmapped table set in flash, remove juce_core calls, and omit sampling, granular effects and engine-wide oversampling.

**9. [YSYourSoftware/YourSound](https://github.com/YSYourSoftware/YourSound)** Stars 0 - pushed 2026-11-17 - Portability Refactor
> F.O.S.S. C++ Sound Engine

Why it ports: Reusable DSP is present, but JUCE, VST, Android, or plugin wrappers need separating before firmware use. Evidence: core/include/YourSound/IntegratedLoaders/BinLoaderSArcCompression.hpp, core/include/YourSound/IntegratedPlayers/BasicOSCPlayer.hpp, core/include/YourSound/IntegratedPlayers/ModLFO.hpp, core/src/AudioFileEXT.c.

Added value: The engine separates a morphable stored wavetable player, polyphony controller, ADSR state, and block renderer from its plugin and ImGui layers.

Port idea: Extract BinPlayerWavetable with a fixed voice cap, move its tables into bounded flash or external RAM, and replace GUI parameter calls with control-rate messages.

**10. [alanmarcero/openSausage](https://github.com/alanmarcero/openSausage)** Stars 1 - pushed 2026-11-20 - Portability Refactor
> Four-effect audio plugin: saturation, reverb, rising pitch and stereo width. JUCE VST3/AU with reactive sausage graphics.

Why it ports: Waveshaper is a host-independent fixed-state header, but its C++20 ranges/numbers use and double-precision exp, log, atan, sin and cos operations need a Cortex-M7-specific implementation and cycle check. Evidence: Source/Core/Waveshaper.h, Source/Core/SausageCore.cpp, Source/Core/SausageCore.h, Source/Core/SauceRack.cpp.

Added value: Its standalone MIT waveshaper implements first- and second-order ADAA variants plus asymmetric bias and hysteresis state, providing a more distinctive saturation kernel than a plain tanh clipper.

Port idea: Extract Waveshaper only, replace C++20 ranges/numbers helpers and double-precision transcendental calls with measured float approximations or tables, then benchmark one mono path before adding the rack effects.

---

## Previously Featured - Updates This Week

| Repo | Last Push | Status |
|------|-----------|--------|
| [NO CHANGE] [cycfi/q](https://github.com/cycfi/q) | 2026-11-09 | No change |
| [NO CHANGE] [thestk/stk](https://github.com/thestk/stk) | 2025-03-29 | No change |
| [NO CHANGE] [SamiPerttu/fundsp](https://github.com/SamiPerttu/fundsp) | 2026-03-03 | No change |
| [NO CHANGE] [Chowdhury-DSP/ChowMatrix](https://github.com/Chowdhury-DSP/ChowMatrix) | 2022-07-16 | No change |
| [NO CHANGE] [Chowdhury-DSP/ChowKick](https://github.com/Chowdhury-DSP/ChowKick) | 2023-01-16 | No change |
| [NO CHANGE] [hollance/mda-plugins-juce](https://github.com/hollance/mda-plugins-juce) | 2026-02-25 | No change |
| [NO CHANGE] [Signalsmith-Audio/basics](https://github.com/Signalsmith-Audio/basics) | 2026-09-30 | No change |
| [NO CHANGE] [PaulBatchelor/Soundpipe](https://github.com/PaulBatchelor/Soundpipe) | 2024-01-14 | No change |
| [UPDATED] [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark) | 2026-11-21 | Updated |
| [NO CHANGE] [atbran/aeriform](https://github.com/atbran/aeriform) | 2026-09-26 | No change |

---

*Generated: 21 November 2026 - GitHub REST API - 37/37 queries successful - ~226 unique non-fork repos evaluated*
