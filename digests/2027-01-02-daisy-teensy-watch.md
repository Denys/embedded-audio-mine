# Daisy / Teensy Watch — 2 gennaio 2027

**Run locale:** 02/01/2027, Europe/Zurich. **Cutoff anti-repeat:** 03/12/2026. **Main di partenza:** `d0cbde57ac163d2b67dccb0e5c9c57652ed77b56`.

## Executive summary

Un aggiornamento qualificato: **PZD Daisy Pod Groovebox v4.3.6**, release pubblicata il 31 dicembre 2026. Il delta è materiale rispetto al precedente alert PZD v4.3.5 del 30 dicembre: nuovo trasporto tape-style a livello dell'intero progetto e loop audio estesi a 38,4 secondi.

La release era già pubblica durante la scansione del 1 gennaio, ma non era entrata nel digest precedente. La recupero esplicitamente come repeat materiale, non come release odierna. Nessun secondo candidato ha superato il gate.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza è stata inferita. Esecuzione schedulata non-interattiva: questionario non allegato.

## 1. PZD Daisy Pod Groovebox v4.3.6 — tape transport e loop da 38,4 s

**Lane: STRONG_PASS · repeat materiale autorizzato**

- [Repository](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox)
- [Release v4.3.6](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/releases/tag/v4.3.6)
- [Commit f854edc](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/commit/f854edca3a281ee815d76e509e5a027a94fcfd60) — 31/12/2026 08:24:06 UTC
- [TapeReel implementation](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/tape_reel.h)
- [Looper buffer/playhead](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/looper_layer.h)
- [Audio callback and SDRAM allocation](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/main.cpp)
- [Performance format and migration](https://github.com/Peteranthony1st/PZD-Daisy-Pod-Groovebox/blob/v4.3.6/src/performance_store.cpp)

### Delta verificato

**Trasporto tape-style sull'intero progetto**

- Global Speed ora va da −12 a +12 semitoni, quindi da 0,5× a 2×.
- L'encoder esegue scrub continuo; B1 afferra/rilascia il nastro, B1 tenuto riavvolge e B2 tenuto avanza rapidamente.
- La variazione di velocità coinvolge loop audio, MIDI, motori di sintesi e clock: il progetto si muove come un unico trasporto.
- `src/tape_reel.h` implementa un modello block-rate con componente motore e componente manuale. Parametri dichiarati nel sorgente: transizione motore 0,35 s, winding 4×, 75 ms di nastro per detent, smoothing manuale 70 ms, presa del motore 60 ms e hold 200 ms.
- Il cambio di velocità non è time-stretching: pitch e durata cambiano insieme, come su un registratore a nastro.

**Loop più lunghi e memoria**

- Ogni traccia audio arriva a 38,4 s a 48 kHz, stereo, 16 bit.
- `main.cpp` usa buffer SDRAM `int16_t` da 1.843.200 campioni per canale e quattro layer. Solo i buffer principali occupano circa **28,1 MiB**; il backup Undo condiviso aggiunge circa **7,0 MiB**.
- La conversione da float a 16 bit permette di raddoppiare la durata mantenendo il budget dei buffer precedente.
- `looper_layer.h` usa un playhead `double`: oltre 2²⁰ campioni, un float perde risoluzione frazionaria e può far slittare un loop rispetto al beat a velocità prossime a 1×.
- Il formato performance v18 memorizza i buffer 16 bit; i salvataggi v11–v17 in float vengono convertiti in lettura. Firmware precedenti rifiutano i file v18.

### Build, flash e hardware

- Target documentato: **Daisy Pod / STM32H750**, non Daisy Field.
- Il Pod usa SDRAM per loop ed effetti, QSPI esterna per il firmware e microSD FAT32 per performance e sample.
- Build: clone con submodules, compilazione di libDaisy e DaisySP/DaisySP-LGPL, quindi `make` in `src/`.
- Flash: `main.bin` via USB virtual drive o SD FAT32 con bootloader v6.4; il release include anche il bootloader.
- Asset verificati nella release: `main.bin` 1,5 MB; `sdcard-template.zip` 36,9 MB; bootloader 127,1 kB; editor, manuali e STL del case.

### Perché vale la pena

Il valore più alto per il nostro Custom Pedals Multi-Delay non è copiare il firmware, ma studiare:

1. **Tape feedback/read-head control:** una variazione continua di velocità che cambia il pitch degli echi, con scrub e arresto controllato.
2. **Smoothing e trasporto:** separazione tra velocità del motore e intervento manuale, aggiornata a blocchi e con transizioni finite.
3. **Precisione del playhead:** uso di coordinate frazionarie in double quando il buffer e la durata rendono insufficiente la precisione float.
4. **Budget memoria:** 16-bit SDRAM e backup condiviso sono un riferimento per loop lunghi, ma vanno ricalcolati sul layout e sulle risorse reali del Daisy Field.

### Caveat

- La release è marcata dall'autore come **in active testing**. Non ho eseguito build, flash o ascolto sul Pod; non esiste una replica indipendente del nuovo trasporto.
- Licenza effettiva: **PolyForm Noncommercial 1.0.0**. L'autore consente di vendere la musica prodotta, ma l'uso commerciale del firmware/codice o la vendita di hardware che lo esegue richiedono una licenza separata. Non è una base da copiare direttamente in un prodotto commerciale.
- Nessuna compatibilità Daisy Field dichiarata o verificata.

## Candidati controllati ma non promossi

- **Corrode / altstrument:** l'indice [Recent versions](https://altstrument.org/recent) mostra `master @ f44bc17` datato 1 gennaio 2027. La pagina del progetto [Corrode](https://altstrument.org/firmware/electrosmith-daisy-patch/corrode) continua però a riportare `master @ 71077a4` del 6 febbraio 2026. Il riferimento breve non è stato riconciliato con il repository canonico; nessun aggiornamento viene accettato sulla sola base dell'indice.
- **Daisy Projects & Examples:** la categoria mostra ancora OndaKit del 26 dicembre come primo topic rilevante; il Daisy Seed 3 USB Audio Toy è già pubblicato dal 23 dicembre e non ha un nuovo delta verificato.
- **PJRC Audio Projects:** ricerca separata eseguita; il fetch diretto della sezione ha restituito HTTP 403. Il thread generale “Merry Christmas” annuncia una futura beta con una nuova funzione, ma non ne specifica ancora il contenuto e non è un artefatto Audio Projects.
- **MusicBrain:** nessuna release successiva a v0.5.136 verificata.
- **DaisyFX, DaisyBench, Flowerbox, Bonecrusher e ProgPedals:** nessun delta successivo alle rispettive pubblicazioni che superi la soglia.

## Search audit

- Profilo: `daily_broad`; ricerca con overlap dal 31/12/2026.
- Domini consultati: 9+ tra community.daisy.audio, forum.pjrc.com, github.com, musicbrain.nl, altstrument.org, reverbose.com, bell.daisy.audio, daisy.audio e siti di progetto.
- Classi: forum specialistici, repository/commit/release, project index alternativi, pagine di progetto e documentazione hardware.
- Famiglie query: Daisy Projects/Examples; PJRC Audio Projects; release/commit GitHub; indici firmware e host alternativi; verifica source/build/licenza.
- Candidate pool: 13 lead plausibili; un solo aggiornamento promosso.
- Registry: aggiornate le pagine dinamiche Daisy/PJRC, PZD e altstrument; aggiunta la release v4.3.6 e registrata la discrepanza Corrode.
- Limite: accesso diretto PJRC Audio Projects HTTP 403; nessuna assenza di risultati è dedotta dal solo listing.
- Stop rule: corsie Daisy forum, PJRC e alternative-index completate; gli altri lead erano già pubblicati, non aggiornati o senza artefatto verificabile.

## Prompt improvement for next run

- Ricontrollare direttamente le release dei repository pubblicati di recente: questo recupera delta sostanziali che una ricerca ampia può perdere.
- Un hash breve mostrato da un indice alternativo non basta: riconciliare sempre commit e repository canonico.
- Tenere separati sorgente compilabile, release flashabile, test host e validazione fisica.

## GitHub persistence

PR #99 è stato squash-merged nel main con commit `c5ad46afb5e8e7c9116b42be295126c5a8fd4c07`. Dopo il merge, main è stato sincronizzato e il digest, i due tracker, l'anti-repeat index, il source registry e il prompt state sono stati riletti dal branch principale. La verifica post-merge del contenuto è completata. Nessun CI era configurato.

## TL;DR

- **PZD v4.3.6:** tape vari-speed/scrub/rewind/fast-forward sull'intero progetto; release 31/12/2026, commit `f854edc`.
- **Loop:** 38,4 s stereo a 48 kHz con buffer SDRAM 16 bit e playhead double; riferimento utile per tape delay e memoria, non una prova di compatibilità Field.
- **Riuso migliore:** studiare `TapeReel` e la gestione del trasporto block-rate per un feedback delay a velocità variabile.
- **Limiti:** release in active testing, nessuna replica hardware indipendente; PolyForm Noncommercial vieta il riuso commerciale del codice senza permesso.
- **GitHub:** [PR #99](https://github.com/Denys/embedded-audio-mine/pull/99) merged; main sincronizzato e verificato a `c5ad46af`.
