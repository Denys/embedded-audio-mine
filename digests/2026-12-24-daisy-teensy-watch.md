# Daisy / Teensy Watch — 2026-12-24

## Executive summary

Due aggiornamenti qualificati, entrambi repeat materiali autorizzati: **DaisyFX v1.9.0/v1.9.1** e **PZD Daisy Pod Groovebox v4.3.3**. Nessun nuovo firmware Teensy 4.x sopra soglia. Nessuna compatibilità Daisy Field viene presunta.

Data run: **2026-12-24** (Europe/Zurich); cutoff: **2026-11-24**; overlap: **2026-12-23**.

## Pre-flight / discovery audit

- Main sincronizzato da `41f61fc1783776328a5556746cdc49593c86d964`; letti README, AGENTS, regole v0.3, hidden-gems protocol, common anti-repeat policy, feedback-tuning loop, prompt-evolution state, source registry, publication/selection trackers e common index.
- Controllati digest 2026-12-23/22, publication log e Codex `repo_feature_history.json` (snapshot 2026-12-17). PZD già pubblicato il 14 dicembre a v4.3.1; repeat autorizzato per v4.3.3 e nuovo audit/performance workflow. DaisyFX già pubblicato il 23 dicembre a v1.8.1; repeat autorizzato per v1.9.0/v1.9.1.
- Superfici: Daisy Projects/Examples, PJRC Audio Projects, GitHub release/compare/source, Altstrument recent/version, Codeberg e pagine vendor/core. Exa Search/fetch disponibili.
- Candidate pool: DaisyFX, PZD, MusicBrain, USB Audio Toy, Seed3 experiments, Corpsesoniq, Bell, OndaKit, D-TRK, Synth_Dexed e firmware index. Solo due con delta primario datato nell'overlap.
- PJRC Audio Projects direct fetch: `CRAWL_NOT_FOUND`; ricerca indicizzata disponibile ma nessun nuovo artefatto Teensy verificabile. Non sono stati usati reply o indexing dates come prova.
- Source registry: aggiornate Daisy Projects, Altstrument recent, PJRC e pagine release/compare dei due progetti.

## 1. perspective-amplification/DaisyFX v1.9.1 — STRONG_PASS (repeat materiale)

**Eventi:** [v1.9.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.9.0), 2026-12-23 11:01:21 UTC; [v1.9.1](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.9.1), 2026-12-23 12:08:53 UTC. [Compare v1.8.1…v1.9.1](https://github.com/perspective-amplification/DaisyFX/compare/v1.8.1...v1.9.1): 10 commit, 29 file; BIN stereo/amp presenti.

**Delta tecnico**
- Compressor Follow seleziona detector Self oppure Guitar. In Guitar, il detector usa l'ingresso clean mentre il segnale compresso può essere delay/reverb: ducking wet durante l'esecuzione e recupero tra le note. Envelope attack/release e gain reduction stereo-linked sul canale più alto.
- Nuove configurazioni Waterfall, How Soon e Ducked Ambience; pool più ampi per delay/reverb/slapback.
- Tremolo square-wave con fronti smooth-step da **5 ms** per evitare click/banda larga.
- Metronomo separato dalla logica ModDelay e fix per catene con tempo ma senza delay.

**Hardware/build/licenza:** Daisy Seed, build stereo/amp, BIN e GNU Make/DFU; firmware GPL-3.0-or-later, hardware associato CERN-OHL-S-2.0. Nessun target Field.

**Valore/adattamento:** il key-input è direttamente riutilizzabile per ducking wet nel Custom Pedals Multi-Delay: detector dry, gain envelope sul ritorno delay/reverb, attack/release indipendenti e stereo link esplicito. Il square LFO con edge limitato è un riferimento anti-click; 5 ms è un parametro del progetto, da verificare in spettro e rendere eventualmente dipendente da rate/banda. Clock/metronomo separati dal singolo effetto evitano coupling architetturale.

**Caveat:** nessuna nuova misura indipendente CPU/latency o validazione Field; performance non replicate.

Fonti: [v1.9.1](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.9.1) · [v1.9.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.9.0) · [diff](https://github.com/perspective-amplification/DaisyFX/compare/v1.8.1...v1.9.1) · [compressor](https://github.com/perspective-amplification/DaisyFX/blob/v1.9.1/effects/compressoreffect.cpp) · [tremolo](https://github.com/perspective-amplification/DaisyFX/blob/v1.9.1/effects/tremoloeffect.cpp) · [metronome](https://github.com/perspective-amplification/DaisyFX/blob/v1.9.1/effects/metronome.cpp).

## 2. Peteranthony1st/PZD-Daisy-Pod-Groovebox v4.3.3 — STRONG_PASS (repeat materiale)

**Evento:** [release v4.3.3](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.3.3), 2026-12-23 08:28:08 UTC, commit [fddcac1](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/fddcac1681263ee1358d4c201e2bea02cd93b794). Compare v4.3.1…v4.3.3: 3 commit, 40 file.

**Delta tecnico**
- Autore dichiara ~20% meno CPU audio: demo song ~35%→28%, idle ~18%→13%; misura sul Pod, non indipendente.
- Pan equal-power, coefficienti master filter e delay time spostati fuori dal per-sample path e ricalcolati solo al cambio parametri.
- `fast_memset.cpp` sostituisce il byte-loop newlib con store word-oriented; il commento riporta ~1.2% CPU precedente, ridotto circa a metà.
- Build opzionale `CPU_AUDIT=1`: profiler TIM7 a 9973 Hz campiona PC/IPSR, registra in SDRAM e scrive `PROF<n>.BIN`; script Python analizzano funzioni, contesti, interrupt e confronti prima/dopo.
- Microbench DTCM, AXI, D2, SDRAM e QSPI: letture sequenziali, pointer-chase cache hot/cold e scritture; check che il reset non dipenda da codice ITCM prima del suo popolamento.
- Ensemble: Fade anche sul filtro e depth smoothing; aggiunti sei STL enclosure.

**Hardware/build/licenza:** Daisy Pod STM32H750, OLED I²C aggiuntivo e SD; Make, `OPT=-O3`, `APP_TYPE=BOOT_QSPI`, linker script custom con ITCM; CPU audit esclusa dal release build. BIN e bootloader/QSPI path. PolyForm Noncommercial 1.0.0: non assumere riuso commerciale del firmware. Nessun build Field.

**Valore/adattamento:** riferimento raro per misurare placement DTCM/ITCM/AXI/SDRAM/QSPI invece di indovinarlo. Per Daisy Field: benchmark separato per callback e regioni di memoria, hot/cold cache e profili per blocco del Multi-Delay; il protocollo TIM7/PC/IPSR può essere ridotto al nostro target. La cache dei parametri fuori dal sample loop è una regola DSP utile: coefficienti e trigonometria su parameter change/block boundary, non per campione.

**Caveat:** numeri CPU dichiarati dall'autore, senza validazione indipendente jitter/late-block/THD; progetto active testing; licenza non commerciale; Pod/OLED/SD, non Field.

Fonti: [v4.3.3](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.3.3) · [commit](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/fddcac1681263ee1358d4c201e2bea02cd93b794) · [CPU audit guide](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/main/tools/cpu_audit/README.md) · [CPU audit source](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/main/src/cpu_audit.cpp) · [Makefile](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/main/src/Makefile) · [LICENSE](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/main/LICENSE).

## Esclusioni / HOLD

- MusicBrain v0.5.122 (2026-12-12): Teensy 4.1 reale, ma precedente all'overlap.
- Daisy Seed 3 USB Audio Toy: già pubblicato il 23 dicembre, nessun nuovo delta oggi.
- D-TRK, Corpsesoniq, Bell, OndaKit: nessun nuovo firmware/build/asset datato e verificabile.
- PJRC: direct fetch bloccato; nessun rilascio Teensy inferito dai reply.

## Prompt improvement for next run

- Altstrument recent ha anticipato v1.9.x e PZD v4.3.3; compare tag-to-tag ha isolato il delta reale.
- PJRC direct retrieval è fallito: mantenere search indicizzata come lead e cercare mirror/author links.
- Per le dichiarazioni CPU registrare workload, build flags, block size, clock e profilo per memoria quando disponibili.

## TL;DR

- **DaisyFX v1.9.0/v1.9.1:** Guitar-key sidechain per ducking wet, preset nuovi, square tremolo click-free e fix metronomo; release stereo/amp del 23 dicembre.
- **PZD v4.3.3:** ~20% CPU audio in meno secondo l'autore; profiler TIM7 e memory audit DTCM/AXI/D2/SDRAM/QSPI; commit fddcac1.
- **Riutilizzo:** sidechain dry-to-wet e square-LFO edge smoothing per Multi-Delay; profiler per placement e callback su Daisy Field.
- **Limiti:** misure PZD non replicate; PolyForm Noncommercial; nessun target Field dimostrato; PJRC direct fetch bloccato.
- **GitHub:** PR workflow in corso; stato merge/verifica da dichiarare solo dopo le operazioni.
