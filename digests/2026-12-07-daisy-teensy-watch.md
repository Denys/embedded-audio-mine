# Daisy / Teensy Watch — 2026-12-07

## Executive summary

Tre aggiornamenti superano la soglia. **8-track-looper** è un nuovo firmware nativo per Daisy Field con build, test host e misure sul dispositivo; **bad_tape v2.2.0** aggiunge un terzo target hardware realmente flashabile, PedalPCB Terrarium, con asset e checksum; **Rodeo** rientra di nuovo entro 30 giorni perché il commit 877a830 aggiunge profilazione per sezione e riduce due costi strutturali del callback, un delta materiale rispetto al commit pubblicato ieri. Le ricerche Teensy non hanno prodotto un ulteriore evento post-scan: LILLA v7.7.1 e TŒRN erano già coperti o precedenti alla finestra.

Data di esecuzione: **2026-12-07** (Europe/Zurich); cutoff anti-repeat: **2026-11-07**; overlap dalla scansione precedente: **2026-12-06**.

## Previous questionnaire feedback applied

None recorded. Nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; regole, tracker canonici, digest recenti e storia Codex-weekly controllati sul `main` a `3868d40`.
- **Copertura distinta:** Electro-Smith Daisy forum Projects/Examples; PJRC/Teensy Audio Projects; release e commit GitHub; Codeberg, Altstrument, Hackaday e pagine alternative/aggregatori emersi.
- **Ampiezza:** 160 slot Exa esaminati in batch indipendenti, 67 commit recenti in 38 repository e almeno 12 candidati plausibili verificati.
- **Data degli eventi:** fissata su release, commit e pagine primarie; reply, listing e date di indicizzazione sono rimasti discovery-only.
- **Stop rule:** il batch finale mirato non ha aggiunto un quarto candidato con insieme novità, licenza, artefatto, build e prova tecnica.
- **Accesso:** Exa disponibile senza reconnect o rate limit.

## 1. andorthehood/8-track-looper — STRONG_PASS

- **Evento verificato:** commit iniziale [`093cdf7`](https://github.com/andorthehood/8-track-looper/commit/093cdf7cf8eec8a170465ecc8b1841ceeb58b3e0) del **2026-12-06 21:54:08 +01:00**. Repository MIT creato nello stesso giorno.
- **Cosa cambia:** offre otto tracce mono allineate, overwrite/overdub, durata 1–30 s, gate capture, playhead LED e stato OLED. Non è un mock-up: la documentazione registra build pulita, 25/25 gruppi host con ASan/UBSan e due immagini provate su Daisy Field.
- **Implementazione:** C++14/libDaisy v9.0.0 fissata al commit `08087203`; audio 48 kHz, blocchi da 48 frame/1 ms. Il massimo da 30 s occupa 46.080.000 byte, **68,66%** dei 64 MiB SDRAM. Una frontiera di inizializzazione sequenziale evita il clear lungo nel callback.
- **Hardware/elettronica:** il mapping usa direttamente enum e periferiche Daisy Field: otto potenziometri per volume, 16 tasti per selezione e modalità, gate, switch, LED e OLED. Nell'immagine stress, 51.843 callback hanno mostrato massimo **133,16 µs (13,316%)** e zero deadline violation; l'immagine normale ha raggiunto **111,2 µs (11,12%)**. SHA-256 firmware dichiarato: `eb8163370e6a66bead8bbc20f6e010a85b5b721fd5ad0d4532e8f59ad3d7dfae`.
- **Perché vale l'esame:** è un raro riferimento Field-specific con budget SDRAM esplicito, controlli completi, test host sanitizzati e timing callback misurato sul target.
- **Adattamento al Custom Pedals Multi-Delay:** usare la struttura a tracce allineate come banco di delay paralleli e riusare la frontiera di inizializzazione per cambiare tempo massimo senza azzerare decine di MiB in audio. Sul **Daisy Field** la compatibilità è dimostrata da sorgente, mapping, build e test; resta da rifare l'audizione con la topologia Multi-Delay e misurare transitori e feedback.
- **Caveat:** underrun DMA/SAI non strumentati separatamente; polarità, normalizzazione ingressi, qualità/latency audio e soak prolungato non sono completi; punch arbitrari possono cliccare.
- **Fonti primarie:** [repository](https://github.com/andorthehood/8-track-looper), [commit](https://github.com/andorthehood/8-track-looper/commit/093cdf7cf8eec8a170465ecc8b1841ceeb58b3e0), [validazione](https://github.com/andorthehood/8-track-looper/blob/093cdf7cf8eec8a170465ecc8b1841ceeb58b3e0/docs/validation.md), [mapping Field](https://github.com/andorthehood/8-track-looper/blob/093cdf7cf8eec8a170465ecc8b1841ceeb58b3e0/src/field_mapping.h), [licenza](https://github.com/andorthehood/8-track-looper/blob/093cdf7cf8eec8a170465ecc8b1841ceeb58b3e0/LICENSE).

## 2. jimbattin/bad_tape v2.2.0 — STRONG_PASS

- **Evento verificato:** release [`v2.2.0`](https://github.com/jimbattin/bad_tape/releases/tag/v2.2.0) pubblicata il **2026-12-06 20:18:36 UTC**, commit [`e99b2a6`](https://github.com/jimbattin/bad_tape/commit/e99b2a6ae7097297cba5eabaf6a61369ce2b8b34) del 2026-12-06 20:17:37 UTC.
- **Cosa cambia:** aggiunge `BOARD=terrarium` per PedalPCB Terrarium, uscita mono e quattro switch on/on, board ID 3, controlli/editor dedicati, documentazione e test. La release ora costruisce HotHouse, BurningBungalow e Terrarium.
- **Implementazione:** firmware MIT con delay digitale/tape/BBD, reverse, ducking, sound-on-sound 10–120 s, riverberi hall/plate/canyon e gated, EQ a cinque bande, USB MIDI ed editor browser. Build: submodule libDaisy, `make -C daisy BOARD=terrarium -j`, `make test`; `make release` produce i tre binari, editor e SHA256SUMS.
- **Hardware/elettronica:** `board.h` deriva pin e periferiche Terrarium dal supporto libDaisy/PedalPCB; il path è mono. Asset Terrarium: `bad_tape_terrarium.bin`, 234.552 byte, SHA-256 `b9a348…7d5e2`. Il commit documenta il controllo della polarità switch sul build `5b83f90`.
- **Perché vale l'esame:** mostra come mantenere un unico core DSP e una UI/editor comune sopra tre pedal platform, con manifest di release verificabile.
- **Adattamento al Custom Pedals Multi-Delay:** separare una `board.h` per il proprio carrier, riusare la matrice board-ID/editor e portare prima delay, ducking e sound-on-sound. Il **Daisy Field** va usato come harness di prova solo dopo aver creato mapping, target di build e test dedicati: questa release non dimostra Field compatibility.
- **Caveat:** la prova hardware è dell'autore e non include misure indipendenti di callback, latenza, rumore o THD; il target Terrarium è mono.
- **Fonti primarie:** [repository](https://github.com/jimbattin/bad_tape), [release v2.2.0](https://github.com/jimbattin/bad_tape/releases/tag/v2.2.0), [commit](https://github.com/jimbattin/bad_tape/commit/e99b2a6ae7097297cba5eabaf6a61369ce2b8b34), [build](https://github.com/jimbattin/bad_tape/blob/v2.2.0/README.md), [board mapping](https://github.com/jimbattin/bad_tape/blob/v2.2.0/daisy/src/board.h), [licenza](https://github.com/jimbattin/bad_tape/blob/v2.2.0/LICENSE).

## 3. dotrodeo/rodeo — PASS (repeat materiale)

- **Evento verificato:** commit [`877a830`](https://github.com/dotrodeo/rodeo/commit/877a830fa75292966b88c9df916b186d4b6eb332) del **2026-12-06 22:02:08 UTC**.
- **Delta materiale entro 30 giorni:** rispetto al commit 9638604 pubblicato ieri, aggiunge profilazione per ogni sezione del callback, aggregazione a un secondo, comando seriale `s`, protocollo 28 e `tools/cpu_profile.py` con ALSA raw MIDI. Non è attività generica: rende misurabili USB input, sequencer, synth/FX di ogni traccia, mix, send FX e output.
- **Implementazione:** porta l'MCU da 400 a 480 MHz; quando il delay è disattivato elimina due scritture SDRAM per sample/traccia e al rientro legge silenzio finché il buffer è valido; sposta due `powf` per voce dal sample al blocco. Le misure autore restano circa 64% senza FX e 85% con quattro chorus, ma il profilo host indica che il costo FX in istruzioni è piccolo, puntando a SDRAM/memoria come collo di bottiglia.
- **Hardware/elettronica:** nessuna nuova revisione; restano Rodeo Rev B, 4×4 audio/USB, doppio codec, SD e satellite, hardware CERN-OHL-W-2.0.
- **Perché vale l'esame:** fornisce lo strumento mancante per separare costo aritmetico, traffico SDRAM e sottosistemi del callback prima di scegliere cosa degradare.
- **Adattamento al Custom Pedals Multi-Delay:** inserire timer per ogni linea/tap, mix e modulazione; correlare costo sezione con accessi SDRAM e usare i risultati per bypassare scritture quando una linea è inattiva. Sul **Daisy Field** è un piano di adattamento, non compatibilità: servono port, build e misure sul Field.
- **Caveat:** misure hardware fornite dall'autore; nessuna replica indipendente; licenza MIT root ancora non nomina Demo/Phone; ADC CS4272 noto difettoso; nessun target Field.
- **Fonti primarie:** [commit 877a830](https://github.com/dotrodeo/rodeo/commit/877a830fa75292966b88c9df916b186d4b6eb332), [repository](https://github.com/dotrodeo/rodeo), [profiler](https://github.com/dotrodeo/rodeo/blob/877a830fa75292966b88c9df916b186d4b6eb332/instruments/rodeo-groovebox/tools/cpu_profile.py), [firmware](https://github.com/dotrodeo/rodeo/tree/877a830fa75292966b88c9df916b186d4b6eb332/instruments/rodeo-groovebox/firmware), [hardware](https://github.com/dotrodeo/rodeo/tree/877a830fa75292966b88c9df916b186d4b6eb332/hardware).

## HOLD / watchlist

- **dlaunyc/RedPedals:** commit 4af5ad aggiunge tre effetti, quattro slot QSPI e build/DFU, ma il repository non ha una licenza esplicita; HOLD.
- **JaysonDirkz/DaisyMultichannel:** commit f8139b2 aggiunge politiche di overrun e test su 24 ladder, ma la catena resta senza licenza; HOLD.
- **JaysonDirkz/DaisyVizz:** editor e grafo DSP restano tecnicamente forti, ma senza licenza; HOLD.
- **liamjames/Pollen:** progetto nuovo ma PolyForm Noncommercial e senza immagine firmware; HOLD.
- **Teensy:** LILLA v7.7.1 era già pubblicato e bloccato fino al 2027-01-02; TŒRN ha ultimo evento 2026-12-05, prima dell'overlap; nessun evento 6–7 dicembre qualificante.
- **Forum Daisy/PJRC:** listing e reply recenti senza un nuovo release/commit/asset primario; esclusi come non-eventi.

## Analysed resources

Forum Electro-Smith Projects/Examples; PJRC Audio Projects; GitHub release/commit search; Altstrument recent; Hackaday synthesizer projects; MatrixSynth New DIY; 8-track-looper; bad_tape; Rodeo; RedPedals; DaisyMultichannel; DaisyVizz; Pollen; LILLA; TŒRN; Seed3 maintenance repositories; Codeberg e host alternativi emersi.

## Tracker updates

- `data/published-repo-log.csv`: 8-track-looper e bad_tape aggiunti; Rodeo aggiornato per il repeat materiale; blocco fino al **2027-01-06**.
- `data/selected-projects.csv`: 8-track-looper aggiunto come reference eccezionale Field-specific.
- `data/common-anti-repeat-index.csv`: riallineato alle fonti canoniche.
- `data/hidden-gems-source-registry.csv`: quattro superfici dinamiche revalidate, MatrixSynth aggiunto e pagine progetto aggiornate.
- `data/prompt-evolution-state.yaml`: scan, cutoff/overlap, selezioni, HOLD e debito aggiornati.

## Prompt improvement for next run

- **Migliorato:** la ricerca ha separato le tre superfici dinamiche dai relativi artefatti primari e ha verificato un vero target Field con timing, non per descrizione.
- **Debole:** tutte le misure hardware selezionate restano dell'autore; mancano repliche indipendenti e, per il looper, contatori DMA/SAI e soak lungo.
- **Lanes rumorose/sottoutilizzate:** il forum PJRC ha prodotto molte date relative ma nessun evento canonico; Codeberg/SourceHut e blog personali hanno dato pochi candidati post-overlap.
- **Regola proposta:** per repeat ravvicinati, richiedere un diff che aggiunga osservabilità per sezione oppure elimini un costo strutturale del callback, con un adattamento concreto; clock bump o profiling generico da soli restano sotto soglia.
- **Recheck:** 8-track-looper, bad_tape e Rodeo bloccati fino al 2027-01-06 salvo i delta espliciti; RedPedals, DaisyVizz, DaisyMultichannel e Pollen restano HOLD.
- **Delta prompt compatto:** sui target Field registrare separatamente durata callback, underrun DMA/SAI, stabilità I/O, transitori udibili e soak; sulle release multi-board verificare asset, hash, mapping e prova fisica per ogni target.


## Tuning questionnaire

Formato facoltativo: `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/storage/recovery.
3. **Repeat:** A accetta profiling strutturale; B solo release taggata; C solo prova indipendente; D escludi entro 30 giorni.
4. **Field:** A timing autore sufficiente; B richiedi DMA/SAI; C richiedi soak; D richiedi tutte.
5. **Licenza assente:** A HOLD; B REF_PASS; C accetta solo analisi; D escludi dalla watchlist.
6. **Multi-board:** A priorità alta; B solo con asset; C solo con hardware test; D neutra.
7. **Profondità:** A invariata; B più timing/memoria; C più elettronica; D più test di recovery.
