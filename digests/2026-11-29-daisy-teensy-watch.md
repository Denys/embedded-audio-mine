# Daisy / Teensy Watch — 2026-11-29

## Esito

Una sola novità supera la soglia di pubblicazione. Data di esecuzione: **2026-11-29** (Europe/Zurich); cutoff anti-repeat: **2026-10-30**; overlap dalla scansione riuscita precedente: **2026-11-27**.

## 1. SandroGrassia/Lilla_Audio_Sampler — PASS

- **Evento verificato:** release [v7.4.3](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.4.3), pubblicata il **2026-11-29 01:03:57 UTC**, commit [`0945c51`](https://github.com/SandroGrassia/Lilla_Audio_Sampler/commit/0945c51a76d522513f84814d5678a043591864bf). È un repeat materiale rispetto alla v7.3.1 pubblicata il 2026-11-20.
- **Cosa cambia:** la serie 7.4.x aggiunge `SLIDE` ai loop forward e reverse. La finestra mantiene la lunghezza e avanza nel file con passo firmato; il passo è compensato per tuning, pitch bend e vibrato e accumula le frazioni. Impostare SLIDE a zero congela la posizione raggiunta; cambiare segno la inverte senza riavviare la nota. Le edit live di From/To, Slice e NoClick preservano posizione e transizione quando i nuovi limiti lo consentono.
- **Implementazione:** `PlayerLoopSlide` usa posizioni fisse con 24 bit frazionari e limiti di sorgente; `Harvest_slide_samples()` ricostruisce il basket condiviso e usa un buffer temporaneo di 32 campioni per il secondo endpoint, senza buffer audio persistente per voce. I junction già preparati restano validi durante cambi di passo/pitch; la persistenza riusa due byte riservati del record Sound, quindi i preset precedenti con zero restano stazionari.
- **UI/MIDI e build:** v7.4.1 aggiunge MIDI learn/CC per il volume globale con persistenza FRAM; v7.4.2 rende più rapidi editing e navigazione; v7.4.3 corregge la chiave `platform_packages` e ricostruisce l’HEX con Teensy framework/tools **1.62** e GCC **15.2.1**. La release include `Lilla_v7_4_3.hex` (2,0 MB), guida Markdown e PDF.
- **Verifica:** la v7.4.0 ha superato build PlatformIO `teensy41` e **67 regressioni host** su forward/reverse, segno, pitch frazionario, limiti, crossfade, edit live, persistenza, cache e read-budget. La v7.4.3 compila con 26.496 byte RAM1 liberi per variabili locali e 155.456 byte RAM2 liberi per malloc/new.
- **Perché vale l’esame:** è un esempio raro e ben documentato di lettore embedded che sposta finestre di loop senza reset, conserva la continuità durante l’editing e separa traiettoria, read-budget e memoria audio. Il nuovo asset elimina inoltre l’ambiguità del binario 7.4.2, compilato involontariamente con toolchain precedente.
- **Hardware/elettronica:** Teensy 4.1 a 600 MHz, Audio Adaptor Rev D, 64 MB SPI Flash, 32 MB PSRAM, 128 KB FRAM, display ILI9341; aggiornamento tramite Teensy Loader. Nessuna revisione hardware nella 7.4.x.
- **Adattamento al Custom Pedals Multi-Delay:** riusare la traiettoria source-domain e il crossfade fra endpoint per una modalità “sliding delay window”: passo compensato, freeze alla posizione corrente, inversione e resize senza click. Per il **Daisy Field** questo è solo un piano di porting: isolare la logica dal backend Teensy, implementare un target libDaisy/SDRAM, aggiungere test host equivalenti e misurare callback, late block e memoria sul Field reale. Il progetto non contiene build o prova Field.
- **Caveat:** le note distinguono esplicitamente build/test host da ascolto, timing worst-case e prova hardware, che restano mancanti; SLIDE non si applica al Live Sampler circolare e può forzare fallback Flash con limite di pitch inferiore; il linker segnala ancora un segmento LOAD RWX; GPL-3.0-only con dipendenze terze da rispettare.
- **Fonti primarie:** [repository](https://github.com/SandroGrassia/Lilla_Audio_Sampler), [v7.4.3](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.4.3), [v7.4.0](https://github.com/SandroGrassia/Lilla_Audio_Sampler/releases/tag/v7.4.0), [note tecniche 7.4.0](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/0945c51a76d522513f84814d5678a043591864bf/docs/release-notes-7.4.0.md), [note 7.4.3](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/0945c51a76d522513f84814d5678a043591864bf/docs/release-notes-7.4.3.md), [PlatformIO](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/0945c51a76d522513f84814d5678a043591864bf/platformio.ini), [licenza](https://github.com/SandroGrassia/Lilla_Audio_Sampler/blob/0945c51a76d522513f84814d5678a043591864bf/LICENSE).

## Controlli anti-repeat e provenienza

LILLA era stato pubblicato il 2026-11-20 per la v7.3.1 e restava bloccato fino al 2026-12-20 salvo nuovo DSP/storage o misura hardware. Il repeat è ammesso perché v7.4.0 aggiunge un nuovo motore di finestre scorrevoli, v7.4.1-v7.4.2 estendono controllo e UI, e v7.4.3 pubblica un nuovo firmware asset con toolchain corretta. Il nuovo blocco termina il **2026-12-29**.

Esclusi: `dylangmiles/daisy-tone-trixter` (SDMMC 4-bit misurato a circa 6 MB/s e cold-boot corretto, ma nessuna licenza di progetto); `jpwarwick92-maker/Synth` (nuove wavetable DRAW e wave-shaping, ma nessuna licenza e target Teensy solo compile-checked); Eurorack Proto Module (KiCad/FreeCAD/BOM presenti, ma carrier generico CC BY-NC-SA e prima PCB non ancora fabbricata); GhettoRack (licenza assente e blocker runtime); attività PJRC recente senza nuovo artefatto audio qualificante.

## Discovery audit

- **Profilo:** `daily_broad`; 2026-11-29 locale, overlap dal 2026-11-27, cutoff 2026-10-30.
- **Copertura:** 200 slot Exa su 18 query distinte, oltre a ricerche commit e recheck GitHub. Angoli separati: Daisy Projects/Examples, PJRC Audio Projects, GitHub release/commit, Codeberg/GitLab/SourceHut, pagine personali, hardware/EDA, delay/looper e foundation.
- **Domini e classi:** `community.daisy.audio`, `forum.pjrc.com`, `github.com`, `wchrapcynski.com`, `lillasampler.it`, `codeberg.org`, GitLab/SourceHut e pagine progetto; forum, repository/release, pagina personale/build log, hardware/EDA e documentazione primaria.
- **Pool candidati:** 14 lead seri dopo deduplica: LILLA, Eurorack Proto Module, GhettoRack, Cineol-X, daisy-tone-trixter, jpwarwick92-maker/Synth, Hamnix Micro, TONE3000, DaisyPodUsbAudio, PZD, Sonido, BroTracker, mixtee e vybes.
- **Registro fonti:** aggiornata la riga LILLA; aggiunta la pagina personale del nuovo Eurorack Proto Module come sorgente riusabile, mantenendo il progetto in HOLD.
- **Stop rule:** dopo LILLA sono state completate lane indipendenti Daisy forum, PJRC, GitHub e host alternativi. Due batch finali non hanno prodotto un secondo candidato che superasse insieme data evento, artefatto, build, licenza e valore di riuso.
- **Accesso:** Exa disponibile, senza reconnect o rate limit. Nessuna pagina bloccata determinante.
- **Debito:** cercare licenze esplicite per daisy-tone-trixter e jpwarwick92-maker/Synth; riesaminare il proto panel solo dopo fabbricazione; non ripetere LILLA prima del 2026-12-29 salvo ulteriore release DSP/storage, target hardware o misura realtime indipendente.

## Aggiornamenti tracker

- `data/published-repo-log.csv`: LILLA aggiornato a v7.4.3, ultima pubblicazione 2026-11-29, eleggibile dopo 2026-12-29.
- `data/common-anti-repeat-index.csv`: riga daily LILLA rigenerata dalla fonte canonica.
- `data/hidden-gems-source-registry.csv`: LILLA revalidato e aggiunta la pagina personale Eurorack Proto Module.
- `data/prompt-evolution-state.yaml`: stato scan, overlap/cutoff, selezione e recheck aggiornati.
- `data/selected-projects.csv`: invariato; nessuna nuova reference eccezionale separata dalla pubblicazione.

## Previous questionnaire feedback applied

Nessuna risposta esplicita disponibile; non è stata inferita alcuna preferenza dal silenzio.

## Prompt improvement for next run

1. **Miglioramento:** il confronto è stato fatto dalla versione già pubblicata, non solo dall’ultimo tag, rendendo esplicito il delta 7.3.1→7.4.3.
2. **Debolezza:** mancano prova acustica, timing worst-case e validazione hardware della nuova traiettoria.
3. **Lane rumorose:** PJRC ha restituito soprattutto thread/supporto; le query globali GitHub producono molti falsi positivi sul termine “Daisy”.
4. **Regole:** nessuna regola permanente nuova. Conservare il gate: un repeat può usare una release cumulativa solo se il delta dalla versione già pubblicata è verificato e materiale.
5. **Recheck:** LILLA fino al 2026-12-29; daisy-tone-trixter e Synth restano HOLD per licenza; proto panel fino a prova fisica.
6. **Delta compatto:** confrontare tag/commit contro l’ultima versione pubblicata, verificare asset e toolchain, poi cercare misure hardware prima di STRONG_PASS.

## Tuning questionnaire

Rispondere, se utile, nel formato `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/recovery.
3. **Repeat cumulativi:** A accetta con delta completo; B solo ultimo tag; C solo prova hardware; D escludi entro 30 giorni.
4. **Test host senza ascolto:** A PASS con caveat; B REF_PASS; C HOLD; D richiedi misura realtime.
5. **Daisy Field:** A piano di porting senza compatibilità; B citare solo con build; C prova fisica obbligatoria; D usare Seed/Pod come riferimento.
6. **Profondità:** A invariata; B più memoria/timing; C più build/flash; D più sintetica.
7. **Lane:** A host alternativi; B forum; C pagine personali; D GitHub release/commit.
