# 2026-12-05 - Weekly Portable Audio DSP GitHub Digest

> Scope: computer-first synths, effects, DSP libraries, and building blocks with realistic Daisy Seed or Teensy 4.x portability
> Ranking: stars x 2 + forks x 3 + recency + portability + value - desktop penalties
> Portability: Direct = mostly ready, Refactor = extractable, Stretch = high-value but costly
> Rotation: previous digest repos need fresh activity; repos with fewer than 3 total digest appearances cannot repeat inside 30 days

---

## Top 10 Repos

| # | Repo | Stars | Last Push | Topic | Portability | Note |
|---|------|-------|-----------|-------|-------------|------|
| 1 | [cycfi/q](https://github.com/cycfi/q) | 1469 | 2026-12-02 | DSP library | Refactor | Re-entry: updated - Q's q_lib contributes reusable biquads, delay lines, envelopes, oscillators, and pitch utilities without requiring its q_io device layer. |
| 2 | [madrona-labs/madronalib](https://github.com/madrona-labs/madronalib) | 336 | 2026-12-04 | DSP library | Stretch | Re-entry: updated - Madronalib's mature MIT source/DSP layer combines vectorized filters, delays, generators, routing, resampling and approximation math behind one header-only include, separately from its RtAudio and VST examples. |
| 3 | [Chowdhury-DSP/chowdsp_wdf](https://github.com/Chowdhury-DSP/chowdsp_wdf) | 203 | 2026-12-05 | DSP library | Refactor | Returning - The BSD C++14 headers provide compile-time wave-digital circuit trees, diode and diode-pair nonlinearities, R-type adaptors and selectable Wright-Omega approximations used by real pedal models. |
| 4 | [hasenbanck/resampler](https://github.com/hasenbanck/resampler) | 35 | 2026-11-30 | DSP library | Refactor | Re-entry: updated - The dual-licensed Rust crate provides both a 16-64 sample-latency polyphase FIR and a mixed-radix FFT resampler, with f32 scalar and ARM NEON kernels plus explicit no_std support. |
| 5 | [cucuwritescode/adac](https://github.com/cucuwritescode/adac) | 44 | 2026-07-11 | Faust effect | Direct | Returning - ADAC converts trained FLAMO delay, gain, filter and matrix graphs into Faust, emits integer or fractional-delay FDNs, and computes a small-gain stability certificate over the exact single-precision parameters. |
| 6 | [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark) | 21 | 2026-12-05 | DSP library | Refactor | Re-entry: updated - The MIT, header-only C++20 library exposes setup-thread-allocated tape, Koren triode/tone-stack, and Jiles-Atherton transformer models and ships an exceptions-free embedded profile. |
| 7 | [Ion3rik/JonssonicDSP](https://github.com/Ion3rik/JonssonicDSP) | 11 | 2026-11-30 | DSP library | Refactor | Re-entry: updated - JonssonicDSP's MIT header set exposes scalar TPT/SVF filters, waveshaping, oversampling, modulated delays and a configurable feedback-delay-network reverb with readable per-sample APIs. |
| 8 | [Na1w/infinitedsp](https://github.com/Na1w/infinitedsp) | 21 | 2026-06-18 | DSP library | Refactor | Returning - The MIT no_std Rust library combines static DSP chains with predictive ZDF ladder and TPT filters, low-memory delay/reverb variants, tape delay, formant speech, and Karplus-Strong/brass models. |
| 9 | [tpt-solutions/tpt-dsp](https://github.com/tpt-solutions/tpt-dsp) | 1 | 2026-12-04 | DSP library | Refactor | Re-entry: updated - The dual-licensed Rust core provides no_std scalar filters, FFT/DCT/Hilbert, ring buffers and caller-buffer processing, while the adjacent audio crate supplies concrete FM, wavetable, subtractive, waveshaper, delay and EQ references. |
| 10 | [scjurgen/AbacDsp](https://github.com/scjurgen/AbacDsp) | 1 | 2026-11-09 | DSP library | Refactor | Returning - The MIT C++20 core combines Karplus-Strong strings, dispersion delays, fixed-array Schroeder diffusion, modulation and filter blocks behind a JUCE-free header layer. |

---

## Highlights & Port Ideas

**1. [cycfi/q](https://github.com/cycfi/q)** Stars 1469 - pushed 2026-12-02 - Portability Refactor
> C++ Library for Audio Digital Signal Processing

Why it ports: The reusable q_lib headers are separable from q_io audio-device, stream, and file code, but templates and memory behavior still need Cortex-M7 profiling. Evidence: q_lib/include/q/fx/biquad.hpp, q_lib/include/q/fx/delay.hpp, q_lib/include/q/fx/envelope.hpp, q_lib/include/q/fx/hilbert_quadrature.hpp.

Added value: Q's q_lib contributes reusable biquads, delay lines, envelopes, oscillators, and pitch utilities without requiring its q_io device layer.

Port idea: Start with q_lib biquad, delay, envelope, and oscillator headers; replace q_io with fixed board callbacks and benchmark template size plus denormal behavior.

**2. [madrona-labs/madronalib](https://github.com/madrona-labs/madronalib)** Stars 336 - pushed 2026-12-04 - Portability Stretch
> Madronalib: a C++ framework for DSP applications.

Why it ports: The header-only DSP layer is cleanly separated, but its four-lane math backend selects SSE4.1 or NEON with no Cortex-M7 scalar fallback and many processors own dynamic vectors. Evidence: source/DSP/MLDSPFilters.h, source/DSP/MLDSPDelays.h, source/DSP/MLDSPResampling.h, source/DSP/MLDSPGens.h.

Added value: Madronalib's mature MIT source/DSP layer combines vectorized filters, delays, generators, routing, resampling and approximation math behind one header-only include, separately from its RtAudio and VST examples.

Port idea: Implement a four-lane scalar float backend for MLDSPMathSIMD, then extract one filter-plus-delay chain with fixed buffers; leave matrix, networking, dynamic graph and FFT support out of the first Cortex-M7 build.

**3. [Chowdhury-DSP/chowdsp_wdf](https://github.com/Chowdhury-DSP/chowdsp_wdf)** Stars 203 - pushed 2026-12-05 - Portability Refactor
> Chowdhury DSP Wave Digital Filters Library

Why it ports: Compile-time wdft trees avoid runtime topology allocation and XSIMD is optional, but nonlinear Omega evaluation and complex R-type circuits require deliberate model and approximation choices. Evidence: include/chowdsp_wdf/wdft/wdft.h, include/chowdsp_wdf/wdft/wdft_nonlinearities.h, include/chowdsp_wdf/math/omega.h.

Added value: The BSD C++14 headers provide compile-time wave-digital circuit trees, diode and diode-pair nonlinearities, R-type adaptors and selectable Wright-Omega approximations used by real pedal models.

Port idea: Instantiate one fixed wdft diode clipper or tone stack without XSIMD, choose a lower-order Omega approximation if needed, and update component impedances only at control rate.

**4. [hasenbanck/resampler](https://github.com/hasenbanck/resampler)** Stars 35 - pushed 2026-11-30 - Portability Refactor
> Resampler optimized for audio

Why it ports: The crate has no_std, scalar and NEON implementations and preallocated processing buffers, but it still requires alloc/Vec/Arc and its NEON kernel targets AArch64 rather than Cortex-M7. Evidence: src/resampler_fir.rs, src/fir/neon.rs, src/window.rs.

Added value: The dual-licensed Rust crate provides both a 16-64 sample-latency polyphase FIR and a mixed-radix FFT resampler, with f32 scalar and ARM NEON kernels plus explicit no_std support.

Port idea: Start with the FIR path and scalar convolution, prebuild its 32-128 tap tables off the audio callback, replace alloc-owned buffers with a board arena, and benchmark the existing AArch64 NEON kernel only as an algorithm reference.

**5. [cucuwritescode/adac](https://github.com/cucuwritescode/adac)** Stars 44 - pushed 2026-07-11 - Portability Direct
> Automatic Differentiable Audio Compilation: differentiable audio graphs to real-time DSP

Why it ports: Python, PyTorch and FLAMO run only during offline training/export; the deployment artifact is a fixed Faust kernel whose delays, matrices, filters and stability verdict are explicit before firmware compilation. Evidence: src/adac/codegen/json_to_faust.py, src/adac/certificate.py, tests/integration/nice_reverb.dsp.

Added value: ADAC converts trained FLAMO delay, gain, filter and matrix graphs into Faust, emits integer or fractional-delay FDNs, and computes a small-gain stability certificate over the exact single-precision parameters.

Port idea: Train and certify a four- or eight-line FDN offline, export only the generated Faust kernel, compile it for Daisy or Teensy, and cap delay maxima to the measured internal or external memory budget.

**6. [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark)** Stars 21 - pushed 2026-12-05 - Portability Refactor
> Header-only C++20 audio DSP for real-time and offline processing. Filters, effects, analog circuit models, automatic dynamics, stereo tools, analysis and EBU R128 metering. Dependency-free DSP core with optional VST3, CLAP and Audio Unit adapters.

Why it ports: Individual header models keep allocation in prepare(), but C++20, dynamic setup storage, calibration work, and optional heavyweight processors require a deliberately small firmware subset. Evidence: Effects/TapeMachine.h, Effects/TubePreamp.h, Effects/TransformerModel.h, Core/AudioBuffer.h.

Added value: The MIT, header-only C++20 library exposes setup-thread-allocated tape, Koren triode/tone-stack, and Jiles-Atherton transformer models and ships an exceptions-free embedded profile.

Port idea: Port one TransformerModel or TubePreamp block, preallocate its channel state, start at 1x oversampling, and leave convolution, phase-vocoder, and 64-grain processors out of the firmware build.

**7. [Ion3rik/JonssonicDSP](https://github.com/Ion3rik/JonssonicDSP)** Stars 11 - pushed 2026-11-30 - Portability Refactor
> A Modular Realtime C++ Audio DSP Library.

Why it ports: Processing is scalar and host-independent, but channels, delay lines, oversamplers, matrices and some pointer helpers use dynamic vectors that must become bounded firmware storage. Evidence: include/jonssonic/models/reverb/feedback_delay_network.h, include/jonssonic/core/oversampling/oversampler.h, include/jonssonic/core/nonlinear/wave_shaper.h, include/jonssonic/core/filters/state_variable_filter.h.

Added value: JonssonicDSP's MIT header set exposes scalar TPT/SVF filters, waveshaping, oversampling, modulated delays and a configurable feedback-delay-network reverb with readable per-sample APIs.

Port idea: Freeze one mono or stereo SVF-plus-FDN configuration, replace prepare-time std::vector storage and pointer-vector helpers with fixed arrays, and omit the FFT utility layer.

**8. [Na1w/infinitedsp](https://github.com/Na1w/infinitedsp)** Stars 21 - pushed 2026-06-18 - Portability Refactor
> No description.

Why it ports: The core supports no_std and static dispatch, but it still requires alloc and many delay, reverb, granular and spectral modules own dynamic buffers that must become bounded firmware storage. Evidence: src/core/static_dsp_chain.rs, src/effects/filter/predictive_ladder.rs, src/effects/time/reverb.rs, src/synthesis/karplus_strong.rs.

Added value: The MIT no_std Rust library combines static DSP chains with predictive ZDF ladder and TPT filters, low-memory delay/reverb variants, tape delay, formant speech, and Karplus-Strong/brass models.

Port idea: Build no_std with one static chain, choose the low-memory delay or reverb plus one predictive ZDF or physical-model voice, replace alloc-owned buffers with a fixed arena, and omit OLA, granular, and spectral modules.

**9. [tpt-solutions/tpt-dsp](https://github.com/tpt-solutions/tpt-dsp)** Stars 1 - pushed 2026-12-04 - Portability Refactor
> Pure-Rust, real-time-safe DSP framework — zero-allocation audio/RF/control processing for desktop, WebAssembly, and no_std embedded targets. Dual-licensed MIT/Apache-2.0.

Why it ports: tpt-dsp-core genuinely builds no_std with a stable scalar fallback, but the synth/effect crate still relies on std, Vec and Box, so only core primitives are direct and musical blocks need fixed-storage rewrites. Evidence: tpt-dsp-core/src/filters.rs, tpt-dsp-core/src/ring.rs, tpt-dsp-core/src/simd_scalar.rs, tpt-dsp-audio/src/oscillator.rs.

Added value: The dual-licensed Rust core provides no_std scalar filters, FFT/DCT/Hilbert, ring buffers and caller-buffer processing, while the adjacent audio crate supplies concrete FM, wavetable, subtractive, waveshaper, delay and EQ references.

Port idea: Start with tpt-dsp-core --no-default-features and its scalar backend on thumbv7em; port one oscillator or waveshaper from tpt-dsp-audio to fixed arrays instead of bringing over its Vec/Box graph and convolution reverb.

**10. [scjurgen/AbacDsp](https://github.com/scjurgen/AbacDsp)** Stars 1 - pushed 2026-11-09 - Portability Refactor
> AbacDsp is a creative DSP library for audio plugins and standalone applications. Header-only, zero-dependency C++20 building blocks, with Lua scripting designed for LLM-assisted sound design.

Why it ports: The JUCE-free headers expose bounded processing blocks and fixed AudioBuffer storage, but selected delays and strings allocate vectors at construction and the full repository includes desktop-only Lua, analysis and host layers. Evidence: src/includes/Generators/KarplusStrongString.h, src/includes/Delays/DispersionDelay.h, src/includes/Diffuser/SchroederDiffuser.h, src/includes/Audio/AudioBuffer.h.

Added value: The MIT C++20 core combines Karplus-Strong strings, dispersion delays, fixed-array Schroeder diffusion, modulation and filter blocks behind a JUCE-free header layer.

Port idea: Start with one Karplus-Strong string plus the fixed-array Schroeder diffuser, replace its construction-time vectors with fixed storage, and leave Lua, spectral analysis and JUCE examples out.

---

## Previously Featured - Updates This Week

| Repo | Last Push | Status |
|------|-----------|--------|
| [UPDATED] [cycfi/q](https://github.com/cycfi/q) | 2026-12-02 | Updated |
| [UPDATED] [madrona-labs/madronalib](https://github.com/madrona-labs/madronalib) | 2026-12-04 | Updated |
| [NO CHANGE] [Signalsmith-Audio/dsp](https://github.com/Signalsmith-Audio/dsp) | 2026-10-20 | No change |
| [UPDATED] [hasenbanck/resampler](https://github.com/hasenbanck/resampler) | 2026-11-30 | Updated |
| [UPDATED] [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark) | 2026-12-05 | Updated |
| [NO CHANGE] [CuteDSP/RSCuteDSP](https://github.com/CuteDSP/RSCuteDSP) | 2026-06-17 | No change |
| [UPDATED] [Ion3rik/JonssonicDSP](https://github.com/Ion3rik/JonssonicDSP) | 2026-11-30 | Updated |
| [NO CHANGE] [SpotlightKid/adt](https://github.com/SpotlightKid/adt) | 2024-12-28 | No change |
| [UPDATED] [tpt-solutions/tpt-dsp](https://github.com/tpt-solutions/tpt-dsp) | 2026-12-04 | Updated |
| [NO CHANGE] [khenderson20/sonic-forge-dsp](https://github.com/khenderson20/sonic-forge-dsp) | 2026-05-10 | No change |

---

*Generated: 05 December 2026 - GitHub REST API - 37/37 queries successful - ~231 unique non-fork repos evaluated*
