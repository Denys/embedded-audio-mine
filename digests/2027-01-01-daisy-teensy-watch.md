# Daisy / Teensy Watch — 1 gennaio 2027

**Run:** 01/01/2027, Europe/Zurich. **Cutoff anti-repeat:** 02/12/2026. **Main di partenza:** `e8fd13003bbe5436d8e84a202c585de91e50cb98`.

## Executive summary

Un aggiornamento qualificato: **MusicBrain firmware v0.5.134–v0.5.136**, tre release Teensy 4.1 pubblicate dopo la scansione del 30 dicembre. Il delta è sostanziale: sampler round-robin/choke groups, string synthesis estesa a 20 Hz e nuovo modulo STRUM con sample bank per chitarra e basso.

È una ripetizione autorizzata: MusicBrain era già stato pubblicato il 30 dicembre per v0.5.130–.132; le tre release successive aggiungono funzionalità DSP e musicali indipendenti. Nessun altro candidato ha superato il gate di novità e artefatti.

## Previous questionnaire feedback applied

Nessuna risposta esplicita registrata; nessuna preferenza è stata inferita. Questionario non allegato in questa esecuzione schedulata non-interattiva.

## 1. MusicBrain v0.5.134–v0.5.136 — sampler, Karplus–Strong e STRUM

**Lane: PASS · repeat materiale autorizzato**

- [Repository](https://github.com/MarkWestbroek/MusicBrain)
- [Release index](https://musicbrain.nl/releases)
- [v0.5.134 — sampler drum kit](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.134) · commit `b23f3ee` · pubblicata 30 dicembre 2026, 19:01 UTC.
- [v0.5.135 — string fino a 20 Hz](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.135) · commit `1f84304` · pubblicata 31 dicembre 2026, 19:06 UTC.
- [v0.5.136 — STRUM e sample bank chitarra/basso](https://github.com/MarkWestbroek/MusicBrain/releases/tag/fw-0.5.136) · commit `8360e3f` · pubblicata 31 dicembre 2026, 19:29 UTC.

**Nota sulla distribuzione:** al momento della verifica, `musicbrain.nl/releases` elenca .134 ma non ancora .135/.136. I due tag GitHub sono però release pubblicate, con timestamp e asset HEX propri; non ho dedotto la release dalla sola data d'indicizzazione.

### Delta verificato

**v0.5.134 — round-robin e choke groups nel sampler**

- Le zone sampler supportano round-robin per alternare campioni su note/velocity sovrapposte e choke groups per interrompere altre voci dello stesso gruppo, ad esempio hi-hat aperto/chiuso.
- Entrambe le funzioni sono codificate nel campo `loopMode`: bit 4–6 = choke group, bit 7 = round-robin. Il formato bank resta v2; i bank precedenti con questi bit a zero mantengono il comportamento precedente.
- Bank 31 MuldjordKit: 135 campioni stereo, 3–6 velocity layers per tamburo, circa 40 MB. La release mantiene il bank come asset separato, non nel Git tree.
- Il firmware compila, ma le note di release dicono esplicitamente che non è stato flashato né misurato su Teensy. Il cache head dichiarato è circa 12 MB di PSRAM; il fit effettivo sul target resta aperto.

**v0.5.135 — Karplus–Strong con estensione di registro**

- La Teensy Audio Library usa una delay line di 536 campioni per la string, con limite inferiore pratico di circa 82 Hz.
- MusicBrain introduce `KarplusStream.h` con 2205 campioni, portando il limite dichiarato a 20 Hz. Costo aggiuntivo: circa 3,3 kB per string.
- La lettura di pitch e gate viene allineata al confine del blocco. Il bug di lettura a metà blocco era osservato nel simulatore/bounce, non sul Teensy.
- Test WASM dedicato per note 36, 31, 28 e 24. Il firmware compila, ma non è stato misurato sul Teensy.

**v0.5.136 — nuovo modulo STRUM**

- Nuovo `tp_mmb_strum`, otto celle, tra MIDI-IN e una sorgente polifonica.
- Un accordo ricevuto insieme viene serializzato in una pennata: ordine basso→alto, alto→basso o alternato; Spread regola il tempo tra note. Le note entro 6 ms sono raggruppate e la pennata inizia dopo 6 ms.
- Bank 37: funkgitaar campionata, con dead/staccato/sustain selezionati per velocity. Bank 38: basso a cinque corde con dead/pluck layers.
- Il sorgente firmware è in [StrumModule.h](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.136/firmware/app-modular-brain/src/StrumModule.h); il simulatore usa la stessa classe tramite [strum_wasm.cc](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.136/tools/mmb-wasm/strum_wasm.cc).
- Conversione bank riproducibile con [guitar-to-mmbs.mjs](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.136/tools/mmb-wasm/guitar-to-mmbs.mjs). Test `wasmStrum` e `guitarBanks`; il bounce conferma la sequenza down/up e 6 ms per corda. Non è stato ascoltato né misurato sul Teensy.

### Build, flash e hardware

- Target: Teensy 4.1 con PSRAM.
- [PlatformIO configuration](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.136/firmware/app-modular-brain/platformio.ini): `board=teensy41`, `platform=teensy@5.1.0`, framework Arduino.
- Ogni release pubblica un HEX da 5,5 MB; .134 include inoltre l'asset separato `banks` da circa 40 MB. Flash con PJRC Teensy Loader oppure dall'editor MusicBrain → Teensy → Firmware.
- Il progetto usa USB audio; non è documentata un'uscita analogica standalone. I sample bank richiedono microSD e PSRAM.

### Licenze e caveat

- **Discrepanza da non ignorare:** il file radice [LICENSE](https://github.com/MarkWestbroek/MusicBrain/blob/fw-0.5.136/LICENSE) contiene EUPL v1.2, mentre i metadati GitHub e il README dichiarano MIT. Fino a chiarimento dell'autore, trattare il codice come EUPL e non importarlo in un prodotto proprietario assumendo MIT.
- Le sample bank Karoryfer per chitarra/basso sono CC0; il MuldjordKit è CC BY 4.0 e richiede attribuzione per la redistribuzione del bank derivato.
- Le note di release non dichiarano test audio/flash su Teensy. Non sono pubblicati benchmark CPU o misure di latenza end-to-end. Il cache di circa 12 MB del drum bank non è ancora confermato sul dispositivo.

### Perché vale la pena

Il delta più riutilizzabile non è un effetto pronto da copiare, ma tre pattern concreti:

1. **Sampler semantics:** round-robin e choke groups in un campo di metadati per-zone, mantenendo il formato bank retrocompatibile.
2. **Block-boundary control:** acquisire pitch/gate in un punto deterministico del blocco evita eventi incoerenti tra simulator e firmware.
3. **DSP parity:** la stessa classe C++ viene eseguita dal firmware e dal wrapper WASM; i test di comportamento possono girare senza hardware prima della verifica real-time.

### Adattamento al Custom Pedals Multi-Delay / Daisy Field

- Il pattern di test C++/WASM è il più interessante: isolare kernel e comportamento dai wrapper hardware, poi aggiungere test target sul Field.
- Il principio di aggiornamento pitch/gate a confine di blocco è utile per i controlli discreti e i cambi di tempo del delay, purché non introduca jitter nel feedback loop.
- Round-robin/choke groups sono pertinenti solo se aggiungiamo un sampler o trigger audio; non sono necessari al delay core.
- STRUM è un riferimento per event scheduling/MIDI e non un algoritmo direttamente portabile nel Multi-Delay.
- Nessuna compatibilità Daisy Field è dimostrata: MusicBrain è Teensy 4.1/PSRAM e USB audio.

## Candidati controllati ma non promossi

- **Daisy forum Projects & Examples:** il topic più recente rilevante è OndaKit del 26 dicembre; il topic PCA9685/plugdata del 31 dicembre è una richiesta di supporto, senza nuovo firmware o hardware pubblicato. Nessun nuovo progetto qualificato.
- **PJRC Audio Projects:** l'attività recente su “Updated 8x8 and 16x16 audio” e “USB interface for multi channel outputs, not just stereo” riporta thread preesistenti; non è emerso un nuovo commit, firmware asset o PCB revision verificabile. Nessun nuovo aggiornamento Teensy Audio Library.
- **Bad Tape:** il thread PedalPCB riporta il progetto già noto; v5.0.0 risale al 19 dicembre e non è un delta successivo alla scansione del 31 dicembre.
- **Corpsesoniq:** hardware repo e forum post risalgono al 17 dicembre; nessun aggiornamento firmware/hardware successivo verificato in questa finestra.
- **Teensyduino 1.63 Beta #1:** resta FOUNDATION_UPDATE/watch già individuato nella scansione precedente; nessun nuovo delta Audio Library verificato.

## Search audit

- Profilo: `daily_broad`; ricerca con overlap dalla scansione del 31 dicembre.
- Data locale: 2027-01-01; cutoff 30 giorni: 2026-12-02.
- Domini: 8 (community.daisy.audio, forum.pjrc.com, github.com, musicbrain.nl, forum.pedalpcb.com, bell.daisy.audio, pjrc.com, altstrument.org); 7 non-GitHub.
- Classi: forum specialistici, repository/release host, project release hub, vendor/project pages, alternative firmware index.
- Famiglie query: Daisy forum Projects/Examples; PJRC Audio Projects; GitHub release/commit e ricerca source-level; cross-check dei progetti già pubblicati e dei relativi delta.
- Candidate pool: 10 lead plausibili; un solo repository promosso per tre release materialmente nuove.
- Registry: 3 nuove righe per i tag .134/.135/.136; 8 righe dinamiche preesistenti revalidate (MusicBrain, Daisy Projects/Examples e PJRC Audio Projects). Nessun nuovo URL hub generalista necessario.
- Fonti aggiornate: MusicBrain repository/release index e tre release tag; Daisy Projects & Examples e PJRC Audio Projects revalidati.
- Skill Exa dedicata: non presente nell'elenco skill; Exa Search e Fetch hanno funzionato.
- Pagine bloccate/mosse/morte nuove: nessuna. La pagina forum PJRC restituisce listing e attività recente, ma il corpo dei thread resta parzialmente recuperabile; nessun alert è basato sul solo timestamp del listing.
- Stop rule: una corsia indipendente aggiuntiva su Daisy forum/PJRC e una su progetti PedalPCB non hanno prodotto un secondo candidato con delta successivo alla scansione del 31 dicembre.

## Prompt improvement for next run

- Correggere la gerarchia di verifica licenza: leggere il file LICENSE radice e gli header prima di riportare il badge GitHub o la dichiarazione README. Se divergono, registrare il conflitto e sospendere il riuso diretto.
- Separare sempre test simulator/bounce da build, flash, ascolto e misura sul target; nessun risultato WASM viene promosso a validazione real-time Teensy.
- Recheck MusicBrain solo per nuove release, nuovi target o misure hardware che chiudano il limite PSRAM/CPU; non ripetere il riepilogo .134–.136.

## GitHub persistence

PR [#96](https://github.com/Denys/embedded-audio-mine/pull/96) merged con squash; merge commit `e596773576eb4fba082b798f176c48a0a7a9f960`. Main è stato sincronizzato e verificato allo stesso SHA; i sei file modificati sono stati riletti e i CSV hanno superato il controllo di conteggio colonne. Nessun CI configurato. Nessun build, flash o test hardware è stato eseguito dal monitor.

## TL;DR

- **MusicBrain v0.5.134:** sampler round-robin/choke groups retrocompatibili; MuldjordKit 135 sample stereo e circa 40 MB, con fit PSRAM ancora da verificare.
- **v0.5.135:** Karplus–Strong esteso da 82 Hz a 20 Hz con 2205 campioni; pitch/gate campionati al confine del blocco.
- **v0.5.136:** STRUM a otto celle, pennata up/down/alternata e bank chitarra/basso; bounce e test WASM, ma niente flash/ascolto/CPU su Teensy.
- **Riuso migliore:** C++ kernel condiviso firmware/WASM e test di comportamento; per Multi-Delay, studiare block-boundary control e mantenere il feedback path deterministico.
- **Blocco principale:** LICENSE EUPL 1.2 contro README/metadati MIT; non assumere MIT. Il bank MuldjordKit è CC BY 4.0.
- **GitHub:** digest e stato anti-repeat in PR; merge e verifica main non ancora eseguiti al momento della stesura.