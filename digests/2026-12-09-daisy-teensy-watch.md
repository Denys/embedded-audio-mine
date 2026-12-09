# Daisy / Teensy Watch — 2026-12-09

## Executive summary

Un solo aggiornamento supera la soglia: **jimbattin/bad_tape v3.0.0**. È un repeat entro 30 giorni, ma il delta rispetto alla v2.2.0 pubblicata il 7 dicembre è materiale e verificato: dieci preset nominati in QSPI con doppia copia, versione e CRC, richiamo con glide e Program Change, import/export SysEx e un nuovo motore di glitch sul delay digitale con trigger casuali o sincronizzati al clock MIDI. La release pubblica tre binari Daisy Seed, editor e checksum; il solo HotHouse è stato provato fisicamente per questa versione.

Data di esecuzione: **2026-12-09** (Europe/Zurich); cutoff anti-repeat: **2026-11-09**; overlap dalla scansione precedente: **2026-12-08**.

## Previous questionnaire feedback applied

None recorded. Nessuna preferenza è stata inferita dal silenzio.

## Pre-flight / discovery audit

- **Profilo:** `daily_broad`; README, AGENTS, regole correnti, stato, tracker, digest recente e storia Codex-weekly verificati sul `main` a `de9274c`.
- **Superfici distinte:** forum Electro-Smith Daisy Projects/Examples; PJRC/Teensy Audio Projects e thread correlati; release e commit GitHub; Codeberg, SourceHut, GitLab, Altstrument, Reverbose, Hackaday, Hackster e pagine personali.
- **Copertura:** 240 slot Exa in batch distinti; 67 commit recenti unici ispezionati; almeno 12 candidati plausibili. La ricerca GitHub globale ha incontrato un secondary rate limit transitorio dopo 6 query, mentre Exa è rimasto disponibile.
- **Famiglie di query:** forum e host specifici; release/commit/asset; build/flash e licenze; hardware, DSP, UI, storage e host alternativi.
- **Data degli eventi:** fissata su pagine release, commit e progetto primarie. Reply recenti, listing e date dell'indice non sono stati trattati come release firmware.
- **Registry:** aggiornato bad_tape e aggiunto l'indice Reverbose dedicato a Daisy Seed; nessuna pagina dinamica preesistente era scaduta.
- **Stop rule:** dopo il candidato qualificato, due batch indipendenti consecutivi non hanno prodotto un secondo progetto promuovibile; EDES301 è rimasto senza fonte/licenza verificabile e D-TRK v2.2.2 è un patch UI sotto soglia.
- **Accesso:** Exa disponibile senza reconnect o rate limit.

## 1. jimbattin/bad_tape v3.0.0 — STRONG_PASS (repeat materiale)

- **Evento verificato:** release [v3.0.0](https://github.com/jimbattin/bad_tape/releases/tag/v3.0.0) pubblicata il **2026-12-09 00:14 UTC**, commit [0f1cd294](https://github.com/jimbattin/bad_tape/commit/0f1cd29459ce292dac7ced7ca0ce21ba21481351) del **2026-12-09 00:12:25 UTC**.
- **Delta che autorizza il repeat:** la voce del 7 dicembre copriva la v2.2.0 e il nuovo target Terrarium. La v3.0.0 aggiunge un sottosistema persistente completo e un nuovo blocco DSP: non è documentazione, popolarità o attività generica.
- **Preset/persistenza:** dieci slot nominati in QSPI a `0x903E0000`, due copie per slot, versione di formato e CRC. Salvano tutti i parametri salvabili e il layout dei controlli; richiamo da editor, Program Change 0–9, parametro MIDI o footswitch, con glide 0–1 s. Il protocollo PRESET GET/WRITE/DATA trasporta valori `float32`, ignora ID sconosciuti, limita i valori e applica default ai campi mancanti. Export/import per slot o banca in file `.syx`; ring USB RX da 16 KiB e packetizer streaming.
- **DSP:** `dsp/glitch.h` modula il bitcrush del delay digitale con burst Poisson fino a 120/min oppure ogni N beat MIDI. Durata casuale o 1–8 beat, range colore e rampe lineari; percorso bit-exact quando inattivo. Start/Stop/Continue alimentano il contatore di beat e lo scope può limitare il glitch alle ripetizioni o includere dry/reverb input.
- **Build/asset/test:** build `make -C daisy` per HotHouse, `BOARD=burningbungalow` o `BOARD=terrarium`; release con `bad_tape_hothouse.bin`, `bad_tape_burningbungalow.bin`, `bad_tape_terrarium.bin`, `editor.html`, notice e `SHA256SUMS`. La release dichiara **344 test host** e **64 test editor**; licenza MIT.
- **Hardware/elettronica:** tutti e tre i target usano Daisy Seed. HotHouse usa I/O stereo MIMO; BurningBungalow aggiunge expression e TRS MIDI IN; Terrarium è mono con quattro switch on/on. Per v3.0.0 l'autore ha provato il binario HotHouse: 39% CPU media, 42% picco, nessun underrun. BurningBungalow e Terrarium sono solo build di release, non prove fisiche.
- **Perché vale l'esame:** combina integrità dello stato, migrazione tollerante, librarian interoperabile, mapping fisico/MIDI e DSP clock-aware in una release flashabile. È direttamente riusabile come modello per preset robusti e modulazioni temporali performative.
- **Adattamento al Custom Pedals Multi-Delay:** separare schema/versione/CRC dallo storage, usare doppia copia per recupero, esportare banche SysEx e richiamare tap/feedback/filter/routing con glide; riusare il generatore Poisson/beat come modulatore di degrado per singole linee o per il feedback bus. Il **Daisy Field** resta solo il target di riferimento per una futura prova di porting: bad_tape non contiene build, mapping o test Field, quindi non viene dichiarata compatibilità.
- **Caveat:** nessuna misura indipendente di latenza, rumore, THD o recovery da power loss durante il salvataggio; il benchmark è dell'autore e su HotHouse; gli altri due binari non sono stati eseguiti su pedale per questa release.
- **Fonti primarie:** [repository](https://github.com/jimbattin/bad_tape), [release v3.0.0](https://github.com/jimbattin/bad_tape/releases/tag/v3.0.0), [commit 0f1cd294](https://github.com/jimbattin/bad_tape/commit/0f1cd29459ce292dac7ced7ca0ce21ba21481351), [README](https://github.com/jimbattin/bad_tape/blob/v3.0.0/README.md), [firmware notes](https://github.com/jimbattin/bad_tape/blob/v3.0.0/daisy/README.md), [MIDI/protocol](https://github.com/jimbattin/bad_tape/blob/v3.0.0/docs/MIDI.md).

## HOLD / watchlist

- **EDES301 – EMG Effect Pedal:** la pagina [Hackster](https://www.hackster.io/Ladraple/edes301-emg-effect-pedal-64eb0a), pubblicata l'8 dicembre, documenta PocketBeagle + Daisy Pod, 11 effetti e controllo UART da flex/EMG. Il link al codice dichiarato dalla pagina non è stato recuperabile né con Exa né con ricerca repository; licenza, albero sorgente e build non sono quindi verificabili. Resta inoltre essenziale il caveat dell'autore: alimentazione a batteria o isolamento USB quando gli elettrodi sono indossati.
- **deemonoise/D-TRK v2.2.2:** release dell'8 dicembre con HEX Teensy 4.1 e asset completi, ma il progetto è già pubblicato nel tracker; il delta corrente ripristina l'editing dei marker e la navigazione D-pad, sotto soglia per un repeat materiale. La v2.2.0 del 1 dicembre ha un delta più ampio, ma è fuori dall'overlap corrente.
- **JaysonDirkz/DaisyVizz / DaisyMultichannel:** nuovi commit di block delay e naming DSP, ma ancora senza licenza esplicita e senza validazione indipendente target.
- **dylangmiles/daisy-tone-trixter:** il fix watchdog/log e la retune Shure non superano il blocker di licenza.

## Rejected / not promoted

- **Forum Daisy/PJRC:** risultati recenti erano listing, reply o thread riemersi senza nuovo artifact primario del 8–9 dicembre.
- **PZD v4.1.1, DaisyFX, DaisyPodUsbAudio e Alambic:** release/progetti già registrati e senza un nuovo delta post-overlap qualificante.
- **DIY-Thermocam 4.0.6:** release Teensy 4.1 reale con asset, ma è una termocamera e non un progetto audio.
- **Repository desktop/Raspberry Pi e attività cosmetica:** esclusi per assenza di valore diretto embedded-audio.

## Analysed resources

Electro-Smith Daisy Projects/Examples; PJRC Audio Projects; GitHub release e commit search; bad_tape; D-TRK; EDES301; DaisyVizz; DaisyMultichannel; daisy-tone-trixter; mantra_radio; PZD; DaisyFX; DaisyPodUsbAudio; Alambic; LILLA; O_C-Phazerville; DaisySP_Teensy; Codeberg; SourceHut; GitLab; Reverbose Daisy Seed; Altstrument; Hackaday; Hackster.

## Tracker updates

- `data/published-repo-log.csv`: bad_tape aggiornato alla v3.0.0 e bloccato fino al **2027-01-08** salvo altro delta materiale verificato.
- `data/selected-projects.csv`: nessuna modifica; il repeat è forte ma non aggiunge un nuovo anchor eccezionale.
- `data/common-anti-repeat-index.csv`: record hard bad_tape riallineato.
- `data/hidden-gems-source-registry.csv`: bad_tape verificato alla v3.0.0; aggiunto l'indice Daisy Seed di Reverbose.
- `data/prompt-evolution-state.yaml`: scan, cutoff/overlap, selezione, HOLD, proposta di regola e debito aggiornati.

## Prompt improvement for next run

- **Migliorato:** il repeat è stato autorizzato solo dopo confronto esplicito con il record v2.2.0 e verifica di schema, integrità, trasporto, test, asset e prova hardware.
- **Debole:** manca una prova di recovery da power loss durante il salvataggio e la validazione fisica è limitata a HotHouse.
- **Lanes rumorose/sottoutilizzate:** PJRC ha prodotto thread recenti ma non artifact; gli host alternativi hanno dato un progetto nuovo senza sorgente recuperabile.
- **Regola proposta:** un nuovo sistema preset vale come repeat materiale solo se cambia davvero integrità/persistenza, trasporto o librarian, semantica di recall e asset di release.
- **Recheck:** bad_tape bloccato fino al 2027-01-08; EDES301 fino a sorgente/licenza; D-TRK solo con DSP/storage/hardware/measurement delta; DaisyVizz/Tone Trixter fino a licenza.
- **Delta prompt compatto:** distinguere “saved values” da un sistema preset versionato, recuperabile, trasportabile e testato; mantenere il Field come target di prova, mai come compatibilità inferita.

## Tuning questionnaire

Formato facoltativo: `Q1=A Q2=B Q3=C Q4=A Q5=B Q6=A Q7=C`.

1. **Direzione:** A invariata; B più verifica hardware; C soglia novità più alta; D più DSP e meno tooling.
2. **Priorità:** A delay/looper; B synth/sampler; C audio I/O/USB; D boot/storage/recovery.
3. **Preset:** A premia storage robusto; B premia librarian; C richiedi entrambi; D neutra.
4. **Field:** A piano di port sufficiente; B richiedi build; C richiedi hardware; D richiedi build e hardware.
5. **Licenza assente:** A HOLD; B escludi; C accetta solo analisi; D richiedi chiarimento autore.
6. **Repeat:** A finestra attuale; B solo release taggata; C solo prova indipendente; D mai entro 30 giorni.
7. **Profondità:** A invariata; B più timing/memoria; C più elettronica; D più test di recovery.
