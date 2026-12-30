# Daisy / Teensy Watch — 30 dicembre 2026

**Esito:** 5 aggiornamenti qualificati, tutti repeat materiali autorizzati; MusicBrain aggiunge nuove release firmware Teensy 4.1. Nessuna nuova release PJRC Audio Library/core verificata.

- Data locale: 2026-12-30 (Europe/Zurich)
- Cutoff anti-repeat: 2026-11-30
- Profilo: daily_broad
- Skill Exa dedicata: non presente nell'elenco skill; Exa Search e Fetch hanno funzionato.
- Main di partenza: 17dd0be55e4fac18f743f39d7f991f0929c7df6a

## 1. Joy on Legio v1.0.0 — Braids, 48 modelli su Legio

**Lane: PASS · repeat materiale autorizzato**

- Release/tag: joy_legio-v1.0.0, 28 dicembre 2026.
- Commit DSP/target: [a8f0782](https://github.com/Eight4aWish/eurorack_daisy_patch_init/commit/a8f0782bc64ae769e43d1f29112b35aedfcd96ee).
- Sorgente e build: [legio_braids](https://github.com/Eight4aWish/eurorack_daisy_patch_init/tree/joy_legio-v1.0.0/legio_braids) · [README/build/flash](https://github.com/Eight4aWish/eurorack_daisy_patch_init/blob/joy_legio-v1.0.0/legio_braids/README.md) · [Makefile](https://github.com/Eight4aWish/eurorack_daisy_patch_init/blob/joy_legio-v1.0.0/legio_braids/Makefile) · [NOTICES](https://github.com/Eight4aWish/eurorack_daisy_patch_init/blob/joy_legio-v1.0.0/legio_braids/NOTICES.txt).
- Release mirror con asset: [Joy / Sorrow v1.0.0](https://reverbose.com/f/joy-sorrow).

**Delta materiale rispetto a Secret on Legio del 26–27 dicembre:** stesso repository e stessa scheda Legio, ma nuovo firmware indipendente che porta tutti i 48 modelli di Mutable Instruments Braids sulla piattaforma Legio.

**Implementazione**
- Braids originale, senza modifiche al motore DSP, eseguito a 96 kHz con blocchi da 24 campioni.
- Otto banchi e 48 modelli; controllo TIMBRE/COLOR, V/Oct, GATE ed FM audio su In L.
- L'FM è letta una volta per blocco, quindi aggiornata a 4 kHz.
- engine.cpp separa il motore Braids dalla mappatura del pannello Legio.
- Due insiemi di flag: board/open-legio con -ffast-math; Braids/engine con -O2, IEEE float e -fshort-enums. La separazione evita che il fast-math del BSP alteri le guardie numeriche del motore.
- Immagine dichiarata: il README riporta **122.020 / 131.072 byte**, mentre il commit di release riporta **122.024 / 131.072 byte**: discrepanza di 4 byte da risolvere misurando il BIN scaricato. Entrambi implicano circa **8,8 KiB liberi**. SHA-256 pubblicato: b3ab2aca560c3188964662e550fbffbeed8496cc3218288f83c677eb17ca02ba.
- Build: make setup, make; test host: make test-host; flash: Daisy Web Programmer o make flash/dfu-util in DFU ROM.

**Hardware/elettronica**
- Noise Engineering Legio 6HP, STM32H750/Seed2 DFM, flash interna da 128 KiB con copia in RAM all'avvio.
- CV1/CV2 sommati hardware ai due knob; V/Oct calibrato dal modulo; In L usato per FM, In R non usato.
- Firmware non persistente: nessun salvataggio utente e nessun sync input in v1.0.0.

**Perché vale la pena:** porting DSP concreto con budget di memoria molto stretto, test host e separazione esplicita DSP/BSP/flag. È un riferimento utile per valutare come mantenere un motore DSP portabile tra board con toolchain diverse.

**Adattamento al Custom Pedals Multi-Delay / Daisy Field:** studiare la separazione engine.cpp/board layer, il test host e la policy dei flag; non riutilizzare direttamente il BSP Legio. Per Field servono porting e verifica separati di clock, callback, pinout, memoria e I/O. Nessuna compatibilità Field è dimostrata.

**Caveat:** release BIN e SHA sono documentati; il monitor non ha eseguito build o flash e non ha trovato una misura indipendente di CPU/latency né una prova fisica Legio verificata. Il feed commit mostra anche commit successivi per rinominare la cartella, azzerare il default FM e completare il fetch di stmlib; non sono nel default branch verificato (che continua a elencare legio_braids), quindi non li conto come modifiche rilasciate.

## 2. PZD Daisy Pod Groovebox v4.3.4 / v4.3.5 — gestione del sovraccarico audio

**Lane: STRONG_PASS · repeat materiale autorizzato**

- [Repository](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox)
- [Release v4.3.5](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.3.5)
- [Commit v4.3.5](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/53f89825c7bf80bbf2867e25d9758bf8db039b33), 28 dicembre 2026, 17:24:46 UTC.
- [Commit v4.3.4](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/a037303a1686075a0a257cb0b97840d5c7c2eaac), 27 dicembre 2026.
- Fonti tecniche: [VoiceGuard](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/53f89825c7bf80bbf2867e25d9758bf8db039b33/src/voice_guard.h) · [NoteQueue](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/53f89825c7bf80bbf2867e25d9758bf8db039b33/src/note_queue.h) · [Makefile](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/53f89825c7bf80bbf2867e25d9758bf8db039b33/src/Makefile) · [LICENSE](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/53f89825c7bf80bbf2867e25d9758bf8db039b33/LICENSE).

**Delta materiale rispetto a v4.3.3 pubblicato il 24 dicembre**
- v4.3.4: l'autore dichiara circa un quarto di CPU in meno su una full arrangement, oltre a delay time con comportamento tape-style e Grains più pieni. È un risultato dichiarato dall'autore, non replicato indipendentemente.
- v4.3.5: Chord mode dell'arpeggiatore; Print delle tracce MIDI in modalità dry o wet (delay/reverb inclusi); sampler configurabile fino a 16 voci; protezione dal sovraccarico.

**Architettura real-time da studiare**
- VoiceGuard misura il costo per engine nel callback audio. Le soglie dichiarate nel sorgente sono 76% per il carico sostenuto e 85% per il breve periodo; l'obiettivo dopo lo shedding è circa 74%; i grains vengono ripristinati solo quando il carico smoothed scende sotto 68%.
- Se il carico resta alto, il motore che consuma più CPU cede voci: prima note rilasciate, poi le più vecchie; mantiene le note più recenti e la nota più bassa tenuta. I drum vengono trattati per ultimi.
- Due blocchi consecutivi oltre il 100% provocano uno shedding più rapido. I grains vengono ridotti a gruppi di quattro e ripristinati gradualmente quando il margine torna disponibile.
- NoteQueue ritarda le nuove note quando il costo previsto supererebbe l'80%; le distribuisce nel tempo fino a 20 ms. Il sorgente dice esplicitamente che non le scarta. È VoiceGuard a rilasciare voci già attive se il carico continua a superare i limiti.
- Loop, registrazioni ed effetti non vengono toccati dal governor.

**Hardware**
- Daisy Pod / STM32H750, OLED SSD1306/SSD1309 su I²C1 (D11/D12), microSD FAT32 cablata, USB MIDI/audio e bootloader QSPI.
- Build con ARM GNU toolchain e Make; flashing tramite main.bin su SD o USB/DFU dopo il bootloader.

**Perché vale la pena:** è un esempio molto concreto di graceful degradation in un sistema audio multiengine: protezione nel contesto che conosce il deadline audio, costo per voce misurato, priorità musicali esplicite e recupero graduale.

**Adattamento al Multi-Delay:** il pattern più riutilizzabile è il budget monitor per blocco più la coda di eventi. Sul delay non si devono mai sacrificare campioni del feedback loop o cambiare il tempo del DSP: il governor deve agire sui carichi opzionali (voci, granularità, oversampling/FX secondari, visualizzazione) e preservare il percorso audio critico. Per il Field, misurare il costo reale del callback e aggiungere isteresi e test di worst-case prima di fissare soglie.

**Licenza, caveat:** il file LICENSE è **PolyForm Noncommercial 1.0.0**, non MIT come indicato da alcuni metadati di ricerca. La licenza consente di vendere la musica prodotta, ma non di usare/vendere commercialmente firmware, codice o hardware che lo incorpora senza licenza separata. Non copiare codice nel prodotto commerciale senza permesso. Le misure CPU sono dell'autore e non replicate; nessun target Field.

## 3. DaisyBench source v0.1.7 — sensori, display e GPIO expanders

**Lane: REF_PASS · repeat materiale autorizzato**

- [Repository](https://github.com/code-alt/DaisyBench)
- [Commit v0.1.7](https://github.com/code-alt/DaisyBench/commit/e023aff463cbd90aa6d9dbfd491ede550434eeb1), 29 dicembre 2026, 06:24:52 UTC.
- [Release v0.1.7](https://github.com/code-alt/DaisyBench/releases/tag/v0.1.7), pubblicata 29 dicembre 2026, 06:37:54 UTC; asset `DaisyBench-0.1.7-windows.zip`, 143.5 MB.
- [Release notes](https://github.com/code-alt/DaisyBench/blob/e023aff463cbd90aa6d9dbfd491ede550434eeb1/docs/release-notes.md) · [Part models](https://github.com/code-alt/DaisyBench/blob/e023aff463cbd90aa6d9dbfd491ede550434eeb1/crates/board-core/src/parts.rs) · [Cargo.toml](https://github.com/code-alt/DaisyBench/blob/e023aff463cbd90aa6d9dbfd491ede550434eeb1/Cargo.toml) · [LICENSE](https://github.com/code-alt/DaisyBench/blob/e023aff463cbd90aa6d9dbfd491ede550434eeb1/LICENSE).

**Delta materiale rispetto a v0.1.6 pubblicato il 29 dicembre**
- Cargo.toml e release notes identificano la versione sorgente 0.1.7.
- Nuovi modelli compatibili con i driver libDaisy: MPR121, ICM-20948, APDS-9960, DPS310, TLV493D e NeoTrellis.
- Controlli aggiunti: slider, toggle, joystick, gate, sensori luce/forza.
- Output/UI: APA102, LCD HD44780 e OLED SH1106/SSD1327/SSD1351.
- Espansione GPIO: CD4051, CD4021, 74HC595 e MCP23017.
- Touch-synth starter; i test possono verificare il testo LCD e inspect mostra testi e colori delle strip LED.

**Percorso build/test documentato**
- Rust workspace: cargo build --release --workspace, cargo test --workspace.
- App Windows: cargo run --release -p daisybench.
- Test firmware: daisybench-test; flashing Seed tramite daisy-link/DFU.

**Perché vale la pena:** la nuova libreria di componenti è utile per prototipare pannelli di controllo e verificare l'integrazione di sensori, expander, display e bus I²C/SPI prima del cablaggio.

**Adattamento al Multi-Delay:** creare fixture virtuali per expression pedal, footswitch, encoder, OLED e MCP23017; testare transizioni di parametri e testi UI senza hardware. Poi sostituire i modelli virtuali con misure su Field e carrier reale.

**Caveat:** l'asset v0.1.7 esiste ed è un archivio Windows unsigned da 143.5 MB; la release page non pubblica un checksum. I modelli sono simulazioni funzionali/register-level, non SPICE, non prove di accuratezza analogica/EMC e non timing MCU. Nessun profilo Field.

## 4. Teensy TLV320AIC3104 control driver — ADC/DAC power gating

**Lane: REF_PASS · nuovo aggiornamento community Teensy**

- [Repository](https://github.com/palmerr23/control_TLV320AIC3104)
- [Commit 1e494392](https://github.com/palmerr23/control_TLV320AIC3104/commit/1e49439290b7f6ebb327c81533d3447621663fe6), 28 dicembre 2026, 01:00:31 UTC.
- [Driver source](https://github.com/palmerr23/control_TLV320AIC3104/blob/1e49439290b7f6ebb327c81533d3447621663fe6/src/control_tlv320aic3104.cpp) · [Header](https://github.com/palmerr23/control_TLV320AIC3104/blob/1e49439290b7f6ebb327c81533d3447621663fe6/src/control_tlv320aic3104.h) · [Test sketch](https://github.com/palmerr23/control_TLV320AIC3104/blob/1e49439290b7f6ebb327c81533d3447621663fe6/examples/ADC_DAC_power/ADC_DAC_power.ino) · [LICENSE](https://github.com/palmerr23/control_TLV320AIC3104/blob/1e49439290b7f6ebb327c81533d3447621663fe6/LICENSE).

**Delta materiale:** aggiunte le API ADCpower() e DACpower() per impostare lo stato di default prima di begin() e per disabilitare/abilitare un ADC o DAC per canale e codec dopo enable(). L'esempio ADC_DAC_power usa quattro codec in modalità TDM 8x8 e prova lo spegnimento globale o del canale 0.

**Numeri dichiarati dall'autore:** circa 5 mA risparmiati per canale DAC (40 mA per gli otto DAC della board) e circa 2 mA per canale ADC (15 mA per board). Il README indica una corrente di circa 235 mA per Teensy 4 + una board 8x8 con tutte le funzioni attive e senza carico DAC. Sono valori riportati dall'autore, non misure indipendenti.

**Hardware**
- Driver per TI TLV320AIC3104 stereo CODEC; la board companion usa quattro CODEC e mux I²C PCA9546, con TDM 8x8 e due board impilabili per 16x16.
- [Hardware repository](https://github.com/palmerr23/Teensy8x8AudioBoard): Main Board Rev M, PADS netlist, Gerber/PCBA e wing board KiCad; hardware CC0 e certificazione OSHWA AU000022.
- Il README segnala che i BOM dei wing sono indicativi; la main board richiede montaggio dei connettori e, se non si usano i wing, i condensatori di accoppiamento devono essere previsti nell'implementazione.

**Build/riuso**
- Compatibilità dichiarata: Arduino 4.x con Teensyduino 1.59+ e TDMA driver fornito; supporto OpenAudioLib F32 salvo i driver USB F32.
- Per il Multi-Delay è un riferimento solo se si usa un TLV320AIC3104: power gating di canali inutilizzati e budget di corrente. Il pattern è utile anche per pensare a power domains e startup/shutdown ordinati, ma non è codice direttamente portabile sul nostro hardware.

**Caveat importanti**
- Nessun tag/release package verificato. Le versioni sono incoerenti: README dice V1.5, header dichiara V1.6 January 2027, library.properties resta 1.2.0.
- Il file LICENSE radice è GPL-3.0, mentre i commenti nei sorgenti dichiarano MIT. Trattare come GPL-3.0 finché l'autore non chiarisce per iscritto.
- Le funzioni runtime scrivono direttamente i bit di power nei registri; non implementano da sole una sequenza esplicita di mute/soft-step per transizioni a caldo. Il codice di enableCodec documenta la sequenza corretta di startup, ma l'esempio dimostra soprattutto lo spegnimento iniziale. Il mapping dei bit è coerente con TI TLV320AIC3104 datasheet Rev G: Page 0 R19-D2 (ADC L), R22-D2 (ADC R), R37-D7/D6 (DAC L/R). Prima di usarle in produzione servono test di pop/transienti, tempi di stabilizzazione e corrente sul target reale.

## 5. MusicBrain firmware v0.5.130–v0.5.132 — DSP condiviso Teensy/WASM

**Lane: STRONG_PASS · repeat materiale autorizzato**  
Il record precedente è del 26 dicembre (v0.5.123/.124/.125). I nuovi tag GitHub fw-0.5.130, fw-0.5.131 e fw-0.5.132 sono stati pubblicati il 29 dicembre alle 08:45 UTC. Il tag v0.5.129 è precedente all'ultima scansione e non viene contato come delta di questo run.

- [Release index MusicBrain](https://musicbrain.nl/releases) · [Repository](https://github.com/MarkWestbroek/MusicBrain)
- [v0.5.130 — CZ](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.130) · [commit 4aff15c](https://github.com/MarkWestbroek/MusicBrain/commit/4aff15c4259372c6fab075855dca42beaa2dcfd8)
- [v0.5.131 — CRUSH/PITCH](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.131) · [commit adea9ce](https://github.com/MarkWestbroek/MusicBrain/commit/adea9cec05f95a7eae800ee93de43975b5036555)
- [v0.5.132 — AY-3-8910/YM2149](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.132) · [commit abb56f9](https://github.com/MarkWestbroek/MusicBrain/commit/abb56f91a1f5acffe268ce8f0c73ce17d1a1f9aa) · [HEX](https://github.com/MarkWestbroek/MusicBrain/releases/download/fw-0.5.132/mmb-fw-0.5.132.hex)

**Delta DSP**
- **CZ phase distortion:** due linee, otto forme d'onda, DCW envelope e ring. Il core gira a 2× sample rate; le componenti non armoniche restano sotto −43 dB nei punti provati (C4/C6/F#7, DCW 0/0.5/1). Nove test WASM.
- **CRUSH:** sample-rate reducer da 250 Hz alla frequenza piena, quantizzazione 1–16 bit, Smooth, Mix/Level e CV su Rate/Bits.
- **PITCH:** pitch follower YIN con audio-in, V/Oct, Gate, Env e Thru. Sul core sintetico: entro 4 cent da 41 a 1500 Hz; gate latency dichiarata 32–57 ms (High) e 71–103 ms (Low). Dodici test WASM; non testato su voce o chitarra.
- **AY:** tre canali, tone/noise, LFSR a 17 bit, otto forme envelope, Buzz, Decay e stereo Spread. Dieci test WASM. Le square wave usano polyBLEP e non seguono il clock reale del chip.

**Architettura/build**
- Le classi firmware AyModule, CrushModule e CzModule avvolgono header DSP C++ condivisi con i wrapper WASM; il browser esegue gli stessi kernel per i test.
- firmware/app-modular-brain/platformio.ini fissa teensy@5.1.0, board=teensy41; la release workflow crea il .hex dal tag fw-X.Y.Z. Il firmware si installa con PJRC Teensy Loader o dal pannello Teensy dell'editor.
- [Firmware distribution/build workflow](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.132/doc/firmware-distributie.md) · [PlatformIO config](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.132/firmware/app-modular-brain/platformio.ini) · [LICENSE](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.132/LICENSE).

**Hardware/licenza:** Teensy 4.1 con PSRAM; audio USB, nessuna uscita analogica onboard/shield documentata per questo target. Il codice MusicBrain è MIT, mentre librerie e asset terzi conservano le rispettive licenze.

**Perché vale la pena:** il pattern più riutilizzabile è il kernel DSP C++ singolo con wrapper Teensy e WASM testato. CRUSH è direttamente interessante come degrader opzionale nel feedback del Multi-Delay; PITCH può servire come sorgente di modulazione lenta, non come detector transient-fast.

**Caveat:** le note di tutte e tre le release dicono non flashato/non ascoltato e CPU Teensy non misurata. CZ non è confrontato con un CZ reale; PITCH è testato solo con segnali sintetici; AY non è un'emulazione cycle-accurate del chip. Il sito principale musicbrain.nl mostra ancora v0.5.123: usare il release index e i tag GitHub, non la homepage, per lo stato corrente.

## 6. Altri candidati e decisioni

| Candidato | Decisione | Motivo |
|---|---|---|
| Daisy Seed3 USB Audio Toy | Anti-repeat | Già pubblicato il 23 dicembre; nessun delta materiale successivo verificato. |
| BluemchenCsound | Anti-repeat | Pubblicato il 27 dicembre; nessun nuovo asset o feature verificato. |
| SeedBench | HOLD | Nessun nuovo release/benchmark oltre alpha.2. |
| D-TRK | Anti-repeat | Nessun delta materiale dopo v2.5.0. |
| MusicBrain | STRONG_PASS · repeat materiale | Release fw-0.5.130/.131/.132 del 29 dicembre: CZ phase distortion, CRUSH/PITCH e AY; HEX e source/test path verificati. |
| STR500-stringSampler | HOLD | Ultimo commit primario 11 dicembre (Update _str500_maincode.pd); non è un evento nuovo del 29–30 dicembre. |
| microDrumSampler | HOLD | Articolo PJRC recente, ma sorgente ferma al 5 gennaio 2026 e nessun build/flash o PCB/schematic editabile verificato. |
| Teensy 8x8/16x16 thread | HOLD | Il thread PJRC canonico parte dal 2024 e l'attività dell'indice da sola non è un delta; il commit separato TLV320AIC3104 del 28 dicembre è promosso come aggiornamento driver. |
| OndaKit | WATCH | Attendere app pubblica e verificare C++ generato, licenza e build reale. |
| Teensyduino 1.60 | Non promosso | Release PJRC del 18 febbraio 2026, non nuova in questa scansione. Teensyduino 1.63 Beta #1 è un annuncio nuovo ma senza pacchetto/changelog accessibile; nessun delta Audio Library verificato. |

**Teensy:** MusicBrain pubblica firmware v0.5.130–v0.5.132 con nuovi moduli DSP; il driver TLV320AIC3104 aggiunge ADC/DAC power gating. Nessuna nuova release PJRC Audio Library/core verificata. La retrieval diretta PJRC resta degradata; il thread 8x8/16x16 non ha prodotto un delta verificabile.

## FOUNDATION_UPDATE — Teensyduino 1.63 Beta #1

Il forum PJRC ha elencato il thread Teensyduino 1.63 Beta #1 il 29 dicembre (visualizzazione forum: 22:30); una risposta è comparsa il 30 dicembre alle 03:37. La pagina ufficiale di download continua però a indicare 1.62 e il corpo dell'annuncio/pacchetto beta non è stato recuperato. Nessun cambiamento specifico dell'Audio Library è quindi verificato: watch-only, non una release promossa. [PJRC forum](https://forum.pjrc.com/index.php?goto/post=&id=194721) · [Download ufficiale](https://www.pjrc.com/teensy/td_download.html).

## Search audit

- Profilo: daily_broad.
- Domini: 11; 10 non-GitHub (community.daisy.audio, forum.pjrc.com, GitHub, Altstrument, Codeberg, musicbrain.nl, pjrc.com, Reverbose, TheFirmwareHub, eight4awish.com, TI).
- Classi: repository/release host, forum specialistici, pagine di progetto/build, indici firmware, pagine vendor/community.
- Famiglie di query: Daisy Projects/Examples; PJRC Audio Projects; GitHub releases/commits; indici indipendenti/alternative host; verifica esatta di commit, licenza, build e asset.
- Candidate pool: 15 progetti plausibili (Joy on Legio, PZD, DaisyBench, SeedBench, D-TRK, MusicBrain, Daisy USB Audio Toy, BluemchenCsound, Corpsesoniq, OndaKit, STR500-stringSampler, microDrumSampler, Teensy8x8AudioBoard, MicroDexed Touch, TLV320AIC3104 driver).
- Dopo la prima shortlist: quattro corsie indipendenti (MusicBrain release index/GitHub tags, Legio/Braids, PZD release/source e Teensy codec power-driver).
- Registry: 29 pagine di fonte aggiunte/aggiornate; incluse Daisy Projects/Examples, PJRC Audio Projects, Altstrument, Reverbose, Codeberg, MusicBrain release index, DaisyBench, TI datasheet e fonti primarie dei cinque finding.
- Stop rule: le corsie indipendenti aggiuntive non hanno prodotto altri candidati oltre ai cinque promossi; PJRC direct retrieval rimane degradata.

## Prompt improvement for next run

- Separare sempre versione dichiarata in Cargo.toml/release notes da release GitHub e asset effettivamente scaricabili.
- Per i governor real-time, leggere soglie, priorità ISR/control, politica di shedding e recupero, non limitarsi all'headline.
- Confrontare sempre il testo di LICENSE con i metadati GitHub; PZD è PolyForm Noncommercial, non MIT.
- Mantenere Legio/Seed2 DFM separato da Daisy Field; nessun pinout, clock, memoria o audio-I/O viene assunto compatibile.
- Questionnaire non allegato in questa esecuzione non-interattiva; nessuna risposta o preferenza è stata inferita.

## GitHub persistence

PR [#91](https://github.com/Denys/embedded-audio-mine/pull/91) merged con squash il 30 dicembre 2026 alle 03:55:53 UTC. Merge commit: `f196b0ed51231aab1cc3cdfc20e75a6df6f2561b`. Main sincronizzato e riletto: rispetto al commit iniziale `17dd0be5` è avanti di 1, indietro di 0; tutti e sei i file sono stati recuperati da main e verificati. Nessun CI configurato; Copilot review non disponibile per quota esaurita.

## TL;DR

- **Joy on Legio v1.0.0:** 48 modelli Braids a 96 kHz/24 campioni, BIN riproducibile e host test; interessante come porting DSP con BSP separato, ma Legio non è Field.
- **PZD v4.3.5:** Chord mode, dry/wet print e VoiceGuard/NoteQueue; il pattern di overload management è il riuso DSP più forte, ma la licenza PolyForm Noncommercial vieta l'uso commerciale del firmware senza accordo.
- **DaisyBench v0.1.7:** sensori, display e GPIO expanders virtuali; release Windows ZIP da 143.5 MB verificata, unsigned e senza checksum pubblicato; nessun profilo Field.
- **MusicBrain v0.5.130–.132:** CZ phase distortion, CRUSH sample-rate/bit-depth reduction, PITCH YIN e AY-3-8910; HEX Teensy 4.1+PSRAM e kernel C++ condivisi con WASM. Release notes: non flashato, CPU Teensy non misurata.
- **Teensy codec:** driver TLV320AIC3104 con ADC/DAC power gating e risparmio dichiarato di 40 mA DAC + ~15 mA ADC per board; licenza GPLv3/MIT e versioni incoerenti. Teensyduino 1.63 Beta #1 resta watch-only, senza changelog/audio delta.
- **Limiti/persistenza:** nessun build/flash/hardware test eseguito dal monitor e nessuna compatibilità Field dimostrata; PR #91 merged, main verificato a `f196b0ed51231aab1cc3cdfc20e75a6df6f2561b` (0 behind, 1 commit ahead del main iniziale); nessun CI e Copilot review non disponibile.
