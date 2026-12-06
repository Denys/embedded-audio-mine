# Daisy / Teensy Watch — 2026-12-06

## Executive summary

Due aggiornamenti superano la soglia: **DaisyFX v0.1.0** è un nuovo stack firmware/hardware Daisy Seed con binari, build riproducibile e aggiornamento/recovery dal browser; **Rodeo** rientra entro 30 giorni soltanto perché il commit 9638604 introduce un delta materiale, misurato sull'hardware, nel DSP e nella gestione del sovraccarico. La qualità ha imposto un digest corto: forum Daisy e PJRC non hanno prodotto un nuovo artefatto datato e verificabile nella finestra.

Data di esecuzione: **2026-12-06** (Europe/Zurich); cutoff anti-repeat: **2026-11-06**; overlap dalla scansione precedente: **2026-12-05**.

## Previous questionnaire feedback applied

None recorded. Nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; regole, stato, tracker canonici, digest recenti e storia Codex-weekly controllati sul `main` a `f56e721`.
- **Copertura distinta:** Electro-Smith Daisy forum Projects/Examples; PJRC/Teensy Audio Projects e thread correlati; repository, release e commit GitHub; pagine progetto e host alternativi emersi.
- **Pool serio:** 10 candidati sottoposti a controllo di data, sorgente/build, licenza, release/hardware e valore di riuso.
- **Data degli eventi:** fissata su release e commit primari, non sull'indicizzazione o su reply recenti.
- **Stop rule:** i batch finali non hanno prodotto un terzo candidato che superasse insieme novità, licenza, materialità e prova tecnica.
- **Accesso:** Exa disponibile senza reconnect o rate limit.

## 1. perspective-amplification/DaisyFX v0.1.0 — STRONG_PASS

- **Evento verificato:** [v0.1.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v0.1.0) pubblicata il **2026-12-05 15:23:49 UTC**. La release contiene binari separati stereo e amp, NOTICE e manifest; SHA-256 dichiarati: `640cff…b61253` per stereo e `08e2ad…ec9ed` per amp.
- **Cosa cambia:** il progetto passa da sorgente recente a release installabile con aggiornamento firmware da browser, controllo identità/versione/dimensione/hash e recovery. La validazione dichiarata copre su hardware stereo aggiornamento, sopravvivenza dei preset e recovery.
- **Implementazione:** firmware C++/libDaisy **GPL-3.0-or-later**; `make PLATFORM=stereo|amp`, flash DFU e asset BIN. La catena comprende chorus, più delay, flanger, phaser, riverbero, wah, tremolo, compressore, gate, drive, tone stack, cab sim, tuner ed effetti composti. Il trasporto USB usa COBS, CRC16 e code fisse; l'update scrive la regione applicativa QSPI da `0x90040000`, preserva il settore preset `0x907FF000` e non tocca il bootloader interno.
- **Hardware/elettronica:** il companion [DaisyPlatform](https://github.com/perspective-amplification/DaisyPlatform) è **CERN-OHL-S-2.0** e include progetto EasyEDA Pro, sei potenziometri, expression, quattro footswitch, due encoder, jack detect, true bypass, display e sorgenti meccaniche DXF/SCAD/STL.
- **Perché vale l'esame:** è raro vedere nello stesso progetto effetti riusabili, binari versionati, confini di memoria espliciti, manifest verificabile, recovery e sorgente hardware modificabile.
- **Adattamento al Custom Pedals Multi-Delay:** riusare manifest e controllo identità, protezione del settore preset, coda USB non bloccante e recovery come infrastruttura del firmware Multi-Delay; estrarre poi delay e routing dietro un'interfaccia fissa. Sul **Daisy Field** usarlo solo come target di prova: servono BSP, mapping audio/controlli, linker layout, build e test fisico specifici. Il repository non dimostra compatibilità Field.
- **Caveat:** l'hardware stereo è validato dall'autore; build amp, percorso driver Windows su PC pulito e copia pubblicata dell'updater non risultano ancora verificati. Nessuna misura indipendente di latenza, callback load, rumore o THD.
- **Fonti primarie:** [repository](https://github.com/perspective-amplification/DaisyFX), [release v0.1.0](https://github.com/perspective-amplification/DaisyFX/releases/tag/v0.1.0), [build/validation](https://github.com/perspective-amplification/DaisyFX/blob/v0.1.0/docs/design/build-and-validation.md), [firmware update](https://github.com/perspective-amplification/DaisyFX/blob/v0.1.0/docs/design/firmware-update.md), [hardware](https://github.com/perspective-amplification/DaisyPlatform), [licenza firmware](https://github.com/perspective-amplification/DaisyFX/blob/v0.1.0/LICENSE).

## 2. dotrodeo/rodeo — PASS (repeat materiale)

- **Evento verificato:** commit [`9638604`](https://github.com/dotrodeo/rodeo/commit/963860469ae4ce33a6a3351872574979ce32fa59) del **2026-12-06 01:09:32 UTC**.
- **Delta materiale entro 30 giorni:** il progetto era stato pubblicato il 30 novembre. La nuova prova sull'hardware registra circa **64%** senza effetti, **80%** con quattro delay, **85%** con quattro chorus e oltre **100%** con quattro phaser DaisySP; in quest'ultimo caso il main loop si fermava fino al power-cycle. Non è una modifica cosmetica: cambia DSP e comportamento di fault.
- **Implementazione:** DaisySP Phaser viene sostituito da quattro allpass del primo ordine, con coefficiente calcolato una volta per blocco. Un controllo con isteresi salta gli effetti sopra il 95% di carico medio e li riattiva sotto l'80%; lo stato remoto espone `shed`.
- **Hardware/elettronica:** nessuna nuova revisione. Restano la piattaforma Rodeo Rev B, 4×4 audio/USB, doppio codec, SD e satellite; hardware **CERN-OHL-W-2.0**.
- **Perché vale l'esame:** offre un pattern concreto di graceful degradation: preservare callback e controllo remoto degradando solo gli insert non essenziali.
- **Adattamento al Custom Pedals Multi-Delay:** misurare il budget per blocco di ciascuna linea delay/modulazione; applicare soglie con isteresi e una scala di degrado — modulazione, oversampling, tap secondari — mantenendo sempre dry path, footswitch e telemetria. Sul **Daisy Field** è un piano di test, non compatibilità: occorrono port, build e misure Field reali.
- **Caveat:** misure fornite dall'autore, senza benchmark indipendente o spettro del nuovo phaser; il root MIT non nomina ancora esplicitamente Demo/Phone; il difetto noto dell'ADC CS4272 resta; nessun target Field.
- **Fonti primarie:** [commit 9638604](https://github.com/dotrodeo/rodeo/commit/963860469ae4ce33a6a3351872574979ce32fa59), [repository](https://github.com/dotrodeo/rodeo), [groovebox firmware](https://github.com/dotrodeo/rodeo/tree/963860469ae4ce33a6a3351872574979ce32fa59/instruments/rodeo-groovebox/firmware), [hardware](https://github.com/dotrodeo/rodeo/tree/963860469ae4ce33a6a3351872574979ce32fa59/hardware).

## HOLD / watchlist

- **JaysonDirkz/DaisyVizz e DaisyMultichannel:** sorgente nuova e tecnicamente forte — 51 nodi DaisySP, memoria definita dall'editor, segmento control-rate e 10×10 I/O — ma nessuna licenza esplicita; HOLD. Promozione minima: licenza riusabile e validazione target sostenuta.
- **ziggurat29/daisyseed3libtest001:** riproduce problemi QSPI/SDRAM e un miglioramento del row timing su Seed3, ma manca la licenza; resta riferimento foundation in HOLD finché non arriva conferma upstream/indipendente.
- **Quasymoto/LLLooper_v2:** il master-volume UI del 5 dicembre è sotto soglia e il repository non dichiara licenza.
- **jcapinha/stone-raft:** revisione hardware utile sull'uscita codec, ma licenza assente e nessuna misura quantitativa.
- **g-l-u-i/teensy-4-usbAudio:** solo riordino di cartelle in un fork; escluso.
- **Forum Daisy/PJRC:** reply e listing recenti senza nuovo release/commit/asset primario; esclusi come non-eventi.

## Analysed resources

Forum Electro-Smith Projects/Examples; PJRC Audio Projects; release/commit GitHub per Daisy/Teensy; DaisyFX/DaisyPlatform; Rodeo; DaisyVizz/DaisyMultichannel; Seed3 QSPI/SDRAM tests; LLLooper_v2; stone-raft; teensy-4-usbAudio; R-Jp-8-Teensy; Naave; Codeberg/GitLab/host alternativi emersi.

## Tracker updates

- `data/published-repo-log.csv`: DaisyFX aggiunto; Rodeo aggiornato per il repeat materiale; entrambi bloccati fino al **2027-01-05**.
- `data/selected-projects.csv`: DaisyFX aggiunto come reference eccezionale per update/recovery e hardware.
- `data/common-anti-repeat-index.csv`: riallineato alle fonti canoniche.
- `data/hidden-gems-source-registry.csv`: DaisyFX aggiunto e Rodeo revalidato.
- `data/prompt-evolution-state.yaml`: scan, cutoff/overlap, selezioni, HOLD e debito aggiornati.

## Prompt improvement for next run

Mantenere l'override dei repeat solo quando il commit contiene misura target, soglia, recupero con isteresi e degradazione osservabile. Per browser update, verificare separatamente il binario, il manifest, i confini QSPI, la persistenza e il recovery su ciascun target hardware.

## Tuning questionnaire

Formato facoltativo: `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/storage/recovery.
3. **Repeat:** A accetta overload misurato; B solo release taggata; C solo prova indipendente; D escludi entro 30 giorni.
4. **Update web:** A PASS con prova autore; B richiedi PC pulito; C richiedi ogni target; D richiedi audit sicurezza.
5. **Licenza assente:** A HOLD; B REF_PASS; C accetta solo analisi; D escludi dalla watchlist.
6. **Daisy Field:** A piano senza compatibilità; B citare solo con build; C prova fisica obbligatoria; D usare Seed/Pod.
7. **Profondità:** A invariata; B più timing/memoria; C più elettronica; D più test di recovery.
