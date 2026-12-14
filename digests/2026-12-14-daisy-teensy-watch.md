# Daisy / Teensy Watch — 2026-12-14

## Executive summary

Tre risultati superano la soglia: **PZD Groovebox v4.3.1**, **DaisyFX v0.8.0/v0.9.0** e **EDES301 EMG + Flex Glove**. I primi due sono repeat entro 30 giorni, ammessi soltanto per delta materiali verificati a livello di tag e sorgenti. EDES301 è la promozione tardiva di un HOLD: non viene presentato come aggiornamento del 14 dicembre; l'evento pubblico resta dell'8 dicembre e il commit finale del 9 dicembre, ma oggi sono diventati direttamente verificabili sorgenti, licenza, build, test e hardware.

Data di esecuzione: **2026-12-14** (Europe/Zurich); cutoff anti-repeat: **2026-11-14**; overlap: **2026-12-12**.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; README, AGENTS, regole, tracker canonici, digest Watch del 13 dicembre e storia Codex/portable verificati sul `main` a `82fef44`.
- **Superfici distinte:** forum Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; release/commit GitHub; Codeberg, GitLab, SourceHut, Altstrument, Hackster e Hackaday.
- **Copertura:** 140 slot Exa in query separate, più confronti tag-to-tag GitHub e lettura diretta di sorgenti, build, licenze, asset e commit; oltre 10 candidati plausibili.
- **Date:** fissate solo su release, commit e pagine primarie; listing, reply recenti e date d'indicizzazione non sono stati trattati come eventi firmware.
- **Stop rule:** dopo i tre qualificati sono state eseguite due corsie indipendenti aggiuntive, host alternativi e forum; nessuna ha prodotto un quarto evento recente sopra soglia.
- **Accesso:** Exa disponibile senza reconnect o rate limit.

## 1. Peteranthony1st/PZD-Daisy-Pod-Groovebox v4.3.1 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v4.3.1](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.3.1), pubblicata il **2026-12-13 07:31:15 UTC**, commit [708c4c4](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/708c4c454053742e019c569c05edeaeabfb29bb6).
- **Delta che autorizza il repeat:** rispetto alla v4.2.0 segnalata il 13 dicembre, il confronto mostra **7 commit**. La v4.3 introduce parser MIDI con running status, Channel Mode, System Common/SysEx e recupero da SysEx interrotto; CC 120/123 silenziano engine e arpeggiatori; snapshot includono reverb e delay globali. La v4.3.1 collega all'editor una tastiera MIDI del computer con velocity, pitch bend, mod wheel e sustain instradati soltanto verso il target scelto.
- **Implementazione e test:** il diff modifica `src/main.cpp`, `usb_device.*`, editor e persistence; aggiunge harness host per audio, file, MIDI, audit e fuzz. La release resta flashabile tramite bootloader QSPI, USB/SD e include `main.bin`, editor, template SD, manuali e STL.
- **Hardware/licenza:** Daisy Pod; PolyForm Noncommercial 1.0.0.
- **Perché vale l'esame:** separa trasporto MIDI, stato performativo e isolamento del target editor in modo utile per controller complessi e recovery da stream incompleti.
- **Adattamento Multi-Delay:** riusare il parser e la coda di eventi per tap/transport, mappare CC 120/123 a kill controllato del feedback e salvare nei preset delay globale, mix e stato transport. Verificare su **Daisy Field** con un port dedicato; il repository non contiene target Field.
- **Caveat:** “active testing”; nessun istogramma indipendente di jitter/late event o stress combinato MIDI+USB audio+SD.

## 2. perspective-amplification/DaisyFX v0.8.0 / v0.9.0 — STRONG_PASS (repeat materiale)

- **Eventi verificati:** [v0.8.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v0.8.0), **2026-12-13 08:48:51 UTC**, e [v0.9.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v0.9.0), **2026-12-13 12:13:02 UTC**; commit principale protocollo 16 [bcf6ec8](https://github.com/perspective-amplification/DaisyFX/commit/bcf6ec801c8e0ec499f7270bc666166a1a8039cd).
- **Delta che autorizza il repeat:** sei commit dopo la v0.7.0. Protocollo v15 aggiunge optimistic concurrency a `PUT_SOUNDS`: ogni pagina porta la versione letta, un conflitto risponde `CHANGED` e non scrive nulla. Protocollo v16 estende la stessa garanzia a `PUT_CONFIGURATION` e inizializza la versione della lista con un valore diverso a ogni boot, impedendo che uno stato pre-restart coincida per errore.
- **Implementazione e test:** i sound incompatibili con la chain sono messi in stato invalid/pass-through invece di essere eseguiti con valori ambigui; modificati protocollo, `soundlist`, `applink`, configurazioni e **185 righe** di test host. La v0.9.0 dichiara host test e build stereo/amp riusciti, più aggiornamento e rifiuto conflitto verificati su pedale stereo. Asset BIN stereo e amp inclusi.
- **Hardware/licenza:** Daisy Seed su DaisyPlatform; GPL-3.0-or-later.
- **Perché vale l'esame:** è un pattern concreto per rendere atomiche e sicure le scritture di preset/configurazioni quando dispositivo e app possono modificare lo stesso stato.
- **Adattamento Multi-Delay:** associare un generation counter a preset, tap e routing; rifiutare upload stale senza toccare QSPI e distinguere restart da semplice modifica. Provare il protocollo su **Daisy Field** come target di test, senza affermare compatibilità.
- **Caveat:** amp compilato ma non provato su hardware; nessuna misura indipendente di callback, memoria o durata di scrittura. Il ramo `main` contiene già lavoro protocollo 17 non incluso nella release v0.9.0.

## 3. Ladraple0paopao/EDES301 — STRONG_PASS (promozione tardiva di HOLD)

- **Evento verificato:** progetto Hackster [EDES301 EMG Effect Pedal](https://www.hackster.io/Ladraple/edes301-emg-effect-pedal-64eb0a), pubblicato il **2026-12-08**; sorgente finale commit [3b143e4](https://github.com/Ladraple0paopao/EDES301/commit/3b143e49bf0ec14ba15d8c2adfe54740e3d85f98) del **2026-12-09 16:43:54 UTC**. È una promozione del HOLD precedente, non un nuovo firmware datato 14 dicembre.
- **Implementazione:** PocketBeagle legge EMG e flex, calibra e gestisce una state machine a 50 Hz; UART testuale con echo collega il controller al Daisy Pod e un timeout di 750 ms forza il bypass. Il Pod esegue 11 effetti a 48 kHz con blocchi da 48 campioni e crossfade di 8 ms al cambio algoritmo.
- **Build/test:** Make/libDaisy, `arm-none-eabi-gcc`, `dfu-util` e `make program-dfu`; servizio systemd e script di bring-up PocketBeagle; simulazione tastiera, unit test della state machine e test ADC/GPIO/I2C/UART. Licenza [BSD-3-Clause](https://github.com/Ladraple0paopao/EDES301/blob/main/project_01/LICENSE).
- **Hardware/elettronica:** Daisy Pod, PocketBeagle, MyoWare 2.0, tre flex sensor, display HT16K33 e partitori per ADC 1,8 V; build fisico e cablaggio documentati.
- **Perché vale l'esame:** offre un confine riusabile fra controller sensoriale non-real-time e firmware audio real-time, con acknowledgement, timeout e fallback locale.
- **Adattamento Multi-Delay:** usare lo stesso contratto UART per un controller gestuale di time/feedback/mix e scene; mantenere smoothing e fail-safe nel target audio. Per Daisy Field serve un port separato e una mappa controlli verificata.
- **Caveat:** nessun BIN di release né misure di rumore, latenza end-to-end o carico CPU. Gli elettrodi collegano il corpo alla massa audio: la documentazione prescrive alimentazione a batteria o isolatore USB; non è un dettaglio opzionale.

## HOLD / rejected

- **DaisyFX protocollo 17 non rilasciato:** commit successivi alla v0.9.0 aggiungono righe UI scorrevoli e regole di compatibilità, ma senza release/asset e validazione equivalente; mantenuto come recheck, non anticipato.
- **deemonoise/D-TRK:** ultimo delta resta un aggiustamento di editing envelope/UI, sotto soglia.
- **ACID-LOOP Teensy 3.2:** release recente ma target fuori priorità Teensy 4.x, nessuna licenza esplicita e valore di riuso inferiore.
- **Codeberg/SourceHut/GitLab:** LOOM, MicroDexed-touch, TeensyMIDIAudio e altri risultati erano precedenti all'overlap o privi di un nuovo evento datato.
- **Forum Daisy/PJRC:** risultati correnti erano supporto, listing o thread storici senza nuovo artifact verificato.

## Analysed resources

Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; GitHub release/commit search; Codeberg; GitLab; SourceHut; Altstrument; Hackster; Hackaday; PZD Groovebox; DaisyFX; EDES301; D-TRK; ACID-LOOP; DaisySP_Teensy; LOOM; MicroDexed-touch; TeensyMIDIAudio; current forum audio threads.

## Tracker updates

- `data/published-repo-log.csv`: PZD e DaisyFX aggiornati come repeat materiali; EDES301 aggiunto come promozione tardiva verificata.
- `data/selected-projects.csv`: invariato; nessuna nuova eccezione necessaria.
- `data/common-anti-repeat-index.csv`: tre righe daily rigenerate dalle fonti canoniche, bloccate fino al **2027-01-13** salvo delta materiale.
- `data/prompt-evolution-state.yaml`: scan, overlap/cutoff, selezioni, recheck e regola HOLD aggiornati.

## Prompt improvement for next run

- **Migliorato:** confronto esplicito del delta anche quando due release arrivano a poche ore dal digest precedente; promozione tardiva distinta da un nuovo evento.
- **Debole:** PZD e DaisyFX non pubblicano misure indipendenti di timing/memoria; EDES301 non offre BIN o misure audio.
- **Regola proposta:** un HOLD può essere promosso senza nuovo evento soltanto quando diventano direttamente verificabili repository canonico, licenza, build e hardware; conservare sempre la data originale e marcare la promozione come tardiva.
- **Recheck:** PZD, DaisyFX ed EDES301 bloccati fino al 2027-01-13 salvo un delta materiale esplicitamente documentato.
- **Field:** Daisy Field resta target di riferimento per l'adattamento; nessuno dei tre contiene una build Field verificata.
