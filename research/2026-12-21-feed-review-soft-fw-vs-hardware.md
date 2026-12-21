# Feed review — progetti soft/FW vs hardware open source

Data: **2026-12-21** (Europe/Zurich)
Origine: analisi del Feed Muse 19–21 dicembre 2026, estesa alle unità feed precedenti pertinenti e alla lista delay/reverb VDSS del 2026-12-18.
Criterio utente (2026-12-21): **un pedale non è bassa priorità se l'hardware è open source** — schema/PCB modificabili, Gerber, BOM e file enclosure lo rendono studiabile, adattabile e ricostruibile. Firmware open su hardware commerciale chiuso è una categoria diversa e va dichiarata come tale.

Rating: **U** utilità per i progetti di Denys (multi-delay Daisy Seed/Seed3, synth, harness agenti), **I** immediatezza, **GH** presenza/qualità codice o file sorgente, scala 1–5. Lane secondo README del repo: `STRONG_PASS`, `PASS`, `REF_PASS`, `HOLD`, `FOUNDATION_UPDATE`.

## Verifica anti-repeat 30 giorni

Regola applicata: `rules/common-anti-repeat-policy.md` — evidenza hard (pubblicazione ranked in uno stream) blocca lo stesso repo/risorsa per 30 giorni salvo meaningful update (nuova release, nuovo target HW, nuovo DSP, cambio architettura, chiarimento sorgenti/licenza, miglioramento build/doc che cambia il riuso). Evidenza soft (selected/watch) non blocca automaticamente.

Fonti controllate il 2026-12-21 su `main` a `60323676`:

- `data/common-anti-repeat-index.csv`
- `data/published-repo-log.csv`, `data/selected-projects.csv`
- `codex-weekly/data/repo_feature_history.json` e digest codex-weekly recenti
- `portable-weekly/` digest e run recenti
- digest `digests/*.md` con data dal 2026-11-21 in poi (cutoff 30 giorni)

Esito sintetico:

| Progetto | Ultima pubblicazione hard | Elegibile dopo | Stato in questo report |
|---|---|---|---|
| ampactor-labs/sonido | 2026-11-27 | 2026-12-27 | **HOLD anti-repeat** — nessuna nuova release verificata dopo il 27/11; l'unità feed del 20/12 ripete l'architettura già pubblicata |
| fortunto2/superduper-dsp | 2026-12-09 (codex-weekly, rank 9) | 2027-01-08 | **HOLD anti-repeat** — aggiornamento segnalato il 17/12 e v0.21 Linux/37 plugin da verificare come meaningful update prima di ripubblicare |
| tone-3000/t3k-diy-pedal | 2026-11-25 | 2026-12-25 | **HOLD anti-repeat** — riferimento HW completo, nessuna novità materiale verificata dopo il lancio |
| askitcommv-bit/openrig-tonex-one | 2026-12-15 | 2027-01-14 | **HOLD anti-repeat** |
| clevelandmusicco/HothouseExamples | 2026-11-18 | 2026-12-18 | **Elegibile** — in più, pubblicazione file HW completi CC BY-SA 4.0 (post 2026-12-08) è un chiarimento sorgenti/licenza materiale |
| GuitarML/FunBox | 2026-05-20 | 2026-06-19 | **Elegibile** — menzione soft/HOLD il 2026-11-20 per un fork, non pubblicazione ranked del repo |
| bkshepherd/DaisySeedProjects | 2026-10-11 | 2026-11-10 | **Elegibile** |
| Chowdhury-DSP/ChowMatrix | riga NO CHANGE portable-weekly 2026-11-21 | — | **Elegibile come REF** — nessuna pubblicazione ranked recente; ultimo commit upstream 2022 |
| SSI2100 (componente) | solo candidate pool analog 23/11, 30/11, 14/12 | — | **Elegibile** — evidenza soft, mai ranked come progetto |
| reflecticon, DriftStation, Echoa, pedaLM, cdp-wasm, Chimera, Juicy, Dragonfly, Echo Dock, Frost, Stomphacks, waveod, Twiddle ONE, pedale RP2350, Vishay P9A, Electra CC0, BEY-HAN HG, Daisy Seed3 Pedal Dev Kit | nessuna evidenza hard trovata | — | **Elegibili** (con i caveat di verifica sotto) |

Conseguenza pratica: sonido, SuperDuper, TONE3000 e OpenRig restano in questo report come **review/HOLD**, non come nuove scoperte ranked. Ripubblicarli come digest prima della data di elegibilità richiederebbe un meaningful update verificato da fonte primaria.

---

## Parte 1 — Software / firmware / algoritmi

### 1.1 Da guardare subito (elegibili)

#### joelanders/reflecticon — REF_PASS · U5 I3 GH5

- **Cosa:** emulazioni a basso livello di circa 17 macchine storiche di riverbero/delay: Lexicon 224/224X/224XL, AMS RMX16 e DMX 15-80s, Klark Teknik DN780, Ursa Major StarGate 323 e Space Station, Quantec QRS, Eventide SP2016/H910/H949, Ensoniq DP/2/DP/4/DP/Pro, TC 2290. AGPL-3.0, C++/JUCE, demo web per il 224 con ROM fornite dall'utente.
- **Algoritmo:** nel 224 circa 100 istruzioni a 32 bit girano a ogni campione, ciascuna con un accesso alla delay memory e un multiply-accumulate — è il tank di Griesinger leggibile come programma, non come scatola nera.
- **Valutazione:** il materiale più istruttivo del lotto per capire organizzazione di delay, modulazione e diffusione nelle macchine classiche prima di scrivere il proprio tank. Non è un port per Seed: è studio e reference, con vincolo ROM/licenza.
- **Riuso:** estrarre topologie e costanti di modulazione per un modo "224-like" nel multi-delay; confrontare con Dattorro/Freeverb già scelti.
- Link: https://github.com/joelanders/reflecticon

#### danikoenig/DriftStation — REF_PASS · U4 I4 GH4

- **Cosa:** processore di memoria "alla deriva" VST3/AU/CLAP/standalone: linee di delay a lunghezze prime diverse, LFO asincrono modulato da un segnale caotico lento, algoritmi 2/4 delay, giant reverb e granular in tre taglie.
- **Decisione da rubare:** tutti gli algoritmi condividono la stessa memoria; cambiando modo il contenuto resta e viene rielaborato dal nuovo algoritmo. Feedback 0–1,25, cross-feedback "Blur", suppressor/compressor sull'ingresso in memoria.
- **Valutazione:** architettura di memoria direttamente trasferibile a un multi-delay con mode-switch senza svuotare il buffer. Caveat: build Windows richiesta in issue, piattaforma primaria macOS.
- Link: https://github.com/danikoenig/DriftStation

#### Echoa 2.0.0 (Hermetic Modular) — REF_PASS · U4 I5 GH1

- **Cosa:** dal 2026-12-18 il riverbero Classic Room è selezionabile indipendentemente per ciascuna linea di delay e lavora **fuori dal loop di feedback**: il decay non dipende da quanto il delay si rigenera.
- **Valutazione:** decisione architetturale piccola, effetto musicale grande; combinabile con ducking e tank modulato. Nessun sorgente: valore solo come pattern di routing da provare in specifica.
- Link: https://hermeticmodular.com/blog/echoa-2-0-0-patch-notes

#### Chowdhury-DSP/ChowMatrix — REF_PASS · U4 I4 GH5

- **Cosa:** delay a **albero di nodi**: ogni nodo ha tempo, feedback, pan, filtri, distorsione, pitch e diffusione propri e alimenta nodi figli. BSD-3, JUCE, modi di interpolazione inclusi sinc e BBD 4096/16384 stadi.
- **Valutazione:** con un tetto di 8–16 nodi è un'architettura multi-delay completa per Seed. Upstream fermo al 2022: si riusa il design, non ci si aspetta manutenzione.
- Link: https://github.com/Chowdhury-DSP/ChowMatrix

#### Dragonfly Reverb (michaelwillis) — REF_PASS · U4 I4 GH5

- **Cosa:** suite Hall/Room/Plate/Early Reflections basata su Freeverb3 (Schroeder/Moorer: comb smorzati in parallelo + allpass in serie), GPL-3.0, sorgenti completi.
- **Valutazione:** il riferimento leggibile e portabile per il lato Freeverb della scelta Dattorro/Freeverb/ReverbSc; la convoluzione (Magic7, Convology XT della lista VDSS) resta fuori dal Seed.
- Link: https://github.com/michaelwillis/dragonfly-reverb

### 1.2 Processo e strumenti agente (elegibili)

#### sharkirby/pedaLM — REF_PASS · U3 I3 GH4

- Descrizione testuale → catena pedalboard LV2 eseguibile su 124 plugin reali, edit chirurgici iterativi in DSL SP-Tree, modello fine-tuned Qwen3-0.6B.
- Vale per la **rappresentazione compatta e verificabile** di una catena FX, non per il modello. Da confrontare con il pattern parametri-via-MCP di SuperDuper (in HOLD anti-repeat, sotto).

#### cdp-wasm-suite/cdp-wasm — REF_PASS · U3 I3 GH4

- Composers Desktop Project in WebAssembly: 232 effetti esposti come catalogo tipizzato componibile in pipeline. Interessante come "effetti come dati" per un editor/grafo.

#### jamesondh/chimera-vocal-synth — REF_PASS · U3 I2 GH4

- Sintesi vocale da tratto vocale FDTD ramificato in Rust, senza campioni, con strumenti di misura. Punto di partenza per un effetto formante fisico nel synth rig.

#### Juicy (neural FX routing) — HOLD · U3 I3 GH2

- Importer che classifica capture NAM/AIDA-X e sceglie runtime RTNeural vs ANIRA/ONNX. Pattern di routing da tenere se si entra nel neurale; evidenza sorgente debole nelle fonti viste.

#### 60cycle/echodock — REF_PASS · U3 I2 GH4

- Emula il DSP56364 ed esegue il firmware originale Line 6 Echo Park letto dalla SST25VF512 del proprio modulo. Metodo riutilizzabile per effetti digitali chiusi; nessun uso diretto, vincolo firmware proprietario.

### 1.3 Firmware open su hardware commerciale chiuso (categoria separata)

Questi **non** soddisfano il criterio hardware open source. Valore firmware/algoritmico dichiarato a parte:

| Progetto | Target chiuso | Valore | Anti-repeat |
|---|---|---|---|
| askitcommv-bit/openrig-tonex-one | IK TONEX ONE (i.MX RT1061) | ducking wet-only, feedback protetto 96%, dual-delay a tier CPU, granular freeze, Dynamic EQ, test DSP | **HOLD fino al 2027-01-14** |
| freelender/frost-gp5 | Valeton GP-5 | catena a 9 slot editabile, guida di rebuild firmware | elegibile |
| thammer/stomphacks | Zoom MS+ (MS-70/60B+/80IR+) | toolchain C per effetti custom, guardrail documentati | elegibile |
| zxmarcos/waveod | Sonicake Matribox II Pro | effetti riscritti in C leggibile, piccolo SDK per blocchi propri | elegibile |

### 1.4 HOLD anti-repeat (review, non nuove scoperte)

#### ampactor-labs/sonido — HOLD fino al 2026-12-27 · U5 I5 GH5

- Stessi 36 kernel DSP in CLAP/VST3, editor a grafo e firmware Daisy Seed (Hothouse); reverb FDN 8 linee con matrice Hadamard su tuning Freeverb; calibrazione livelli generata da misure, test che fallisce se la tabella resta indietro; bench per kernel su Seed con cycle counter.
- Già pubblicato il 2026-11-27 (material repeat, validazione Hothouse). L'unità feed del 2026-12-20 non aggiunge un evento nuovo verificato: resta il riferimento architetturale n.1, ma non ripubblicabile come scoperta prima del 27/12 senza delta materiale.
- Link: https://github.com/ampactor-labs/sonido

#### fortunto2/superduper-dsp — HOLD fino al 2027-01-08 · U5 I4 GH5

- 36–37 plugin Rust MIT (CLAP/VST3/AU), ogni parametro leggibile/scrivibile da agente via MCP, 11 skill Claude Code per render headless e mix per misura.
- Pubblicato codex-weekly il 2026-12-09. Segnalati aggiornamento il 17/12 e v0.21 con build Linux: da verificare da release primaria se costituiscono meaningful update; fino ad allora HOLD.
- Link: https://github.com/fortunto2/superduper-dsp

---

## Parte 2 — Hardware (pedali e componenti)

Dimensioni enclosure: valori esterni standard Hammond/diecast approssimati — 1590B ≈ 112×61×31 mm, 125B/1590N1 ≈ 121×66×40 mm, 1590BB ≈ 120×94×34 mm, 1590XX ≈ 145×121×39 mm. Le varianti per produttore differiscono di qualche mm in altezza/lid: per il layout conta il disegno del produttore scelto. "n.d." = non dichiarato nelle fonti verificate.

### 2.1 Pedali con hardware open source verificato

| Progetto | Enclosure | Dimensioni enclosure (mm) | PCB / schede | Controlli | File HW / licenza | Lane · U/I/GH |
|---|---|---|---|---|---|---|
| Cleveland Music Co. **Hothouse** | **125B** diecast, powder-coat, top jack stereo | ≈121×66×40 | 3 schede: main 57×54, switching/LED 57×25, I/O+power 49×23,5 | 6 pot, 3 toggle, 2 footswitch, 2 LED | Eagle `.sch/.brd/.lbr` + PDF, Gerber senza branding, BOM, drill template — **CC BY-SA 4.0** | PASS · U5 I5 GH5 |
| GuitarML **FunBox** v3 | **125B** (Tayda drill/UV print) | ≈121×66×40 | PCB singolo ≈60×68, through-hole, MIDI + expression | 6 pot 16 mm, 3 toggle on-off-on, 2 footswitch | KiCad completo (3 versioni), BOM CSV, drill template — **MIT** | PASS · U4 I4 GH5 |
| bkshepherd **DaisySeedProjects 125B** | **125B** | ≈121×66×40 | PCB SMD, Gerber + assembly JLC, enclosure STEP/FreeCAD | 6 pot, encoder, OLED, 2 footswitch, relay true bypass, MIDI TRS in/out, stereo | KiCad schematic+layout, Gerber/assembly, BOM — **MIT** (alcune footprint custom non ridistribuibili) | PASS · U5 I4 GH5 |
| bkshepherd **DaisySeedProjects 1590B** (SMD e through-hole) | **1590B** | ≈112×61×31 | PCB SMD oppure TH per assemblaggio a mano | 4 pot, 2 LED, 1–2 footswitch, MIDI, stereo; relay bypass solo SMD | KiCad, Gerber JLC, BOM xlsx — **MIT** | PASS · U4 I4 GH5 |
| **Daisy Seed3 Pedal Dev Kit** (Electrosmith/Daisy Audio) | **nessuna enclosure** — scheda nuda, case da progettare | n.d. (board) | Carrier Seed3 open: schematic, BOM, KiCad | stereo I/O, expression, 6 pot, 2 footswitch, 2 tactile, 3 toggle, LED RGB+rosso, 9 V barrel, USB-C, microSD | Schematic/BOM/KiCad dichiarati full open-source hardware; **il modulo Seed3 in sé non ha schema pubblico** | FOUNDATION_UPDATE · U5 I4 GH4 |
| tone-3000 **t3k-diy-pedal** | **1590XX** diecast alluminio, drilled + UV print (kit Tayda) | ≈145×121×39 | PCB 4-layer, ~150 giunti through-hole, 14 fili off-board | rotary + controlli NAM, 1 footswitch (arc layout) | KiCad, Gerber, BOM, drill template, modelli 3D, render — **MIT** | **HOLD anti-repeat fino al 2026-12-25** · U5 I5 GH5 |

Note di valutazione:

- **Hothouse** è il caso che cambia stato con questo report: elegibile dal 18/12 e con un delta materiale vero — i file di produzione completi (Eagle + Gerber + BOM) sono ora pubblicati CC BY-SA 4.0 senza branding. Tre schede piccole in 125B è anche un'architettura meccanica diversa dal PCB unico: main appesa a pot/toggle, switching ai footswitch, I/O ai jack.
- **FunBox vs bkshepherd 125B**: stessa enclosure, filosofia opposta — FunBox through-hole semplice con MIDI/expression, bkshepherd SMD denso con OLED/encoder/relay. Per il multi-delay di Denys il secondo è il confronto diretto; il primo è il riferimento di assemblabilità.
- **Seed3 Pedal Dev Kit**: alta priorità come reference carrier (stessa famiglia della ES-Seed3-DevKit-Pedal-Rev4 di Denys, 197×100 mm), ma va classificato FOUNDATION: è il produttore del modulo, non una scoperta hidden-gem, e senza enclosure il lavoro meccanico resta tutto da fare.
- **TONE3000**: enclosure più grande del lotto (1590XX) e pacchetto HW più completo, ma in HOLD anti-repeat fino al 25/12.

### 2.2 Pedali dichiarati open, hardware non ancora verificato

| Progetto | Enclosure | Dimensioni | Stato verifica | Lane |
|---|---|---|---|---|
| Twiddle **ONE** | custom metal, faceplate acrilico intercambiabile | n.d. | Toolchain open e documentazione a livello scheda dichiarate; board file non trovati pubblicati, in sviluppo, prezzo/data non annunciati. Spec: 3 knob, 1 footswitch, true bypass analogico, USB-C audio/flash, NAM A2-Full FP32, dual-core 400 MHz, 32 MB RAM | HOLD · U4 I2 GH2 |
| Pedale **RP2350** (Ayan Shafqat) | custom, n.d. | n.d. | Dichiarato open HW+SW; repo e licenza non trovati pubblici. Spec giuste per delay: dual Cortex-M33 150 MHz, 520 KB SRAM, 8 MB PSRAM, 16 MB flash, stereo, USB audio class-compliant, batteria ricaricabile, 4 knob | HOLD · U4 I2 GH1 |

Finché schema/PCB/licenza non sono scaricabili, questi restano promesse: non vanno contati come hardware open source.

### 2.3 Componenti e analogico

| Elemento | Tipo / package | Dimensioni rilevanti | Valutazione |
|---|---|---|---|
| **SSI2100** (Sound Semiconductor) | BBD 512 stadi, SOP-8, clock driver TTL e VGG integrati | SOP-8; clock 1 kHz–oltre 2 MHz | Elimina chip di clock compagno e tensione legacy 14/15 V; tap intermedi in cascata per riverberi psicoacustici. Abbassa la soglia di una linea BBD analogica vera accanto al Seed. Evidenza anti-repeat solo soft (candidate pool analog). U4 I3 |
| **Vishay P9A** | Potenziometro pannello 9 mm, plastica conduttiva, sigillato IP67 | <5 mm dietro pannello; 1 kΩ–1 MΩ; vita rotazionale fino a 50k cicli | Campioni disponibili, lead time produzione ~15 settimane. Da confrontare con i Bourns PTV09A della revA1 se lo spazio enclosure stringe; non un ordine immediato. U4 I2 |
| Electra Classic (CC0) | Overdrive analogico, schema + 6 modifiche opzionali | enclosure n.d. | Valore nel metodo delle varianti sullo stesso stadio, non nel circuito in sé. U2 I3 |
| BEY-HAN HG | Overdrive high-gain MOSFET (2N7002 in posizione triodo) a 18 V, file scheda dichiarati | enclosure n.d. | Da verificare a livello file prima di qualsiasi riuso. U2 I2 |

---

## Sintesi e prossime mosse

1. **Soft/FW elegibili e forti:** reflecticon (studio tank storici), DriftStation (memoria condivisa tra modi), Echoa (reverb fuori dal feedback), ChowMatrix (albero di delay), Dragonfly/Freeverb3 (reference portabile). Insieme a ducking, tank modulato e degradazione tape nel feedback coprono il design space del multi-delay senza convoluzione.
2. **Hardware elegibile e forte:** Hothouse (nuovo stato CC BY-SA completo, 125B tre schede), bkshepherd 125B/1590B, FunBox; Seed3 Pedal Dev Kit come foundation reference senza enclosure.
3. **HOLD anti-repeat da non ripubblicare come scoperte:** sonido (fino al 27/12), TONE3000 (fino al 25/12), SuperDuper (fino all'08/01, salvo verifica meaningful update v0.21), OpenRig (fino al 14/01).
4. **Watch:** Twiddle ONE e pedale RP2350 — ricontrollare quando board file, repo e licenza saranno pubblici; solo allora entrano nella categoria hardware open.
5. Questo report è una review trasversale, non un digest di stream: non aggiorna `published-repo-log.csv` né l'indice anti-repeat. Se un progetto elegibile verrà pubblicato in un digest, va registrato lì con la sua data.
