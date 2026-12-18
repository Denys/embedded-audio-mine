# Daisy / Teensy Watch — 2026-12-18

## Executive summary

Tre risultati superano la soglia: **daisyy-dub v1.1.0** per Daisy Seed, **LILLA Pitch Shift v0.0.13** per Teensy 4.1 e **Open Stomp v1.1.0** come riferimento adiacente i.MX RT1060/Cortex-M7. Tutti hanno sorgenti, percorso build o flash, licenza software verificabile e un delta concreto di riuso; il primo aggiunge anche file hardware di produzione. Nessun risultato è presentato come compatibile con Daisy Field: Field resta il target di adattamento e validazione.

Data di esecuzione: **2026-12-18** (Europe/Zurich); cutoff anti-repeat: **2026-11-18**; overlap dalla precedente scansione riuscita: **2026-12-13**.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; README, AGENTS, regole v0.3, tracker canonici, digest Watch recente e storia Codex-weekly verificati sul `main` a `fe379e94`.
- **Superfici distinte:** forum Electro-Smith Daisy Projects/Examples; PJRC Audio Projects e thread correlati; release/commit GitHub; GitLab/HFBK, Altstrument e altre pagine primarie o host alternativi.
- **Copertura:** oltre 10 candidati plausibili su almeno quattro classi di fonte e più famiglie di query; la maggioranza dei segnali iniziali non proveniva da GitHub. Dopo i primi qualificati è stata continuata la corsia forum/alternative-host.
- **Date:** fissate soltanto da release, commit e pagine primarie. Date d'indicizzazione, listing e reply recenti non sono stati trattati come release.
- **Accesso:** Exa disponibile senza reconnect, autenticazione aggiuntiva o rate limit.
- **Stop rule:** due batch indipendenti successivi non hanno prodotto un quarto evento recente sopra soglia.

## 1. sdiy/daisyy-dub v1.1.0 — STRONG_PASS

- **Evento verificato:** release [v1.1.0](https://git.hfbk.net/sdiy/daisyy/daisyy-software/daisyy-dub/-/releases/v1.1.0), commit `78fe9351`, datata **2026-12-07**; la release include `daisyy-dub.bin` e archivi sorgente.
- **Cosa cambia:** firmware Rust `no_std` per Daisy Seed con tre preset; ogni preset combina delay/reverb, nove caratteri di distorsione e otto effetti. Il delta v1.1.0 consolida il riverbero sia come carattere del delay sia come effetto indipendente, con room size 0.5–78.5 m, decay/freezing, tone, pre-delay e stereo width. Restano esplicite le politiche di tail `KEEP`/`CUT`, il panning stereo del dry, il ping-pong e il loop di feedback esterno.
- **Build/flash/test:** `rustup target add thumbv7em-none-eabihf`, quindi `make` produce `build/daisyy-dub.bin`; `make flash` usa `dfu-util` e il bootloader Daisy. Sono presenti test audio/pannello e `make test`. Firmware MIT.
- **Hardware/elettronica:** il repository [daisyy-hardware](https://git.hfbk.net/sdiy/daisyy/daisyy-hardware) contiene PCB 1.3, schematici/Horizon EDA, Gerber, BOM/IBOM e file meccanici per case; Daisy Seed, due ingressi TS con guadagno fino a +26.5 dB, due uscite TS, OLED, otto knob, sei pulsanti, RGB LED e MIDI DIN optoisolato opzionale. La licenza hardware non è stata localizzata: i file sono concreti ma non vanno chiamati open hardware senza chiarimento.
- **Perché vale l'esame:** è una catena delay/reverb realmente flashabile con routing stereo, feedback esterno e tail policy separata dall'effetto, oltre a un percorso PCB completo.
- **Adattamento Multi-Delay:** riusare la matrice PRE/MID/POST e feedback-loop, la distinzione `KEEP`/`CUT` e il ping-pong come layer di routing; portare e misurare su **Daisy Field** callback, SDRAM, transitori e saturazione del feedback prima di dichiarare supporto.
- **Caveat:** nessun target/build Daisy Field; licenza hardware non verificata; non sono presenti misure indipendenti di rumore, latenza, CPU o underrun.
- **Link primari:** [repo firmware](https://git.hfbk.net/sdiy/daisyy/daisyy-software/daisyy-dub), [commit](https://git.hfbk.net/sdiy/daisyy/daisyy-software/daisyy-dub/-/commits/main), [hardware](https://git.hfbk.net/sdiy/daisyy/daisyy-hardware).

## 2. SandroGrassia/LILLA_Pitch_Shift v0.0.13 — STRONG_PASS

- **Evento verificato:** prima release [LIlla_PitchShift_v_0_0_13](https://github.com/SandroGrassia/LILLA_Pitch_Shift/releases/tag/LIlla_PitchShift_v_0_0_13), pubblicata il **2026-11-19 01:11:21 UTC**, commit `7889e97`; asset flashabile `LIlla_PitchShift_v_0_0_13.hex` con SHA-256 `84ff89ef7bf23d2f50e6bc917ad2d3f78eac4987285730f23592f16c6691922c`.
- **Cosa cambia:** pitch shift FFT dual-band che conserva il tempo di riproduzione e separa l'analisi delle basse frequenze. Due voice fisiche sono condivise fra Performance, MIDI Loop, preview e Live Sampler; disponibili reverse, loop e ping-pong, capture circolare in PSRAM, attack cache e ridisegno parziale della waveform.
- **Architettura real-time:** capture I2S servita prima dell'FFT per non perdere campioni durante note sovrapposte; blocchi audio da 128 campioni a circa 44.1 kHz, Teensy Audio Library, 32 MB PSRAM e 128 KiB FRAM. Flag `FFT_TIMING`, `FFT_VOICE` e `FFT_SIGNAL` rendono osservabili timing, scheduling e segnale.
- **Build/flash/test:** PlatformIO environment `lilla_fft_r2` produce lo stesso HEX; upload con PlatformIO o Teensy Loader. Test host coprono adapter, scheduling, region control e regressioni applicative; checklist hardware include registrazione continua, note sovrapposte e stabilità del display.
- **Hardware/licenza:** Teensy 4.1 a 600 MHz su LILLA Hardware R2. Codice originale GPL-3.0-or-later, ma `LICENSING.md` segnala una questione non risolta fra GPLv3 e la condizione target-selection preservata da PJRC: riuso e distribuzione del firmware combinato richiedono verifica legale.
- **Perché vale l'esame:** scheduling I2S/FFT, ownership PSRAM, cache d'attacco e diagnostica sono riutilizzabili anche senza portare l'algoritmo completo.
- **Adattamento Multi-Delay:** usare il modello di buffer circolare e la disciplina I2S-first per una modalità granular/pitch-shift del delay; su **Daisy Field** servono un port dedicato e misure di callback, memoria, underrun e latenza — non esiste evidenza di compatibilità.
- **Caveat:** solo due voice simultanee incluse le release tail; il forward live capture richiede circa 116 ms di margine sorgente più preparazione/I/O, non una latenza end-to-end dichiarata; timbro e deadline di tutti gli effetti non sono garantiti; ambiguità di licenza da risolvere.
- **Link primari:** [repository](https://github.com/SandroGrassia/LILLA_Pitch_Shift), [release](https://github.com/SandroGrassia/LILLA_Pitch_Shift/releases/tag/LIlla_PitchShift_v_0_0_13).

## 3. JackMechem/open-stomp-firmware v1.1.0 — REF_PASS (adiacente Cortex-M7)

- **Evento verificato:** release stabile [v1.1.0](https://github.com/JackMechem/open-stomp-firmware/releases/tag/v1.1.0), build 92, pubblicata il **2026-12-13 00:21:19 UTC**; asset `open-stomp-1.1.0.bin`, SHA-256 `989e3603913f89b00416dd9e7dbeba319741ba78688a444adfca83c0eb04de3d`, costruito e controllato da GitHub Actions.
- **Cosa cambia:** ogni OD/FX, Mod, Delay e Reverb diventa un modulo `.osfx` caricabile; un effetto assente dalla chain non consuma CPU o memoria e può essere installato, cancellato o sostituito dal Manager. Il pack factory contiene 29 moduli da 1.5–9.4 KiB, circa 141 KiB complessivi.
- **Architettura:** SDK header-only senza heap/libm con `osfx.py new/info/run/compare/bench/build`; controlli, ring-out, warmup, stereo, delay/reverb primitives, oversampling e blocchi circuitali, con possibilità di includere DaisySP. Loader non privilegiato con MPU, codice in ITCM, RAM in SDRAM, limiti temporali, fault recovery verso dry pass-through, CRC/relocation validation e controllo NaN/Inf. Test QEMU coprono moduli malformati o che violano il budget.
- **Hardware/evidenza:** SORAN Dual Stomp Lite/Dual Stomp/Tiny Stomp, i.MX RT1060. [PR #4](https://github.com/JackMechem/open-stomp-firmware/pull/4) documenta test su Dual Stomp per install/delete/replace/restore e output mono/stereo; Lite/Tiny restavano da completare. Code pool 77 KiB ITCM, module RAM 4 MiB SDRAM; il looper passa da circa 140 s a 135 s. GPL-3.0.
- **Perché vale l'esame:** offre una reference concreta per runtime effect slots, budgeting memoria/tempo, tail/ring-out e fail-dry — direttamente utile a un Multi-Delay configurabile.
- **Adattamento Multi-Delay:** separare ABI DSP e UI, associare a ogni slot budget ITCM/SDRAM e deadline, preservare tail per ring-out e degradare a dry su fault. Validare un port su **Daisy Field**; l'architettura non è drop-in e non prova compatibilità.
- **Caveat:** non è Daisy né Teensy; firmware non ufficiale su hardware commerciale, con rischio brick/garanzia. Le build Lite/Tiny non hanno la stessa evidenza fisica della Dual Stomp.
- **Link primari:** [repository](https://github.com/JackMechem/open-stomp-firmware), [SDK](https://github.com/JackMechem/open-stomp-firmware/blob/main/firmware/sdk/README.md), [PR sandbox/loader #3](https://github.com/JackMechem/open-stomp-firmware/pull/3).

## HOLD / rejected

- **Corpsesoniq:** post Daisy del 16 dicembre con sampler/sequencer Seed3, otto strumenti e workflow song/live; nessun source repository, asset firmware, licenza o build path pubblico verificato, quindi HOLD.
- **PZD, MusicBrain, DaisyFX, OpenRig:** dentro il blocco anti-repeat; nessun nuovo delta successivo alle versioni già pubblicate.
- **daisyConvol v0.2:** evento dell'8 novembre, fuori cutoff.
- **Forum PJRC recenti:** i listing/reply non hanno fornito una release o commit primario recente sufficiente; nessuna data è stata inferita.
- **Spore v0.5.4:** firmware Daisy Seed/Seed3 ben documentato, ma release del 12 ottobre e ultimo commit del 25 ottobre; fuori cutoff e senza evento nuovo il 17–18 dicembre.
- **DaisyPodUsbAudio e altre voci appena eleggibili:** nessun nuovo evento materiale verificato, quindi nessun riempitivo.

## Analysed resources

Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; GitHub release/commit search; GitLab/HFBK; Codeberg; SourceHut; Altstrument; Hackster/Hackaday; Corpsesoniq; Daisy Community Garden; Daisy Seed IDE; PZD; MusicBrain; LILLA Pitch Shift; daisyy-dub; open-stomp; daisyConvol; OndaKit; parametric EQ; DaisyPodUsbAudio; Secret; current Daisy/PJRC forum threads.

## Tracker updates

- `data/published-repo-log.csv`: aggiunti i tre eventi effettivamente notificati, bloccati fino al **2027-01-17** salvo delta materiale verificato.
- `data/selected-projects.csv`: aggiunti come reference eccezionali daisyy-dub (routing/hardware Multi-Delay) e Open Stomp (runtime DSP sandboxed); LILLA resta nel log pubblicato ma non nella shortlist.
- `data/common-anti-repeat-index.csv`: righe canoniche derivate aggiunte per pubblicazioni e selezioni.
- `data/prompt-evolution-state.yaml`: avanzati scan, overlap/cutoff, selezioni, recheck e debito.
- `data/hidden-gems-source-registry.csv`: registrate/revalidate le tre pagine primarie.

## Prompt improvement for next run

- **Migliorato:** la corsia alternativa GitLab/HFBK ha trovato un progetto Daisy completo che la sola ricerca GitHub avrebbe perso; la corsia post-qualifica ha separato un reference adiacente da due target diretti.
- **Debole:** nessuno dei tre fornisce una build Daisy Field o misure indipendenti comparabili; una licenza hardware e una compatibilità software restano ambigue.
- **Regola proposta:** distinguere sempre `software reusable`, `hardware files present` e `hardware openly licensed`; per target adiacenti richiedere anche prova fisica almeno su una variante e un percorso di fail-safe.
- **Recheck:** nessun repeat prima del 2027-01-17 salvo release/firmware asset, nuovo target, misura indipendente, licenza risolta o delta DSP/architetturale sostanziale.
- **Field:** Daisy Field resta il target di port e benchmark, mai una compatibilità implicita.

## Questionnaire

1. Vuoi promuovere più firmware Daisy scritti in Rust/`no_std`, se build e flash sono riproducibili?
2. Per Multi-Delay ha più valore il routing/tail policy di daisyy-dub o la sandbox a slot di Open Stomp?
3. Le ambiguità di licenza come LILLA devono abbassare automaticamente un risultato da STRONG_PASS a REF_PASS?
4. Vuoi una matrice Field obbligatoria per ogni adattamento: callback, SDRAM, underrun, transiente, rumore e long soak?
5. I progetti con file hardware ma licenza hardware non localizzata devono restare fuori da `selected-projects.csv`?
6. Vuoi mantenere i target i.MX RT1060 adiacenti solo quando condividono primitive o vincoli con Teensy 4.x?

## TL;DR

- **daisyy-dub v1.1.0 (7 dicembre):** [release](https://git.hfbk.net/sdiy/daisyy/daisyy-software/daisyy-dub/-/releases/v1.1.0) con BIN flashabile, routing delay/reverb stereo, tail `KEEP/CUT`, feedback esterno e PCB completo; licenza hardware non localizzata.
- **LILLA Pitch Shift v0.0.13 (19 novembre):** [release](https://github.com/SandroGrassia/LILLA_Pitch_Shift/releases/tag/LIlla_PitchShift_v_0_0_13) per Teensy 4.1 con HEX, dual-band FFT, PSRAM scheduling e diagnostica; due voice e compatibilità GPL/PJRC da chiarire.
- **Open Stomp v1.1.0 (13 dicembre):** [release](https://github.com/JackMechem/open-stomp-firmware/releases/tag/v1.1.0) con 29 moduli runtime, budget ITCM/SDRAM, MPU, deadline e fail-dry; reference adiacente, non port Daisy/Teensy.
- **Riuso più utile:** combinare routing/tail di daisyy-dub con slot, budget e fault recovery di Open Stomp; usare scheduling I2S/PSRAM LILLA per pitch/granular delay e validare tutto su Daisy Field.
- **Limiti:** nessuna build Field o misura indipendente; una licenza hardware non verificata, una questione GPL/PJRC e rischio firmware non ufficiale su Open Stomp.
- **Persistenza:** PR principale [#76](https://github.com/Denys/embedded-audio-mine/pull/76) fusa; digest e tracker canonici verificati su `main` al commit `806f15f`.
