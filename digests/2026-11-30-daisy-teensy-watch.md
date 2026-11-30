# Daisy / Teensy Watch — 2026-11-30

## Esito

Due aggiornamenti superano la soglia di pubblicazione. Data di esecuzione: **2026-11-30** (Europe/Zurich); cutoff anti-repeat: **2026-10-31**; overlap dalla scansione riuscita precedente: **2026-11-29**.

## 1. dotrodeo/rodeo — PASS

- **Evento verificato:** i commit [`1b1fba4`](https://github.com/dotrodeo/rodeo/commit/1b1fba438bce586bdbfa9c7c457f5137279026ac) e [`f6322ef`](https://github.com/dotrodeo/rodeo/commit/f6322efa7cdb3849062a34e364d5c57e5d36a5f8), entrambi del **2026-11-29**, correggono il motore Rodeo Demo e aggiungono una regressione host sul vero DaisySP. La stessa giornata aggiunge Rodeo Phone in [`7e5ed95`](https://github.com/dotrodeo/rodeo/commit/7e5ed95532b29ec20200b1680b17ddb14d3b73f7), il flash unificato e il recovery USB in [`b4cb23d`](https://github.com/dotrodeo/rodeo/commit/b4cb23db9a96944316f5ca3f33d8c184ae0da5c4), poi segnato come provato su scheda in [`80db50a`](https://github.com/dotrodeo/rodeo/commit/80db50a). È un repeat materiale rispetto al commit `555fb5f` pubblicato il 2026-11-06.
- **Cosa cambia:** `Svf::SetDrive(0.5)` elimina i NaN osservati con cutoff, risonanza e inviluppo elevati; il ladder ora compensa il livello del drive entro circa 1 dB invece di guadagnare circa 10 dB; il mono non eredita più l'headroom pensato per otto voci. Il nuovo test rende una parte densa attraverso `synth.cpp` e DaisySP e controlla **432 configurazioni** di stabilità, headroom e livello; la versione pre-fix fallisce sei controlli, quella corrente li supera.
- **Audio I/O e recovery:** Rodeo Phone realizza una periferica UAC1 2×2 a 48 kHz/24 bit per usare un iPhone come unità effetti, con dry/wet, uscite 3/4 dry, MIDI TRS/USB e arpeggiatore con clock MIDI. `make flash` unifica build, DFU e riavvio; `UsbTask()` tenta la riconnessione dopo cinque secondi senza configurazione, e il commit successivo documenta il risveglio dopo sleep/wake su scheda reale.
- **Hardware/elettronica:** l'attuale Rev B fornisce KiCad/JLC, doppio codec 4-in/4-out, USB-C, SD e catena satelliti. Il bring-up primario registra 24.600 scansioni della catena in due minuti senza errori, SD a 388 KB/s in scrittura e 1,24 MB/s in lettura, e UAC1 4×4 funzionante su macOS; resta un difetto noto di accoppiamento fra DAC e ADC del CS4272 e il 24 bit non parte dietro un hub USB 2.0. Queste misure correggono il caveat obsoleto del precedente tracker, ma non sono tutte nuove rispetto al commit già pubblicato.
- **Build e licenza:** SDK e strumenti includono build/flash da Make, DFU, test host e firmware di riferimento. Il file root assegna MIT al software, **CERN-OHL-W-2.0** all'hardware e CC BY-SA 4.0 alla documentazione; DaisySP-LGPL conserva LGPL-2.1. Tuttavia l'elenco esplicito dello scope MIT nomina SDK, strumenti e i firmware 001/002, ma non ancora le nuove directory `rodeo-demo` e `rodeo-phone`: il riuso di quei sorgenti richiede chiarimento.
- **Perché vale l'esame:** unisce una correzione numerica riproducibile, una matrice di regressione che dimostra il fallimento del motore precedente, recovery USB e un percorso audio mobile concreto. È particolarmente utile per separare test DSP host, recovery di trasporto e difetti di scheda misurati.
- **Adattamento al Custom Pedals Multi-Delay:** riusare la matrice host per sweep di feedback, filtro, drive e livelli del delay; adottare il flash unico e il watchdog di riconnessione per il percorso di servizio. Per il **Daisy Field** è solo un piano di porting: estrarre DSP e test, costruire un target libDaisy dedicato e misurare callback, late block, USB e livelli sul Field reale. Il repository non contiene un target o una prova Field.
- **Caveat:** non c'è release taggata per questi commit; lo scope MIT non elenca ancora Rodeo Demo/Phone; Rodeo Phone è giovane; Windows, Linux e Android non risultano provati; il difetto CS4272 è hardware e il recovery USB è documentato dall'autore, non replicato indipendentemente.
- **Fonti primarie:** [repository](https://github.com/dotrodeo/rodeo), [SDK](https://rodeooh.rodeo/sdk/), [esempi](https://rodeooh.rodeo/sdk/reference/examples/), [piano e risultati Rev B](https://github.com/dotrodeo/rodeo/blob/95ff9be393687d810b11cccc2b2431d2f0a19bc0/planning/REV_B_PLAN.md), [licenza](https://github.com/dotrodeo/rodeo/blob/95ff9be393687d810b11cccc2b2431d2f0a19bc0/LICENSE).

## 2. Peteranthony1st/PZD-Daisy-Pod-Groovebox v4.0.8 — PASS

- **Evento verificato:** release [v4.0.8](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.0.8), pubblicata il **2026-11-29 10:48:34 UTC**, commit [`3751a17`](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/3751a17241238202309de4dbf9b6e7da68721621). È un repeat materiale dopo la v4.0.7 pubblicata il 2026-11-23.
- **Cosa cambia:** aggiunge clock MIDI esterno con Start, Stop, Continue e Song Position. Il tempo segue il clock ricevuto mentre una correzione graduale di fase mantiene loop e audio allineati senza salto secco. I test simulati includono una rampa 120→140 BPM in dieci secondi, mantenuta entro 4 ms, e casi di trasporto/Song Position.
- **Controllo:** arriva una mappa CC standard e MIDI Learn persistente per un massimo di 32 associazioni, memorizzate in `MIDIMAP.DAT`; gestisce controller assoluti ed encoder relativi. Il delta v4.0.7→v4.0.8 comprende 22 file, 1.749 inserimenti e due commit, inclusi il nuovo resolver clock e la UI MIDI CC.
- **Build, flash e asset:** sorgente Make con toolchain ARM, libDaisy e DaisySP; bootloader installabile via web programmer, poi `main.bin` copiabile nella root di una SD FAT32. La release include `main.bin`, bootloader, template SD e guide utente/quick-start/enclosure.
- **Hardware/elettronica:** target Daisy Pod con OLED e SD; nessuna revisione hardware in v4.0.8. Licenza PolyForm Noncommercial 1.0.0 con eccezione dichiarata per fare musica; componenti terzi mantengono le proprie licenze.
- **Perché vale l'esame:** il nuovo resolver tratta clock, trasporto e fase del loop come stati separati, evitando di confondere inseguimento del BPM e riallineamento audio. La mappa MIDI persistente rende inoltre riusabile la separazione fra controllo fisico, parametro e storage.
- **Adattamento al Custom Pedals Multi-Delay:** usare il clock resolver per divisioni del delay sincronizzate e applicare phase trim graduale invece di cambiare bruscamente la lunghezza della linea; riusare MIDI Learn per mappare feedback, mix, tap division e freeze. Sul **Daisy Field** serve un porting esplicito del target e una prova reale di jitter, callback e late block: non esiste evidenza di compatibilità Field.
- **Caveat:** i test di clock sono simulati e non sostituiscono una misura hardware di jitter/late block; il progetto è in active testing; la licenza non è open-source OSI e limita l'uso commerciale; nessun target Field.
- **Fonti primarie:** [repository](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox), [release v4.0.8](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.0.8), [design clock/MIDI](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/3751a17241238202309de4dbf9b6e7da68721621/DESIGN.md), [sorgente clock](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/3751a17241238202309de4dbf9b6e7da68721621/src/midi_clock.h), [licenza](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/3751a17241238202309de4dbf9b6e7da68721621/LICENSE).

## Controlli anti-repeat e provenienza

Rodeo era bloccato fino al 2026-12-06 dopo il nuovo synth del 2026-11-04: il repeat è ammesso perché i commit del 2026-11-29 correggono instabilità e gain staging con una regressione reale DaisySP, aggiungono un nuovo strumento USB-audio e un percorso flash/recovery verificato su scheda. PZD era bloccato fino al 2026-12-23 dopo v4.0.7: v4.0.8 introduce una nuova architettura di sincronizzazione e controllo, non una modifica cosmetica. Entrambi sono ora bloccati fino al **2026-12-30** salvo ulteriore delta materiale verificato.

Esclusi: `jonphilpott/fez` (release recente e core C interessante, ma nessun firmware/build Daisy o Teensy); `zakmachachi/seq--23` (delta sostanziale ma evento del 2026-11-13, fuori overlap); Vuulgaris (solo costo BOM/case, senza nuovo firmware o prova audio); attività PJRC recente senza nuovo artefatto audio qualificante; nessun nuovo foundation update libDaisy/DaisySP nella finestra.

## Discovery audit

- **Profilo:** `daily_broad`; 2026-11-30 locale, overlap dal 2026-11-29, cutoff 2026-10-31.
- **Copertura:** 248 slot Exa su 24 query distinte, più ricerche globali e confronti commit GitHub. Angoli separati: Daisy Projects/Examples, PJRC Audio Projects, GitHub release/commit, Codeberg/GitLab/SourceHut, pagine progetto, hardware/EDA, delay/looper e foundation.
- **Verifica primaria:** eventi fissati a release/commit, non a date di indicizzazione o reply; per i due ranked sono stati controllati diff, sorgente/build, asset quando presenti, licenza, hardware e caveat.
- **Stop rule:** dopo due candidati qualificati sono state chiuse le lane indipendenti Daisy forum, PJRC, GitHub e host alternativi; i batch finali non hanno aggiunto un terzo artefatto che superasse data, build, licenza e riuso.
- **Accesso:** Exa disponibile, senza reconnect o rate limit. Nessuna pagina bloccata determinante.
- **Debito:** riesaminare FEZ solo dopo un target MCU concreto; non ripetere Rodeo o PZD prima del 2026-12-30 senza release, nuovo target, misura indipendente o ulteriore architettura DSP/audio/control sostanziale.

## Aggiornamenti tracker

- `data/published-repo-log.csv`: Rodeo e PZD aggiornati al delta verificato, eleggibili dopo 2026-12-30.
- `data/common-anti-repeat-index.csv`: rigenerate le due righe daily dalle fonti canoniche.
- `data/hidden-gems-source-registry.csv`: entrambe le fonti revalidate con risultato corrente.
- `data/prompt-evolution-state.yaml`: stato scan, overlap/cutoff, selezione e recheck aggiornati.
- `data/selected-projects.csv`: invariato; nessuna nuova reference eccezionale separata dalla pubblicazione.

## Previous questionnaire feedback applied

Nessuna risposta esplicita disponibile; non è stata inferita alcuna preferenza dal silenzio.

## Prompt improvement for next run

1. **Miglioramento:** confrontare sempre dal commit/versione pubblicata ha separato il vero delta del 2026-11-29 dallo stato hardware Rodeo già documentato.
2. **Debolezza:** le prove hardware sono autoriali; PZD non pubblica misura di jitter o late block e Rodeo conserva un difetto codec noto.
3. **Lane rumorose:** PJRC ha restituito prevalentemente supporto storico; GitHub globale confonde il nome proprio Daisy con risultati non embedded.
4. **Regole:** nessuna regola permanente nuova. Conservare il gate che distingue correzione di tracker da novità materiale.
5. **Recheck:** Rodeo/PZD fino al 2026-12-30; FEZ soltanto con target MCU; seq--23 soltanto con evento post-overlap.
6. **Delta compatto:** per i repeat, fissare base pubblicata, diff, failure pre-fix, prova post-fix e nuovo rischio residuo.

## Tuning questionnaire

Rispondere, se utile, nel formato `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/recovery.
3. **Repeat correttivi:** A accetta con failure pre-fix; B solo release taggata; C solo prova hardware; D escludi entro 30 giorni.
4. **Test host real-DSP:** A STRONG_PASS con caveat; B PASS; C REF_PASS; D richiedi misura realtime.
5. **Daisy Field:** A piano di porting senza compatibilità; B citare solo con build; C prova fisica obbligatoria; D usare Seed/Pod come riferimento.
6. **Profondità:** A invariata; B più memoria/timing; C più build/flash; D più sintetica.
7. **Lane:** A host alternativi; B forum; C hardware/EDA; D GitHub release/commit.
