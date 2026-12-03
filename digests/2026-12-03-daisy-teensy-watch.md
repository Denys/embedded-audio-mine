# Daisy / Teensy Watch — 2026-12-03

## Esito

Un aggiornamento supera la soglia di pubblicazione. Data di esecuzione: **2026-12-03** (Europe/Zurich); cutoff anti-repeat: **2026-11-03**; overlap dalla scansione precedente: **2026-12-02**.

## 1. SandroGrassia/Lilla_Audio_Sampler v7.7.1 — PASS

- **Evento verificato:** la release [v7.7.1](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.7.1) è stata pubblicata il **2026-12-02 23:08:50 UTC**, cioè il **2026-12-03 00:08:50 CET**; merge commit [`33ca5a0`](https://github.com/SandroGrassia/Lilla_Audio_Sampler/commit/33ca5a069b0b68f2641cb6fc3417a50df6e227b1). Il [confronto con v7.4.3](https://github.com/SandroGrassia/Lilla_Audio_Sampler/compare/0945c51a76d522513f84814d5678a043591864bf...33ca5a069b0b68f2641cb6fc3417a50df6e227b1) contiene 27 commit. È un repeat materiale rispetto alla v7.4.3 pubblicata il 2026-11-29.
- **Cosa cambia:** v7.5.0 completa la cancellazione delle tracce MIDI Loop e separa il tempo di playback dai dati salvati. v7.6.0, nel commit [`c6551a9`](https://github.com/SandroGrassia/Lilla_Audio_Sampler/commit/c6551a90af0736875058458e79a791eae20a1004), usa direttamente le sorgenti SD persistenti in Sound Edit e rifinisce pitch, controlli loop e layout. v7.7.0, commit [`4c355d3`](https://github.com/SandroGrassia/Lilla_Audio_Sampler/commit/4c355d38de81bc331a7e728a6180dc9770fdab6d), aggiunge il primo avvio automatico: inizializza FRAM nuove con valori di fabbrica e fa scegliere la memoria di registrazione. v7.7.1, commit [`1f8800f`](https://github.com/SandroGrassia/Lilla_Audio_Sampler/commit/1f8800fd7512e24fdd6b897fa92ee71a16b0d629), propaga e distingue gli errori di cancellazione/salvataggio patch, pulizia suoni, delay e navigazione.
- **Implementazione e test:** firmware C++/PlatformIO per `teensy41`, con piattaforma/framework/toolchain fissati a 5.1.0 / 1.162.0 / GCC 15.2.1. La release contiene `Lilla_v7_7_1.hex`, guide Markdown/PDF e sorgente. Il runner host locale ha ottenuto **68 test superati su 74**: quattro fallimenti derivano da diagnostiche GCC elevate a errore nel harness e due da dipendenze PlatformIO non presenti (`MIDI.h`, `dr_mp3.h`). Il firmware completo non è stato ricompilato in questa esecuzione perché `pio` non è disponibile.
- **Hardware/elettronica:** nessuna nuova revisione. Il progetto resta basato su Teensy 4.1 a 600 MHz, Teensy Audio Adaptor Rev D, flash SPI 64 MB, PSRAM 32 MB, FRAM 128 KB e display ILI9341. Licenza **GPL-3.0-only**.
- **Perché vale l'esame:** il delta sposta il valore di riuso dal solo DSP del loop scorrevole alla robustezza dello stato: identità persistente delle sorgenti SD, provisioning della FRAM al primo avvio e fallimenti di storage visibili invece di operazioni fire-and-forget.
- **Adattamento al Custom Pedals Multi-Delay:** usare risultati tipizzati per salvataggio/cancellazione di preset e configurazioni delay; inizializzare e versionare lo storage al boot; mantenere l'identità delle risorse audio indipendente dalla schermata di editing. Per il **Daisy Field** è soltanto un piano di prova: serve un backend libDaisy per QSPI/SD/SDRAM, fault injection host e poi misura di callback, late block e recupero dopo power-cycle sul Field reale. Il repository non contiene target, build o prova Field.
- **Caveat:** 68/74 regressioni host, nessuna build locale completa, nessuna verifica hardware/ascolto/tempo reale o power-cycle indipendente, nessuna nuova PCB e nessuna compatibilità Field dimostrata. La GPL-3.0-only richiede attenzione nell'integrazione firmware.
- **Fonti primarie:** [repository](https://github.com/SandroGrassia/Lilla_Audio_Sampler), [release v7.7.1](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.7.1), [release notes](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/33ca5a069b0b68f2641cb6fc3417a50df6e227b1/docs/release-notes-7.7.1.md), [PlatformIO](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/33ca5a069b0b68f2641cb6fc3417a50df6e227b1/platformio.ini), [licenza](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/33ca5a069b0b68f2641cb6fc3417a50df6e227b1/LICENSE).

## Controlli anti-repeat e provenienza

LILLA era bloccato fino al 2026-12-29 dopo v7.4.3. L'override è ammesso perché v7.5.0–v7.7.1 introducono un nuovo asset firmware e cambiano architettura di persistenza, provisioning FRAM e gestione degli errori di storage; non sono polish README o attività generica. La nuova finestra termina il **2027-01-02**, salvo ulteriore delta materiale verificato.

Esclusi: `Soundpauli/toern` (commit del 2 dicembre limitati a explorer web, animazioni, enclosure e incisioni); articolo Budget Synth (ESP32-S3, non Daisy/Teensy e riuso diretto insufficiente); progetto Teensy 64-channel (pagina recente nell'indice ma ultimo aggiornamento sostanziale di circa un anno fa); thread Daisy/PJRC recenti di supporto senza nuovo artefatto; nessun foundation update libDaisy, DaisySP o Teensy Audio Library nella finestra.

## Discovery audit

- **Profilo:** `daily_broad`; 2026-12-03 locale, overlap dal 2026-12-02, cutoff 2026-11-03.
- **Copertura:** 260 slot Exa su 26 query, oltre a confronti release/commit GitHub. Angoli distinti: Daisy Projects/Examples, PJRC Audio Projects e thread correlati, GitHub release/commit/hardware, Codeberg/GitLab, pagine autore/progetto, foundation e fonti riusabili. Più della metà degli slot era non-GitHub; almeno sette domini, quattro classi di fonte e 14 candidati plausibili sono stati esaminati.
- **Verifica primaria:** la data è fissata alla release e ai commit, non alla data dell'indice o a una reply. Per LILLA sono stati controllati diff, sorgente/build, asset, licenza, hardware e regressioni.
- **Stop rule:** due batch indipendenti finali non hanno prodotto un secondo candidato che superasse data, materialità, build/licenza e riuso.
- **Accesso:** Exa disponibile senza reconnect o rate limit; nessun blocco determinante.
- **Debito:** riesaminare TŒRN solo con firmware/DSP o hardware validato, e i thread forum solo dopo un artefatto primario verificabile.

## Aggiornamenti tracker

- `data/published-repo-log.csv`: riga LILLA aggiornata a v7.7.1, eleggibile dopo 2027-01-02.
- `data/common-anti-repeat-index.csv`: indice riallineato alla fonte canonica.
- `data/hidden-gems-source-registry.csv`: fonte revalidata con test e caveat correnti.
- `data/prompt-evolution-state.yaml`: stato scan, overlap/cutoff, selezione e recheck aggiornati.
- `data/selected-projects.csv`: invariato; il repeat non crea una nuova reference eccezionale.

## Previous questionnaire feedback applied

Nessuna risposta esplicita disponibile; non è stata inferita alcuna preferenza dal silenzio.

## Prompt improvement for next run

1. Il confronto dal commit già pubblicato ha isolato il delta materiale dal rumore di release ravvicinate.
2. Conservare il gate che richiede asset o architettura nuova per un override entro 30 giorni.
3. Per storage e boot, aggiungere fault injection e power-cycle come prova preferita, non solo test di unità.
4. La lane PJRC resta rumorosa quando una reply recente riporta in alto thread storici; verificare sempre il timestamp dell'artefatto.
5. Non ripetere LILLA prima del 2027-01-02 senza nuovo DSP/storage/hardware, misura indipendente o target Field dimostrato.

## Tuning questionnaire

Rispondere, se utile, nel formato `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/storage/recovery.
3. **Repeat:** A accetta architettura storage; B solo release taggata; C solo prova hardware; D escludi entro 30 giorni.
4. **Test parziali:** A PASS con caveat; B REF_PASS; C richiedi 100%; D richiedi build firmware.
5. **Daisy Field:** A piano di porting senza compatibilità; B citare solo con build; C prova fisica obbligatoria; D usare Seed/Pod come riferimento.
6. **Profondità:** A invariata; B più memoria/timing; C più build/flash; D più sintetica.
7. **Lane:** A host alternativi; B forum; C hardware/EDA; D GitHub release/commit.
