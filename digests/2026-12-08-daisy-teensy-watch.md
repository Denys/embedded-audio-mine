# Daisy / Teensy Watch — 2026-12-08

## Executive summary

Un solo aggiornamento supera la soglia: **hpwxf/Alambic v0.8.0**, firmware Rust per Ornament & Crime su Teensy 4.0. La release del 7 dicembre unisce asset flashabili, un percorso di build e flash riproducibile, un core DSP condiviso fra hardware, simulatori e VCV Rack, e una checklist di validazione su modulo reale. La qualità resta più importante del numero: Pollen è arrivato al primo boot ma non a un firmware audio completo distribuibile; DaisyVizz e DaisyMultichannel mostrano delta DSP rilevanti ma restano senza licenza esplicita.

Data di esecuzione: **2026-12-08** (Europe/Zurich); cutoff anti-repeat: **2026-11-08**; overlap dalla scansione precedente: **2026-12-07**.

## Previous questionnaire feedback applied

None recorded. Nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; README, AGENTS, regole, stato, tracker, digest recente e storia Codex-weekly verificati sul `main` a `d776f47`.
- **Superfici distinte:** forum Electro-Smith Daisy Projects/Examples; PJRC/Teensy Audio Projects e thread correlati; release e commit GitHub; Codeberg, SourceHut, Altstrument, Reverbose, FW Radar, siti personali e pagine progetto emerse.
- **Copertura:** 190 slot Exa in tre batch indipendenti; almeno 10 domini, quattro classi di fonte e tre famiglie di query; più della metà delle superfici non era GitHub. Sono stati ispezionati 77 commit recenti unici e almeno 12 candidati plausibili.
- **Famiglie di query:** host/forum specifici; release/commit/asset e build; architettura DSP, lineage e host alternativi.
- **Data degli eventi:** fissata su release, commit e pagine primarie. Reply, listing, data dell'indice e pubblicazione del riepilogo Reverbose non sono stati trattati come data del firmware.
- **Registry:** aggiunti il repository Alambic e l'indice settimanale Reverbose; nessuna pagina dinamica preesistente era scaduta per la revalidazione.
- **Stop rule:** dopo Alambic, due batch indipendenti consecutivi non hanno prodotto un altro candidato serio nuovo e qualificabile.
- **Accesso:** Exa disponibile senza reconnect o rate limit.

## 1. hpwxf/Alambic v0.8.0 — STRONG_PASS

- **Evento verificato:** release [v0.8.0](https://github.com/hpwxf/Alambic/releases/tag/v0.8.0) pubblicata il **2026-12-07 01:10:19 UTC**, commit [805ae323](https://github.com/hpwxf/Alambic/commit/805ae3231c911d93d94658a25e6a94964b400cfa) del **2026-12-07 01:08:07 UTC**.
- **Cosa cambia:** aggiunge **ACIDITY**, voce TB-303-style con oscillatori PolyBLEP, ladder a diodi, envelope/VCA, accent, slide e drive; **ENTROPIC**, generatore di rumore con 17 algoritmi, filtri risonanti, bitcrusher, envelope e spettro; **RECORDER**, registratore CV/gate in 256 KiB OCRAM; **MELODY**, **NOTES/RHYTHM**, routing interno, otto patch in flash, trigger delay 0–31 ms e accelerazione encoder. Il simulatore browser ora produce audio Web Audio e include demo.
- **Implementazione:** un unico `oc-core` deterministico serve firmware Teensy, simulatore nativo, browser e plugin VCV Rack 2. Il RECORDER dichiara circa 65 s per due voci a 1 kHz o oltre 21 minuti per una voce a 100 Hz. Build: `cargo xtask build`, `size`, `hex`, `flash`; target `thumbv7em-none-eabihf`.
- **Asset:** quattro immagini ELF/HEX per SH1106/SSD1306/SSD1309, circa 891,3 KB per HEX e 5,0 MB per ELF, più `SHA256SUMS`. Il browser flasher e la probe USB validano l'immagine prima dell'upload e supportano salvataggio/ripristino patch.
- **Hardware/elettronica:** Teensy 4.0 / NXP i.MX RT1062 su modulo TLM Ornament & Crime. Il DAC8565 4×16 bit è pilotato via DMA a 47.619 Hz; l'autore registra accuratezza DAC entro circa 3 mV e ingressi CV entro circa 20 mV. La checklist Level 9 copre OLED, USB log/probe, encoder e pulsanti, CV/gate I/O, calibrazione, settings flash e percorso audio.
- **Perché vale l'esame:** è un riferimento raro in cui test, simulazione, browser tooling, persistenza e target condividono lo stesso core senza sacrificare asset flashabili e verifica su hardware.
- **Adattamento al Custom Pedals Multi-Delay:** estrarre il pattern “core deterministico + shell target” per eseguire la stessa rete di delay su host, browser e hardware; riusare image gate, probe, patch in flash e livelli di test. Il **Daisy Field** è solo il target di riferimento per un futuro port: Alambic non contiene build, mapping o prova Field, quindi non viene dichiarata compatibilità.
- **Caveat:** nessuna prova indipendente; update simultaneo DAC8565 ancora non verificato, ingressi limitati a circa 20 mV, checklist VCV non completa e nessun boot smoke Renode. Il workspace dichiara `MIT OR Apache-2.0`, ma non è stato trovato un file LICENSE/COPYING root: licenza chiara nei manifest, packaging incompleto.
- **Fonti primarie:** [repository](https://github.com/hpwxf/Alambic), [release v0.8.0](https://github.com/hpwxf/Alambic/releases/tag/v0.8.0), [README](https://github.com/hpwxf/Alambic/blob/v0.8.0/README.md), [Cargo workspace](https://github.com/hpwxf/Alambic/blob/v0.8.0/Cargo.toml), [TESTING.md](https://github.com/hpwxf/Alambic/blob/v0.8.0/TESTING.md), [hardware notes](https://github.com/hpwxf/Alambic/blob/v0.8.0/docs/hardware.md).

## HOLD / watchlist

- **liamjames/Pollen:** commit [e887356](https://github.com/liamjames/Pollen/commit/e88735693b8a4c14cb0ca06a845b829814d52645) verifica il primo boot su dsp.coffee Kali Patch SM e [a123352](https://github.com/liamjames/Pollen/commit/a123352fbb73950a13aa50873131ab8d52e74a74) aggiunge UI, meter seqlock, scope SPSC e test; resta PolyForm Noncommercial e senza immagine o milestone audio completa.
- **JaysonDirkz/DaisyVizz:** i commit [f2d524b0](https://github.com/JaysonDirkz/DaisyVizz/commit/f2d524b0), [97318ec6](https://github.com/JaysonDirkz/DaisyVizz/commit/97318ec6) e [4d634333](https://github.com/JaysonDirkz/DaisyVizz/commit/4d634333) aggiungono compiler islands, kernel a blocchi più veloci e delay esatto nei loop; nessuna licenza esplicita e nessuna validazione indipendente su target.
- **JaysonDirkz/DaisyMultichannel:** segue il protocollo DaisyVizz ma resta senza licenza e senza validazione indipendente del target 10×10.
- **rainybit-code/spore:** ultimo commit canonico del 25 ottobre, fuori dalla finestra.
- **kniajevich/p4-teensy-audio:** commit rilevante del 9 novembre, fuori dall'overlap del 7–8 dicembre.
- **hjanetzek/cynthian / MicroDexed-touch ports:** ultimo evento primario del 4 novembre; il build Teensy 4.1 è dichiarato ma non ancora provato su Teensy reale.
- **Forum Daisy/PJRC:** i risultati recenti erano thread riemersi, listing o progetti già registrati; nessun nuovo release/commit/asset primario del 7–8 dicembre.

## Rejected / not promoted

- **SIDWave:** nuovo lavoro C64 sampler del 7 dicembre, ma adiacente e senza un percorso di adattamento Daisy/Teensy/Multi-Delay sufficientemente diretto.
- **Reverbose week 49:** utile come indice, ma i delta sottostanti OpenDeck, hvcc ed Enaga erano principalmente del 3–6 dicembre e non costituiscono un nuovo evento nella finestra.
- **PZD Daisy Pod Groovebox:** già pubblicato e bloccato; nessun delta materiale post-v4.0.8 nella finestra.
- **spessasynth_core e risultati generalisti:** release desktop/web o attività non direttamente embedded Daisy/Teensy; esclusi.

## Analysed resources

Electro-Smith Daisy forum Projects/Examples; PJRC Audio Projects; GitHub release e commit search; Alambic; Pollen; DaisyVizz; DaisyMultichannel; Daisy Seed/Field/Pod/Patch query; Teensy AudioStream e Audio Library query; Codeberg cynthian; SourceHut; Altstrument recent e device pages; Reverbose open-firmware week 49; FW Radar; Audio Dev Hub; Hackaday; MatrixSynth; rainybit-code/spore; p4-teensy-audio; SIDWave; PZD; O_C-Phazerville.

## Tracker updates

- `data/published-repo-log.csv`: aggiunto Alambic, bloccato fino al **2027-01-07** salvo delta materiale verificato.
- `data/selected-projects.csv`: aggiunto Alambic come reference eccezionale per architettura core/simulatori/flasher.
- `data/common-anti-repeat-index.csv`: riallineato con record hard e soft.
- `data/hidden-gems-source-registry.csv`: aggiunti Alambic e Reverbose open-firmware news.
- `data/prompt-evolution-state.yaml`: scan, cutoff/overlap, selezione, HOLD, proposta di regola e debito aggiornati.

## Prompt improvement for next run

- **Migliorato:** l'evento è stato verificato su release, commit, asset, build, test e hardware invece che sulla data dell'indice.
- **Debole:** la prova fisica resta dell'autore e la licenza è nei manifest ma non in un file root.
- **Lanes rumorose/sottoutilizzate:** PJRC ha prodotto molti thread vecchi; Codeberg/SourceHut hanno restituito port e mirror senza evento nuovo.
- **Regola proposta:** un core condiviso fra hardware, simulatori, browser e plugin conta come segnale forte solo con asset flashabili, build target riproducibile e checklist hardware.
- **Recheck:** Alambic bloccato fino al 2027-01-07; Pollen resta HOLD fino a firmware audio completo/licenza riutilizzabile; DaisyVizz/Multichannel fino a licenza e prova target.
- **Delta prompt compatto:** per ogni architettura cross-target distinguere equivalenza del core, build del target, asset, test fisici e gap espliciti; non inferire Field compatibility.

## Tuning questionnaire

Formato facoltativo: `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/storage/recovery.
3. **Cross-target:** A premia core condiviso; B solo con asset; C solo con hardware test; D neutra.
4. **Field:** A piano di port sufficiente; B richiedi build; C richiedi hardware; D richiedi build e hardware.
5. **Licenza nei manifest:** A accetta con caveat; B richiedi file root; C HOLD; D escludi.
6. **Repeat:** A finestra attuale; B solo release taggata; C solo prova indipendente; D mai entro 30 giorni.
7. **Profondità:** A invariata; B più timing/memoria; C più elettronica; D più test di recovery.
