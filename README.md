<p align="center"><img src="playback.png" width="110" alt="Icona di Playback"></p>

# Playback

**Il tuo catalogo di film, serie TV e videogiochi, sul Mac.**

Playback è un’applicazione nativa per macOS per organizzare una raccolta personale di titoli fisici e digitali. Il catalogo e le immagini restano sul tuo Mac.

## Download

Scarica il pacchetto dalla sezione [Releases](https://github.com/crierkds/Playback/releases).

**Questa release è una versione di prova con firma locale ad hoc, non notarizzata da Apple. macOS può impedirne l’apertura.**

## Schermate

Schermate reali di Playback 1.0 (build 161), con un catalogo esistente.

### Vista Copertine

![La griglia delle copertine nel catalogo reale di Playback](copertine.png)

### Scheda singola

![La scheda del film I dieci comandamenti, con copertina, informazioni e immagini](scheda.png)

## Funzioni principali

- Schede per film, serie TV e videogiochi, con copertine e immagini.
- Vista Copertine e Scheda singola, con navigazione da tastiera.
- Ricerca, filtri per saga, selezione di più tipologie e stati di visione.
- Ordinamento per titolo, anno o data di uscita.
- Note formattate e post-it sulle schede e sulle copertine.
- Titoli degli episodi, informazioni su cofanetti e DLC.
- Effetto CRT facoltativo sulle immagini delle schede.
- Esportazione e importazione del catalogo in archivi `.playback`.
- Tema chiaro, scuro o automatico.

## Requisiti

- macOS 14 Sonoma o successivo.
- Mac Intel oppure Apple Silicon: un unico pacchetto per entrambe le architetture.
- Interfaccia in italiano.

## Installazione

### Primo avvio

Playback non è firmata con un certificato Developer ID e non è notarizzata da Apple. Al primo avvio macOS può bloccarla.

1. Apri il file `.dmg` e trascina **Playback** in **Applicazioni**.
2. Prova ad aprire Playback dalla cartella Applicazioni.
3. Se macOS la blocca, vai in **Impostazioni di Sistema → Privacy e sicurezza**, scorri fino alla sezione Sicurezza e clicca **Apri comunque** accanto all’avviso relativo a Playback.
4. Conferma l’apertura quando richiesto. Per questa copia dell’app, normalmente non dovrai ripetere la procedura agli avvii successivi.

Esegui questi passaggi soltanto se hai scaricato l’app da questa pagina ufficiale e ti fidi della provenienza. [Istruzioni Apple](https://support.apple.com/it-it/102445).

Gli archivi personali non sono inclusi nel pacchetto distribuito. Prima di aggiornare l’app, è consigliabile esportare una copia del proprio catalogo.

## Verifica del download

Ogni pacchetto è accompagnato dal checksum SHA-256. Per verificarlo, apri Terminale nella cartella che contiene il DMG e il relativo file `.sha256`, quindi esegui:

```sh
shasum -a 256 -c Playback-1.0-161-test.dmg.sha256
```

## Informazioni

Questo repository ospita la presentazione e le versioni scaricabili di Playback. Il codice sorgente dell’app non è pubblicato qui.

© 2026 Marco Todaro.
