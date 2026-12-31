# Daisy / Teensy Watch — 31 dicembre 2026

**Run:** 31/12/2026, Europe/Zurich. **Cutoff anti-repeat:** 01/12/2026. **Main di partenza:** `feef4b6f32eeb4595ecfe6aa9283a239005cbff` (SHA verificato prima del branch; il valore canonico completo è registrato nel commit base).

## Executive summary

Questa scansione ha trovato aggiornamenti sostanziali su entrambi gli ecosistemi. I contributi più utili sono:

1. **Flowerbox + Perennial/Lotus:** aggiornamento condiviso del framework e dei controlli fisici, con prove su Seed3 Pedal DevKit; i changelog v0.2.0/v2.0.0 sono presenti su main, ma non esistono ancora tag o BIN per queste versioni.
2. **Bonecrusher Rev2.1:** nuovo pacchetto di produzione per un pedale 125B con PCB, BOM, Gerber, STEP, drill template e firmware.
3. **Secret on Alchemy Lab v1.3.0:** nuovo target hardware e nuova release, ripetizione autorizzata del repository già pubblicato per Joy/Wish/Legio.
4. **ProgPedals / EARTHLING:** nuove risorse DSP per Daisy con sorgente effettivo e firmware distribuibile; utili come riferimenti, con alcune riserve di licenza.
5. **Teensy:** O_C-Phazerville v2.1-beta è una nuova release community con pipeline audio float32; Teensyduino 1.63 Beta #1 ha finalmente un changelog e un pacchetto verificabili.

Daisy Forum Projects & Examples non ha mostrato un nuovo topic qualificato dopo il 26 dicembre. La nuova superficie di discovery è **Daisy Community Garden**, con pagine di progetto, file binari e flashing guidato da browser: https://bell.daisy.audio/garden

## 1. Flowerbox v0.2.0 + pedal family

<badge>STRONG_PASS · aggiornamento materiale del 30 dicembre</badge>

- Framework: https://github.com/benjaminjnoack/flowerbox
- Perennial: https://github.com/benjaminjnoack/perennial
- Lotus: https://github.com/benjaminjnoack/lotus
- Daisy Driver: https://github.com/benjaminjnoack/daisy-driver
- Verb Garden: https://github.com/benjaminjnoack/verb-garden

Il core Flowerbox e i quattro firmware sono stati aggiornati il 30 dicembre. Il changelog del core è passato a **v0.2.0**; Perennial e Lotus dichiarano **v2.0.0**, Daisy Driver e Verb Garden **v1.1.0**. Sono versioni nel sorgente/changelog, non release GitHub: le release v1.0.0 e i relativi BIN restano gli artefatti pubblicati più recenti.

**Delta comune:** FSW1 ora commuta l'effetto/bypass; FSW2 gestisce il tap tempo. Il controllo è condiviso nel framework, non duplicato in ciascun effetto. La famiglia aggiunge inoltre un percorso più strutturato per test hardware, controllo remoto e misure.

**Perennial — commit 3b80cf9, 30 dicembre**
- Tre modalità delay: standard, analog/BBD-style e tape.
- Delay 40 ms–1 s; tap tempo fino a 2 s.
- Crossfade di circa 20 ms nei cambi di tempo.
- Test documentati: 55 pass, circa 11,8% CPU e nessun late block.
- Il nuovo mapping FSW1/FSW2 è stato flashato sul target J7; non è documentata una prova completa con chitarra/amplificatore.

**Lotus — commit 3545a52, 30 dicembre**
- Tape echo + plate Dattorro, con sei allpass diffuser in serie.
- Circa 582 kB di buffer SDRAM; elaborazione distribuita su 48 slice per evitare un tono spur di circa 1 kHz associato ai burst SDRAM.
- Test documentati: 52 pass, circa 38,4% CPU, nessun late block; prova in FX loop per oltre 30 minuti.
- Il firmware è mono: i due output del codec duplicano il segnale, non costituiscono una catena stereo indipendente.

**Framework e build**
- Flowerbox MIT; hardware base Seed3 Pedal DevKit con sorgenti KiCad, schematico e BOM sotto CERN-OHL-P-2.0: https://github.com/daisyaudio/Seed3-DevKit-Pedal
- Percorso documentato con submodule: clone ricorsivo, `make`, `make flash`, `make test`, `make cpu`; bench esterno con Analog Discovery 2.
- La scheda è una piattaforma pedal dedicata con 6 pot, 2 footswitch, 3 toggle, audio I/O, MIDI, expression e microSD; non è un target Daisy Field.

**Perché conta:** il valore maggiore non è soltanto nei singoli algoritmi. Flowerbox offre una separazione riutilizzabile fra BSP, core audio, controlli, test e bench. Il test harness e le misure AD2 sono un modello concreto da studiare per la nostra pipeline Multi-Delay.

**Adattamento:** portare il pattern di controllo FSW1/FSW2 e il test harness sul target Daisy Field, mantenendo il DSP indipendente dal BSP. Riutilizzare i test di delay-time transition, bypass, CPU e misure di rumore/risposta in frequenza.

**Caveat:** non esiste ancora un BIN v2.0.0/v0.2.0. Per provare il nuovo mapping bisogna compilare il main corrente con i submodule; non usare il vecchio BIN v1.0.0. Nessuna compatibilità Field dimostrata.

## 2. Bonecrusher Rev2.1 — hardware e firmware

<badge>STRONG_PASS · aggiornamento hardware</badge>

- Progetto: https://bell.daisy.audio/garden/xbbcxd
- Hardware base: Seed3 Pedal Dev Kit.
- Pacchetto di produzione Rev2.1 datato **11 dicembre 2026**.

Il progetto ora espone un set consistente di artefatti: PCB KiCad, BOM, centroid, Gerber, STEP, JLC production ZIP, drill template e artwork per enclosure 125B. Sono presenti un BIN da circa 171 kB e sette file Bell, inclusi il patch principale e il wrapper.

**Funzioni:** distorsione, pitch shift a quinta/ottava, EQ low/mid/high, noise gate e modulazione smooth/stepped. Due footswitch e due toggle separano bypass, pitch/mod e parametri secondari.

**Perché conta:** è un esempio concreto di passaggio da Seed3 Pedal DevKit a un pedale con pannello/enclosure e pacchetto di produzione, non soltanto un firmware demo.

**Adattamento:** studiare layout 125B, gestione dei controlli secondari, footswitch e integrazione di saturazione/pitch shift. Il progetto può essere un riferimento per la futura meccanica del Multi-Delay.

**Caveat hardware:** Garden dichiara MIT a livello di progetto. Il file schematico top-level è di soli 2 kB, mentre sono inclusi separatamente gli schematici Seed3 Pedal DevKit Rev1.x. Prima di ordinare PCB, verificare la gerarchia dei fogli e che il MIT copra esplicitamente anche i file hardware. Non sono pubblicate misure EMC, termiche o audio indipendenti.

## 3. Secret on Alchemy Lab v1.3.0

<badge>REF_PASS · material repeat autorizzato</badge>

- Repository già pubblicato: https://github.com/Eight4aWish/eurorack_daisy_patch_init
- Release: https://github.com/Eight4aWish/eurorack_daisy_patch_init/releases/tag/secret-v1.3.0
- Target: Hermetic Modular Alchemy Lab V2, con Daisy Seed2 DFM.

La release v1.3.0 del **17 dicembre** introduce un target hardware distinto da Legio e Patch.Init. Il BIN è circa 284,6 kB; il sorgente è nel subproject `daisy_chaos`, con Makefile e Alchemy SDK. Il flashing usa il bootloader Alchemy, non il normale percorso Daisy DFU.

**Delta:** 24 chaotic attractors, controllo TAME basato su delayed feedback per stabilizzare alcuni modelli, V/oct, X/Y CV e fine tune di ±2 semitoni intorno a C3. La release aggiunge anche una gestione LED più esplicita per i modelli che non possono essere “tamed”.

**Perché conta:** è un esempio concreto di controllo numerico di sistemi caotici e di porting di un core DSP verso un target Daisy-based non standard.

**Adattamento:** studiare TAME come sorgente di modulazione lenta/nonlineare per delay time o feedback, con limiti e test di stabilità separati.

**Anti-repeat:** il repository era già stato pubblicato per Wish e Joy/Legio. La ripetizione è autorizzata esclusivamente per il nuovo target Alchemy Lab V2 e la nuova release v1.3.0. Wish v1.1.0 era già nel log del 22 dicembre e non viene ripubblicato. Secret on Legio v1.1.0 cambia soltanto la mappatura LED, senza delta audio sufficiente.

## 4. ProgPedals — Warp and weft / Blooming Sparkles

<badge>REF_PASS · nuove distribuzioni Daisy Garden</badge>

- Warp and weft: https://bell.daisy.audio/garden/m58wmn
- Blooming Sparkles: https://bell.daisy.audio/garden/fdszrm
- Sorgente Pd: https://github.com/motekulo/progpedal_patches
- Documentazione Warp: https://www.progpedals.com.au/docs/software/patches/warp_weft/
- Documentazione Blooming: https://www.progpedals.com.au/docs/software/patches/blooming-sparkles/

Entrambi sono stati pubblicati nel Garden circa 15 giorni prima della scansione, con BIN da **152 kB** e **261 kB**. Target dichiarati: Seed3, Daisy Pod e Prog2; Pure Data/plugdata compilato tramite Heavy, SDRAM e Daisy bootloader v6.4.

- **Warp and weft:** tap-tempo delay che registra un buffer da 1–4 beat e lo riproduce a velocità variabile, avanti o reverse.
- **Blooming Sparkles:** filter bank → allpass chain → buffer di playback modulato a velocità e direzione variabili; reverb con “sonic bloom”.

**Adattamento:** Warp offre un riferimento per beat-sync, reverse e variable-speed delay head; Blooming per buffer modulato e strutture allpass nel percorso wet.

**Caveat:** le pagine Garden dichiarano MIT, ma il repository GitHub non espone un file LICENSE. Trattare il sorgente Pd come riferimento finché la licenza del repository non è chiarita. Non sono pubblicate misure CPU o test hardware riproducibili.

## 5. EARTHLING / CompletedFX — libreria di effetti DaisyDuino

<badge>REF_PASS · nuovo progetto community</badge>

- Garden: https://bell.daisy.audio/garden/jhjjkq
- Repository: https://github.com/VeePedalDude/CompletedFX

Repository aggiornato il **21 dicembre 2026**. Il README dichiara 41 sketch su 100 previsti; l'autore indica circa 26 effetti completi e pubblicati. Licenza MIT, Arduino/DaisyDuino, target PedalPCB Terrarium.

Due esempi particolarmente rilevanti:
- **Musica Mundana:** delay ring multi-stage, due letture per stadio, allpass blend, grain delay, freeze/purge e transizioni di tempo.
- **CemeteryDelay:** due linee delay con cross-feedback, pattern di 24 echi, grain delay e quattro modalità di routing.

**Adattamento:** usare gli algoritmi come sorgente di idee per feedback routing, grain e cross-delay; ricompilare e misurare sul Daisy Field prima di considerarli pronti.

**Caveat:** nessun hardware design nel repository, nessun CI o benchmark CPU verificato; build manuale via Arduino IDE/DaisyDuino. Il target Terrarium è una piattaforma hardware commerciale.

## 6. Ethereal Delay — Bell / Seed3 Desktop Dev Kit

<badge>REF_PASS · nuovo esempio community</badge>

- Garden: https://bell.daisy.audio/garden/69w7ms
- Hardware: https://github.com/daisyaudio/Seed3-DevKit-Desktop
- Documentazione hardware: https://docs.daisy.audio/product/Seed3-Desktop-Dev-Kit/

La pagina Garden, pubblicata circa nove giorni prima della scansione, contiene un BIN da **146 kB** e cinque file Bell. Licenza MIT del progetto. Il segnale viene trasposto di **+5 semitoni a ogni repeat**, con pitch shifter nel feedback; chorus prima e reverb dopo.

**Adattamento:** prototipo di una modalità pitch-shifted feedback nel Multi-Delay. Va verificato il guadagno di loop e la crescita spettrale prima di aumentare il numero di repeat.

**Hardware:** Desktop Dev Kit con controlli fisici, stereo I/O, MIDI, SD, headphone e CV/gate. Il repository hardware documenta schematico, KiCad e BOM sotto CERN-OHL-P-2.0; il README del repository è la fonte di licenza da seguire. Bell è ancora una piattaforma in evoluzione; non sono disponibili benchmark C++ o misure real-time indipendenti.

## 7. Teensy

### O_C-Phazerville v2.1-beta

- Release: https://github.com/djphazer/O_C-Phazerville/releases/tag/v2.1-beta
- Repository: https://github.com/djphazer/O_C-Phazerville

Release del **19 dicembre** per Teensy 4.1/O.R.N.8. Delta dichiarato: pipeline audio interna float32, priorità del task audio rispetto al CV, ring buffer CV con latenza massima dichiarata di circa 3,6 ms, framebuffer 4× e nuovi applet Braids 5-voice, Cloudverb, Looper e brickwall limiter.

Build documentata con PlatformIO, ambiente T41_audio e upload Teensy. Release HEX disponibile.

**Adattamento:** studiare la politica di scheduling audio/CV e la gestione del buffer CV per proteggere il callback audio da burst di controllo.

**Caveat:** non è stato trovato un LICENSE esplicito nel repository; reference architetturale soltanto, niente copia del codice finché la licenza non è chiarita. Target Eurorack, non standalone.

### FOUNDATION_UPDATE — Teensyduino 1.63 Beta #1

- Thread PJRC: https://forum.pjrc.com/index.php?threads/teensyduino-1-63-beta-1.78231/
- Download/history: https://www.pjrc.com/teensy/td_download.html

Il corpo dell'annuncio e il pacchetto beta sono ora recuperabili. Novità verificate: debugger sperimentale per Teensy 4.1, supporto fino a 24 MB PSRAM e correzione del bus stall con doppia PSRAM su FlexSPI2. Non è emersa una modifica specifica alla Audio Library. Beta, non baseline di produzione.

## 8. Non promossi / anti-repeat

| Lead | Decisione |
|---|---|
| Atolla / Qu-Bit Nautilus | HOLD: firmware binario e manuale, ma nessun sorgente o licenza verificabile; interessante resonator a otto delay line, non riutilizzabile come codice. |
| DaisyCloudSeed / DaisyBouquet | HOLD: tag del 29 dicembre, ma licenza root non trovata e nessun asset firmware/build verificato. |
| PJRC 8x8/16x16 | HOLD: nuovo Q&A su stack di sette board e carico delle pull-up I²C; nessuna nuova revisione PCB o prova di lunga durata. |
| Slicer Bomber / Super 16 Phaser | Soppressi: progetti storici ripubblicati nel Garden, senza delta firmware verificato. |
| Wish v1.1.0 | Soppressa: già pubblicata il 22 dicembre. |
| Secret on Legio v1.1.0 | Soppressa: delta soltanto LED/UI, nessuna modifica audio significativa. |
| Nebulae Granular Looper | Soppressa: ultimo commit verificato 23 settembre, fuori finestra e senza delta recente. |

## Audit della ricerca

- Daisy forum Projects & Examples, Daisy Garden, PJRC Audio Projects, forum PJRC generale, GitHub release/commit e pagine hardware ufficiali controllati separatamente.
- Exa Search e Fetch hanno funzionato; non è stata trovata una skill Exa dedicata nell'elenco delle skill installate.
- Oltre 30 lead/candidati triagiati. Le date dei listing Garden sono state separate dalle date dei tag/commit; i changelog v0.2.0/v2.0.0 non sono stati presentati come release perché mancano tag e BIN corrispondenti.
- Anti-repeat: il solo repository ripetuto in modo esplicito è Eight4aWish, per il nuovo target Alchemy Lab V2 e la release v1.3.0. Wish v1.1.0 e le modifiche LED-only sono state soppresse.

## TL;DR

- **Flowerbox / Perennial / Lotus:** aggiornamento condiviso del 30 dicembre; FSW1 effetto/bypass, FSW2 tap tempo, test hardware documentati e bench AD2. È il riferimento più utile per architettura e validazione del Custom Pedals Multi-Delay. I nuovi tag/BIN v2.0.0 non sono ancora pubblicati.
- **Bonecrusher Rev2.1:** pacchetto 125B con PCB, BOM, Gerber, STEP, produzione JLC e Bell firmware; progetto MIT, ma verificare gerarchia dello schematico e ambito della licenza hardware.
- **Secret Alchemy Lab v1.3.0:** nuovo target Daisy Seed2 DFM e firmware con 24 attrattori/TAME; ripetizione autorizzata per nuovo hardware target e release.
- **ProgPedals, EARTHLING ed Ethereal Delay:** sorgenti/patch utili per reverse/variable-speed delay, granular/cross-feedback e pitch-shifted feedback; licenze e benchmark non uniformi.
- **Teensy:** O_C-Phazerville v2.1-beta offre una pipeline float32 e scheduling audio-priority, ma licenza non verificata. Teensyduino 1.63 Beta #1 aggiunge debugger e supporto PSRAM, senza delta Audio Library verificato.
- **Persistenza GitHub:** PR e verifica post-merge da completare; nessun merge o test hardware viene dichiarato in anticipo.
