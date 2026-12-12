# 2026-12-12 - Weekly Portable Audio DSP GitHub Digest

> Scope: computer-first synths, effects, DSP libraries, and building blocks with realistic Daisy Seed or Teensy 4.x portability
> Ranking: stars x 2 + forks x 3 + recency + portability + value - desktop penalties
> Portability: Direct = mostly ready, Refactor = extractable, Stretch = high-value but costly
> Rotation: previous digest repos need fresh activity; repos with fewer than 3 total digest appearances cannot repeat inside 30 days

---

## Top 10 Repos

| # | Repo | Stars | Last Push | Topic | Portability | Note |
|---|------|-------|-----------|-------|-------------|------|
| 1 | [cycfi/q](https://github.com/cycfi/q) | 1473 | 2026-12-12 | DSP library | Refactor | Re-entry: updated - Q's q_lib contributes reusable biquads, delay lines, envelopes, oscillators, and pitch utilities without requiring its q_io device layer. |
| 2 | [RustAudio/dasp](https://github.com/RustAudio/dasp) | 1210 | 2026-01-12 | DSP library | Direct | Returning - The dual MIT/Apache Rust crates provide no_std frames, sample conversion, fixed or borrowed ring buffers, interpolation, RMS/peak envelopes and allocation-free slice processing as independent modules. |
| 3 | [Themaister/libfmsynth](https://github.com/Themaister/libfmsynth) | 365 | 2020-06-28 | FM synth | Refactor | Returning - The MIT C core supplies eight operators, an arbitrary 8x8 modulation matrix, per-operator envelopes, carrier selection and hard-real-time rendering with scalar and ARM NEON paths. |
| 4 | [madrona-labs/madronalib](https://github.com/madrona-labs/madronalib) | 336 | 2026-12-08 | DSP library | Stretch | Re-entry: updated - Madronalib's mature MIT source/DSP layer combines vectorized filters, delays, generators, routing, resampling and approximation math behind one header-only include, separately from its RtAudio and VST examples. |
| 5 | [Chowdhury-DSP/chowdsp_wdf](https://github.com/Chowdhury-DSP/chowdsp_wdf) | 204 | 2026-12-06 | DSP library | Refactor | Re-entry: updated - The BSD C++14 headers provide compile-time wave-digital circuit trees, diode and diode-pair nonlinearities, R-type adaptors and selectable Wright-Omega approximations used by real pedal models. |
| 6 | [PaulBatchelor/sndkit](https://github.com/PaulBatchelor/sndkit) | 148 | 2025-01-23 | DSP library | Refactor | Returning - The MIT/Unlicense literate toolkit tangles self-contained C89 kernels and includes concrete talkbox, PADsynth, Verbity reverb and noise modules that can be extracted independently of its LIL/Graforge host. |
| 7 | [Signalsmith-Audio/elliptic-blep](https://github.com/Signalsmith-Audio/elliptic-blep) | 80 | 2025-08-21 | Core building blocks | Direct | Returning - The MIT single header implements an 11th-order elliptic BLEP for step, impulse and slope discontinuities, including optional all-pass phase compensation and predesigned coefficients. |
| 8 | [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark) | 21 | 2026-12-12 | DSP library | Refactor | Re-entry: updated - The MIT, header-only C++20 library exposes setup-thread-allocated tape, Koren triode/tone-stack, and Jiles-Atherton transformer models and ships an exceptions-free embedded profile. |
| 9 | [Ion3rik/JonssonicDSP](https://github.com/Ion3rik/JonssonicDSP) | 11 | 2026-12-10 | DSP library | Refactor | Re-entry: updated - JonssonicDSP's MIT header set exposes scalar TPT/SVF filters, waveshaping, oversampling, modulated delays and a configurable feedback-delay-network reverb with readable per-sample APIs. |
| 10 | [tpt-solutions/tpt-dsp](https://github.com/tpt-solutions/tpt-dsp) | 1 | 2026-12-08 | DSP library | Refactor | Re-entry: updated - The dual-licensed Rust core provides no_std scalar filters, FFT/DCT/Hilbert, ring buffers and caller-buffer processing, while the adjacent audio crate supplies concrete FM, wavetable, subtractive, waveshaper, delay and EQ references. |

---

## Highlights & Port Ideas

**1. [cycfi/q](https://github.com/cycfi/q)** Stars 1473 - pushed 2026-12-12 - Portability Refactor
> C++ Library for Audio Digital Signal Processing

Why it ports: The reusable q_lib headers are separable from q_io audio-device, stream, and file code, but templates and memory behavior still need Cortex-M7 profiling. Evidence: q_lib/include/q/fx/biquad.hpp, q_lib/include/q/fx/delay.hpp, q_lib/include/q/fx/envelope.hpp, q_lib/include/q/fx/hilbert_quadrature.hpp.

Added value: Q's q_lib contributes reusable biquads, delay lines, envelopes, oscillators, and pitch utilities without requiring its q_io device layer.

Port idea: Start with q_lib biquad, delay, envelope, and oscillator headers; replace q_io with fixed board callbacks and benchmark template size plus denormal behavior.

**2. [RustAudio/dasp](https://github.com/RustAudio/dasp)** Stars 1210 - pushed 2026-01-12 - Portability Direct
> The fundamentals for Digital Audio Signal Processing. Formerly `sample`.

Why it ports: The core crates explicitly support no_std, fixed arrays, borrowed slices and fixed ring buffers; graph and allocation-backed adapters can be left out of the firmware feature set. Evidence: dasp_signal/src/lib.rs, dasp_interpolate/src/lib.rs, dasp_ring_buffer/src/lib.rs, dasp_envelope/src/lib.rs.

Added value: The dual MIT/Apache Rust crates provide no_std frames, sample conversion, fixed or borrowed ring buffers, interpolation, RMS/peak envelopes and allocation-free slice processing as independent modules.

Port idea: Build only frame, sample, slice, ring_buffer and linear interpolation with --no-default-features; avoid dasp_graph and allocation-backed signal adapters, which are unnecessary in a fixed callback.

**3. [Themaister/libfmsynth](https://github.com/Themaister/libfmsynth)** Stars 365 - pushed 2020-06-28 - Portability Refactor
> A C library which implements an FM synthesizer

Why it ports: A scalar hard-real-time C renderer exists, but eight operators and an 8x8 matrix per voice are expensive, while the optimized NEON code targets ARMv7/8 rather than Cortex-M7. Evidence: src/fmsynth.c, include/fmsynth.h, src/arm/fmsynth_arm.c.

Added value: The MIT C core supplies eight operators, an arbitrary 8x8 modulation matrix, per-operator envelopes, carrier selection and hard-real-time rendering with scalar and ARM NEON paths.

Port idea: Start from the scalar C renderer with one to four voices and four operators, keep its 32-sample control updates, then benchmark whether Teensy 4 M7 scalar throughput makes the ARMv7 NEON path unnecessary.

**4. [madrona-labs/madronalib](https://github.com/madrona-labs/madronalib)** Stars 336 - pushed 2026-12-08 - Portability Stretch
> Madronalib: a C++ framework for DSP applications.

Why it ports: The header-only DSP layer is cleanly separated, but its four-lane math backend selects SSE4.1 or NEON with no Cortex-M7 scalar fallback and many processors own dynamic vectors. Evidence: source/DSP/MLDSPFilters.h, source/DSP/MLDSPDelays.h, source/DSP/MLDSPResampling.h, source/DSP/MLDSPGens.h.

Added value: Madronalib's mature MIT source/DSP layer combines vectorized filters, delays, generators, routing, resampling and approximation math behind one header-only include, separately from its RtAudio and VST examples.

Port idea: Implement a four-lane scalar float backend for MLDSPMathSIMD, then extract one filter-plus-delay chain with fixed buffers; leave matrix, networking, dynamic graph and FFT support out of the first Cortex-M7 build.

**5. [Chowdhury-DSP/chowdsp_wdf](https://github.com/Chowdhury-DSP/chowdsp_wdf)** Stars 204 - pushed 2026-12-06 - Portability Refactor
> Chowdhury DSP Wave Digital Filters Library

Why it ports: Compile-time wdft trees avoid runtime topology allocation and XSIMD is optional, but nonlinear Omega evaluation and complex R-type circuits require deliberate model and approximation choices. Evidence: include/chowdsp_wdf/wdft/wdft.h, include/chowdsp_wdf/wdft/wdft_nonlinearities.h, include/chowdsp_wdf/math/omega.h.

Added value: The BSD C++14 headers provide compile-time wave-digital circuit trees, diode and diode-pair nonlinearities, R-type adaptors and selectable Wright-Omega approximations used by real pedal models.

Port idea: Instantiate one fixed wdft diode clipper or tone stack without XSIMD, choose a lower-order Omega approximation if needed, and update component impedances only at control rate.

**6. [PaulBatchelor/sndkit](https://github.com/PaulBatchelor/sndkit)** Stars 148 - pushed 2025-01-23 - Portability Refactor
> A collection of highly portable audio DSP algorithms, written in ANSI C using literate programming.

Why it ports: Individual C89 init/tick kernels are small and self-contained, but the repository's default graph/interpreter layer allocates and must be excluded in favor of selected caller-owned modules. Evidence: extra/talkbox/talkbox.c, extra/padsynth/padsynth.c, extra/verbity/verbity.c, extra/brown/brown.c.

Added value: The MIT/Unlicense literate toolkit tangles self-contained C89 kernels and includes concrete talkbox, PADsynth, Verbity reverb and noise modules that can be extracted independently of its LIL/Graforge host.

Port idea: Tangle or copy one sk_* init/tick kernel, move setup allocation into caller-owned state, and exclude the LIL interpreter, graph allocator and FFT-based modules from the first firmware build.

**7. [Signalsmith-Audio/elliptic-blep](https://github.com/Signalsmith-Audio/elliptic-blep)** Stars 80 - pushed 2025-08-21 - Portability Direct
> Code to accompany the ADC24 talk

Why it ports: The runtime is one MIT header with fixed pole/state counts; only the constructor's fractional-step vector should become build-time or fixed-capacity storage. Evidence: elliptic-blep.h.

Added value: The MIT single header implements an 11th-order elliptic BLEP for step, impulse and slope discontinuities, including optional all-pass phase compensation and predesigned coefficients.

Port idea: Generate the fractional-step pole table at build time or replace its setup vector with a fixed array, then use the residue path for one saw/pulse oscillator and profile the eight complex states.

**8. [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark)** Stars 21 - pushed 2026-12-12 - Portability Refactor
> Header-only C++20 audio DSP for real-time and offline processing. Filters, effects, analog circuit models, automatic dynamics, stereo tools, analysis and EBU R128 metering. Dependency-free DSP core with optional VST3, CLAP and Audio Unit adapters.

Why it ports: Individual header models keep allocation in prepare(), but C++20, dynamic setup storage, calibration work, and optional heavyweight processors require a deliberately small firmware subset. Evidence: Effects/TapeMachine.h, Effects/TubePreamp.h, Effects/TransformerModel.h, Core/AudioBuffer.h.

Added value: The MIT, header-only C++20 library exposes setup-thread-allocated tape, Koren triode/tone-stack, and Jiles-Atherton transformer models and ships an exceptions-free embedded profile.

Port idea: Port one TransformerModel or TubePreamp block, preallocate its channel state, start at 1x oversampling, and leave convolution, phase-vocoder, and 64-grain processors out of the firmware build.

**9. [Ion3rik/JonssonicDSP](https://github.com/Ion3rik/JonssonicDSP)** Stars 11 - pushed 2026-12-10 - Portability Refactor
> A Modular Realtime C++ Audio DSP Library.

Why it ports: Processing is scalar and host-independent, but channels, delay lines, oversamplers, matrices and some pointer helpers use dynamic vectors that must become bounded firmware storage. Evidence: include/jonssonic/models/reverb/feedback_delay_network.h, include/jonssonic/core/oversampling/oversampler.h, include/jonssonic/core/nonlinear/wave_shaper.h, include/jonssonic/core/filters/state_variable_filter.h.

Added value: JonssonicDSP's MIT header set exposes scalar TPT/SVF filters, waveshaping, oversampling, modulated delays and a configurable feedback-delay-network reverb with readable per-sample APIs.

Port idea: Freeze one mono or stereo SVF-plus-FDN configuration, replace prepare-time std::vector storage and pointer-vector helpers with fixed arrays, and omit the FFT utility layer.

**10. [tpt-solutions/tpt-dsp](https://github.com/tpt-solutions/tpt-dsp)** Stars 1 - pushed 2026-12-08 - Portability Refactor
> Pure-Rust, real-time-safe DSP framework — zero-allocation audio/RF/control processing for desktop, WebAssembly, and no_std embedded targets. Dual-licensed MIT/Apache-2.0.

Why it ports: tpt-dsp-core genuinely builds no_std with a stable scalar fallback, but the synth/effect crate still relies on std, Vec and Box, so only core primitives are direct and musical blocks need fixed-storage rewrites. Evidence: tpt-dsp-core/src/filters.rs, tpt-dsp-core/src/ring.rs, tpt-dsp-core/src/simd_scalar.rs, tpt-dsp-audio/src/oscillator.rs.

Added value: The dual-licensed Rust core provides no_std scalar filters, FFT/DCT/Hilbert, ring buffers and caller-buffer processing, while the adjacent audio crate supplies concrete FM, wavetable, subtractive, waveshaper, delay and EQ references.

Port idea: Start with tpt-dsp-core --no-default-features and its scalar backend on thumbv7em; port one oscillator or waveshaper from tpt-dsp-audio to fixed arrays instead of bringing over its Vec/Box graph and convolution reverb.

---

## Previously Featured - Updates This Week

| Repo | Last Push | Status |
|------|-----------|--------|
| [UPDATED] [cycfi/q](https://github.com/cycfi/q) | 2026-12-12 | Updated |
| [UPDATED] [madrona-labs/madronalib](https://github.com/madrona-labs/madronalib) | 2026-12-08 | Updated |
| [UPDATED] [Chowdhury-DSP/chowdsp_wdf](https://github.com/Chowdhury-DSP/chowdsp_wdf) | 2026-12-06 | Updated |
| [NO CHANGE] [hasenbanck/resampler](https://github.com/hasenbanck/resampler) | 2026-11-30 | No change |
| [NO CHANGE] [cucuwritescode/adac](https://github.com/cucuwritescode/adac) | 2026-07-11 | No change |
| [UPDATED] [CristianMoresi/DSPark](https://github.com/CristianMoresi/DSPark) | 2026-12-12 | Updated |
| [UPDATED] [Ion3rik/JonssonicDSP](https://github.com/Ion3rik/JonssonicDSP) | 2026-12-10 | Updated |
| [NO CHANGE] [Na1w/infinitedsp](https://github.com/Na1w/infinitedsp) | 2026-06-18 | No change |
| [UPDATED] [tpt-solutions/tpt-dsp](https://github.com/tpt-solutions/tpt-dsp) | 2026-12-08 | Updated |
| [UPDATED] [scjurgen/AbacDsp](https://github.com/scjurgen/AbacDsp) | 2026-12-08 | Updated |

---

*Generated: 12 December 2026 - GitHub REST API - 37/37 queries successful - ~231 unique non-fork repos evaluated*
