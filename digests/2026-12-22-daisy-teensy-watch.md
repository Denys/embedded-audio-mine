# Daisy / Teensy Watch — 2026-12-22

## Executive summary

Tre aggiornamenti superano la soglia: **DaisyFX v1.3.0** (repeat materiale), **Eight4aWish Joy v1.5.0 + Wish v1.1.0** (nuovi firmware Patch.Init non ancora pubblicati nel digest) e **Synth_Dexed** (nuova capacità DSP per Teensy). La corsia PJRC ha inoltre fatto emergere un thread hardware recente, ma non un nuovo artefatto di board verificato. Nessun risultato viene dichiarato compatibile con Daisy Field.

Data run: **2026-12-22** (Europe/Zurich); cutoff anti-repeat: **2026-11-22**; overlap dalla scansione riuscita precedente: **2026-12-21**.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata in `data/prompt-evolution-state.yaml`; nessuna preferenza è stata inferita. Il questionario interattivo non viene allegato a questa esecuzione automatica non-interattiva.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`. Ispezionati README, AGENTS, regole v0.3, hidden-gems protocol, common anti-repeat policy, feedback-tuning loop, prompt-evolution state, source registry, publication/selection trackers, common index, digest Watch del 18 dicembre e Codex weekly del 17 dicembre.
- **Base repository:** `main` sincronizzato e letto al commit `00efc69e61ff3a684dd1b9a443e07bf41d7afd1d`; i record pubblicati prevalgono su indici o note di ricerca.
- **Superfici e classi:** Electro-Smith Daisy Projects; PJRC Teensy Audio Projects; GitHub release/commit/source; Codeberg; Altstrument recent/version pages; pagine personali e guide Eight4aWish. Classi coperte: forum, repository/forge, release index, personal project pages e hardware/build documentation.
- **Domini distinti:** community.daisy.audio, forum.pjrc.com, github.com, codeberg.org, altstrument.org, eight4awish.com, hackaday.io, pjrc.com e daisy.audio.
- **Query families:** nuovi firmware/release Daisy; Teensy Audio Projects e hardware; commit/release GitHub; Codeberg/host alternativi e firmware version index. Batch di controllo indipendenti dopo i primi candidati non hanno aggiunto un quarto progetto sopra soglia.
- **Candidate pool:** 11 candidati plausibili: DaisyFX, Joy, Wish, Synth_Dexed, D-TRK, Bell, Corpsesoniq, Daisy Seed IDE, Seed3 bring-up/adapter, Eight4aWish Teensy Eurorack board e DaisyPodUsbAudio.
- **Date:** release e commit date verificate su pagine primarie/API; l'ora relativa “yesterday” del forum PJRC non è stata usata come prova di release.
- **Accesso:** Exa disponibile. Le pagine Codeberg di Synth_Dexed restituiscono contenuto anti-scraper/rumore con fetch diretto; il risultato indicizzato del repository espone commit, README, licenze e percorso PlatformIO. Questo limite è mantenuto esplicitamente nel livello di confidenza.
- **Source registry:** aggiornate le date di verifica delle superfici Daisy/PJRC/Altstrument/Eight4aWish; aggiunte la pagina release DaisyFX e la pagina repository Codeberg Synth_Dexed.
- **Stop rule:** dopo la prima selezione sono state controllate ulteriori corsie indipendenti forum, release index e forge alternativo; non è emerso un quarto candidato con delta e artefatti superiori.

## 1. perspective-amplification/DaisyFX v1.3.0 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v1.3.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.3.0), pubblicata **2026-12-21 12:01 UTC**, commit `a673f596`. La release precedente v1.2.0 è dello stesso giorno; il confronto [v1.2.0…v1.3.0](https://github.com/perspective-amplification/DaisyFX/compare/v1.2.0...v1.3.0) mostra cinque commit e i file effettivamente aggiunti/modificati.
- **Delta che autorizza il repeat rispetto a v1.1.0 del 14 dicembre:** arriva un tuner utilizzabile dal pedale, con settings menu/protocollo v19, ritorno corretto a bypass quando si esce dal tuner, e aggiornamento incrementale della barra/ display che ridisegna solo le regioni cambiate. Non è un bump cosmetico: sono nuovi file UI e test host dedicati.
- **Implementazione verificata:** `ui/tunermeter.h` contiene la logica di redraw incrementale; `tests/host/tunermetertests.cpp` verifica tutti gli spostamenti e i cambi colore della barra, oltre al caso “nessun pixel da ridisegnare”. La checklist documenta il comportamento tuner/bypass/settings e l'esito del test hardware del proprietario su entrambe le build.
- **Build/flash:** GNU Make + `arm-none-eabi`; `make PLATFORM=stereo` / `make PLATFORM=amp`; DFU via Daisy bootloader. Release con BIN stereo e amp, rispettivamente 321,756 e 325,460 byte, con SHA-256 nei metadati GitHub.
- **Hardware/licenza:** Daisy Seed STM32H750, build stereo e amp; software GPL-3.0-or-later. Nessun nuovo PCB dichiarato. Il test hardware è una smoke checklist, non una nuova misura di prestazioni.
- **Perché interessa:** esempio concreto di UI embedded che limita le transazioni lente del display, separa la logica grafica in funzioni testabili su host e gestisce correttamente la transizione tuner/bypass.
- **Adattamento Multi-Delay:** usare la stessa logica “dirty region” per OLED/encoder status, meter feedback e indicatori tap; tenere separato il cambio di modalità dal routing audio e testare le transizioni senza audio residuo.
- **Caveat:** le verifiche hardware sono dell'autore; nessun target Daisy Field e nessuna misura di callback/CPU aggiuntiva nella release.
- **Fonti primarie:** [release v1.3.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.3.0), [confronto v1.2.0…v1.3.0](https://github.com/perspective-amplification/DaisyFX/compare/v1.2.0...v1.3.0), [tuner meter](https://github.com/perspective-amplification/DaisyFX/blob/v1.3.0/ui/tunermeter.h), [host tests](https://github.com/perspective-amplification/DaisyFX/blob/v1.3.0/tests/host/tunermetertests.cpp), [hardware smoke checklist](https://github.com/perspective-amplification/DaisyFX/blob/v1.3.0/docs/smoke-checklist.md).

## 2. Eight4aWish/eurorack_daisy_patch_init: Joy v1.5.0 + Wish v1.1.0 — STRONG_PASS

- **Eventi verificati:** [Joy v1.5.0](https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/joy-v1.5.0) pubblicato **2026-12-18 14:34 UTC**; [Wish v1.1.0](https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/wish_patch_init-v1.1.0) pubblicato **2026-12-18 20:55 UTC**. È un repeat del repository già pubblicato il 31 ottobre, ma fuori dalla finestra di 30 giorni e con due release firmware concrete.
- **Cosa cambia:** la calibrazione V/oct viene spostata in un blocco flash dedicato al modulo, condiviso tra Joy e Wish (anche Joy Lite/MultiOsc); cambiare firmware non cancella più la calibrazione. Una cattura non plausibile viene rifiutata senza sovrascrivere il valore precedente. Joy v1.5.0 misura anche l'offset del jack FM non collegato: l'autore riporta tre moduli calibrati entro 6 cent rispetto alla stessa nota. Wish v1.1.0 porta la stessa calibrazione condivisa e un BIN riproducibile byte-per-byte.
- **Implementazione:** codice comune `common/unit_cal.h`; Joy usa OLED 64×48 e 48 modelli Braids; Wish porta Beads come granular texture synth su Patch.Init stock, con freeze, clock/gate, quattro controlli su tre layer e load governor. Il nuovo libDaisy v9.0.0 corregge la scala dei knob/CV che nelle versioni precedenti risultava circa 3% bassa.
- **Build/flash:** Makefile con libDaisy/DaisySP e submodule locali; `make` e `make program-dfu`, oppure BIN su microSD FAT32 tramite Daisy bootloader. Wish pubblica SHA-256 `6d0c0d440462e406c697d8727e2905a136268cb5bab087b16d0cca94aeb01868`; Joy pubblica SHA-256 `1489093e352831a18332c9018feb3f38a45fa2096fcf83e8237722041286e3d6`.
- **Hardware/licenza:** Joy richiede Daisy Patch.Init stock più OLED SSD1306 64×48 e pannello/wiring; Wish funziona sul Patch.Init stock senza modifiche hardware. Entrambi MIT, con notice per dipendenze; DSP Braids/Beads MIT.
- **Perché interessa:** la calibrazione condivisa è un pattern utile per separare dati persistenti del modulo da impostazioni specifiche dell'app, evitando che firmware diversi sovrascrivano calibrazioni analogiche indipendenti.
- **Adattamento Multi-Delay:** conservare in area non sovrascritta dai preset la calibrazione pot/ADC e la mappatura encoder; validare plausibilità della calibrazione e usare commit atomico solo dopo controlli min/max e rail. La parte Beads offre anche un riferimento pratico per granular delay e freeze.
- **Caveat:** target Patch.Init, non Daisy Field; le misure di matching entro 6 cent sono riportate dall'autore su tre moduli, non una campagna indipendente. Il build bit-identico è documentato per Apple Silicon/toolchain xPack specifica.
- **Fonti primarie:** [Joy release](https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/joy-v1.5.0), [Wish release](https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/wish_patch_init-v1.1.0), [repo firmware](https://github.com/Eight4aWish/eurorack_daisy_patch_init), [moduli e build guide](https://eight4awish.com/modules/).

## 3. dcoredump/Synth_Dexed — PASS (Teensy DSP library)

- **Evento verificato:** commit Codeberg `275bc738dc` del **2026-12-20 13:15 CET**.
- **Cosa cambia:** aggiunti otto shape di operatore TX81Z e waveform custom su tabelle da 256 campioni Q30, con interpolazione lineare, in tutti e tre gli engine. Esposta API C++ `setWaveform/getWaveform/setCustomWave/clearCustomWave` e binding Python; il commit corregge anche la gestione di fase/LUT/envelope e un crash preesistente dovuto a `ProcessorVoice`/`Env` non inizializzati durante `keyup()`.
- **Build/test:** library per Teensy 3.5/3.6/4.x con audio shield SGTL5000; PlatformIO build di default `pio run` (teensy41) e flash `pio run -e teensy41 -t upload`. È indicato un test Python `pytest test_waveforms.py` e demo host con export WAV. Non è stata eseguita una build o prova hardware in questa scansione.
- **Licenza:** il progetto descrive MicroDexed come GPLv3 e il componente msfa come Apache-2.0; verificare la licenza del componente specifico prima di estrarre o redistribuire codice.
- **Perché interessa:** nuova generazione waveform in un engine FM embedded e una regressione crash fixata; soprattutto, il percorso host Python permette di iterare e confrontare DSP senza flashare ogni variante.
- **Adattamento Multi-Delay:** non è un delay engine. Il riuso più sensato è come riferimento per LFO/oscillatori di modulazione a fase fixed-point, tabelle Q30 e test host delle waveform che pilotano delay-time, pan e modulation depth.
- **Caveat:** Codeberg blocca/avvelena il fetch automatico diretto; commit, README, API, target e build path sono emersi dal risultato indicizzato del repository. Nessuna release BIN o misura CPU su Teensy verificata.
- **Fonti primarie:** [Codeberg repository](https://codeberg.org/dcoredump/Synth_Dexed), [commit 275bc738dc](https://codeberg.org/dcoredump/Synth_Dexed/commit/275bc738dc).

## HOLD / not promoted

- **D-TRK v2.3.3 (21 dicembre):** release reale, ma le note dichiarano che il firmware DIY WT32-SC01 Plus + Teensy 4.1 è invariato rispetto a v2.3.0. Il delta riguarda soprattutto port handheld e comportamento XY/FX automation; non è un nuovo aggiornamento firmware Teensy.
- **Eight4aWish “Teensy 4.1 Eurorack board” (PJRC thread del 21 dicembre):** il thread è nuovo, ma il board Rev A e i suoi file erano già documentati. L'ultimo commit hardware del 17 dicembre aggiunge un pin map per un possibile adapter Neuro N6; il documento dichiara esplicitamente nessun layout e nessuna prova hardware. Non è un nuovo board Teensy verificato.
- **Bell:** thread Daisy del 20 dicembre mostra un linguaggio/tool visuale, ma non è disponibile una beta pubblica con source/build path verificabile.
- **Corpsesoniq Seed3:** rimane senza firmware/source/build path pubblico verificabile.
- **Daisy Seed IDE:** interessante emulator/debugger, ma il supporto Windows era già emerso a novembre; nessun delta verificato nel periodo corrente.
- **DaisyPodUsbAudio:** progetto concreto già tracciato, nessuna nuova release/commit materiale nel periodo.
- **Seed3 bring-up:** discussione tecnica utile su QSPI/SDRAM, ma i PoC e le PR erano precedenti alla scansione precedente e non risultano nuovi merge o misure dal 18 dicembre.

## Analysed resources

Electro-Smith Daisy Projects and Examples; PJRC Teensy Audio Projects; Altstrument recent firmware index; Eight4aWish module index and build pages; DaisyFX release/compare/source/test files; Joy and Wish releases and source README; Codeberg Synth_Dexed repository index; GitHub release and commit APIs; Daisy Seed IDE, Bell, Corpsesoniq, D-TRK and Seed3 bring-up leads.

## Tracker updates

- `data/published-repo-log.csv`: DaisyFX aggiornato con repeat materiale v1.2.0/v1.3.0; Eight4aWish Patch.Init aggiornato con Joy v1.5.0/Wish v1.1.0; Synth_Dexed aggiunto come PASS.
- `data/selected-projects.csv`: Synth_Dexed aggiunto come reference DSP Teensy eccezionale.
- `data/hidden-gems-source-registry.csv`: superfici dinamiche verificate aggiornate; Codeberg Synth_Dexed e DaisyFX releases aggiunti.
- `data/common-anti-repeat-index.csv`: rigenerato per riflettere le righe canoniche pubblicate e la nuova selezione.
- Nessuna modifica a regole stabili o prompt-evolution state: nessun feedback esplicito e nessuna nuova regola durevole giustificata.

## Prompt improvement for next run

- Mantenere Codeberg tra le corsie indipendenti; quando il fetch diretto è bloccato, cercare una mirror page solo come corroborazione, senza promuovere README mirror non aggiornati.
- Separare esplicitamente release app/handheld da firmware del target embedded: una release multi-platform non è automaticamente un aggiornamento Teensy.
- Recheck queue: Synth_Dexed solo dopo un successivo commit o prova hardware; Bell solo con beta pubblica; Corpsesoniq solo con firmware/build source; Neuro N6 adapter solo dopo schema/layout e bring-up.

## TL;DR

- [DaisyFX v1.3.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v1.3.0): tuner, settings/protocol v19 e redraw incrementale del display; nuovi host test e smoke test su entrambe le build.
- [Joy v1.5.0](https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/joy-v1.5.0) + [Wish v1.1.0](https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/wish_patch_init-v1.1.0): calibrazione V/oct condivisa e persistente; Joy corregge anche offset FM, Wish ha BIN riproducibile.
- [Synth_Dexed](https://codeberg.org/dcoredump/Synth_Dexed): otto waveform TX81Z e custom Q30 tables su Teensy 4.x, con API e host tests; Codeberg fetch diretto resta limitato.
- Riuso prioritario: dirty-region UI + calibrazione persistente per Daisy; Q30 waveform/LFO e host regression per Teensy.
- Nessun candidato nuovo Daisy Field; nessuna compatibilità Field dichiarata.
