<p align="center"><img src="playback.png" width="110" alt="Icona di Playback"></p>

# Playback

**Il tuo catalogo di film, serie TV, videogiochi e musica sul Mac.**

Sfoglia la tua raccolta per copertina, ritrova una scheda con i filtri e ascolta gli album mentre usi altre app. Playback è un’app nativa per macOS in italiano. Il catalogo e le immagini restano sul tuo Mac.

## Download

**[Scarica Playback 1.0 per Mac · build 247](https://github.com/crierkds/Playback/releases/download/v1.0.0-test.247/Playback-1.0-247-test.dmg)**  
[Note di rilascio](https://github.com/crierkds/Playback/releases/tag/v1.0.0-test.247) · [Checksum SHA-256](https://github.com/crierkds/Playback/releases/download/v1.0.0-test.247/Playback-1.0-247-test.dmg.sha256) · [Tutte le versioni](https://github.com/crierkds/Playback/releases)

Richiede **macOS 14 Sonoma o successivo**. Un unico pacchetto per Mac Intel e Apple Silicon.

> Versione di prova con firma locale ad hoc, non notarizzata da Apple. Prima di aggiornare, esporta una copia del catalogo. Se macOS blocca l’apertura, segui le [istruzioni per il primo avvio](#primo-avvio).

## Novità della build 247

### La tua musica, dai vinili ai file digitali

Crea una scheda per ogni CD, vinile o album digitale. Aggiungi le tracce a mano oppure scegli **Importa album** e seleziona la cartella dei file MP3, M4A o MP4. Playback legge dai tag disponibili la copertina, i dati dell’album e l’ordine dei brani, anche per le raccolte su più dischi.

Nella scheda puoi consultare i dati tecnici dei file, mostrare l’artista accanto a ogni traccia e avviare l’ascolto. Nelle Impostazioni puoi attivare l’animazione del CD o del vinile e scegliere se continuare la riproduzione quando lasci la scheda.

![La scheda Musica di Tiger Mask II con copertina, CD, dati audio e tracce in riproduzione](musica.png)

### Mini Player e barra dei menu

- Apri il **Mini Player** dalla barra dei menu di macOS. Rimane in primo piano e puoi spostarlo trascinando la copertina.
- Le 32 barre dell’equalizzatore seguono la musica. Fai clic o trascina sulle barre per spostarti nel brano.
- Metti in pausa, cambia traccia o attiva la riproduzione casuale dalla barra dei menu. Con **⌘W** chiudi il Mini Player senza interrompere l’ascolto.

<p align="center"><img src="mini-player.png" width="492" alt="Mini Player di Playback con Tiger Mask II in riproduzione, equalizzatore e comandi"></p>

## Schermate

Schermate reali di Playback 1.0 (build 161), con un catalogo esistente.

### Vista Copertine

![La griglia delle copertine nel catalogo reale di Playback](copertine.png)

### Scheda singola

![La scheda di Moon Knight, con copertina, informazioni e immagini](scheda.png)

## Il catalogo

- Schede per film, serie TV, videogiochi e musica.
- Vista Copertine e Scheda singola, con navigazione da tastiera.
- Ricerca, filtri per saga, selezione di più tipologie e stati di visione.
- Ordinamento per titolo, anno o data di uscita.
- Note formattate e post-it sulle schede e sulle copertine.
- Titoli degli episodi, informazioni su cofanetti e DLC.
- Effetto CRT facoltativo sulle immagini delle schede.
- Esportazione e importazione del catalogo in archivi `.playback`.
- Tema chiaro, scuro o automatico.

## Primo avvio

Playback non è firmata con un certificato Developer ID e non è notarizzata da Apple. Al primo avvio macOS può bloccarla.

1. Apri il file `.dmg` e trascina **Playback** in **Applicazioni**.
2. Prova ad aprire Playback dalla cartella Applicazioni.
3. Se macOS la blocca, vai in **Impostazioni di Sistema → Privacy e sicurezza**, scorri fino alla sezione Sicurezza e clicca **Apri comunque** accanto all’avviso relativo a Playback.
4. Conferma l’apertura quando richiesto. Per questa copia dell’app, normalmente non dovrai ripetere la procedura agli avvii successivi.

Esegui questi passaggi soltanto se hai scaricato l’app da questa pagina ufficiale e ti fidi della provenienza. [Istruzioni Apple](https://support.apple.com/it-it/102445).

## Verifica del download

Salva il DMG e il file `.sha256` nella stessa cartella. Apri il Terminale in quella cartella ed esegui il comando seguente.

~~~sh
shasum -a 256 -c Playback-1.0-247-test.dmg.sha256
~~~

## Informazioni

Questo repository ospita la presentazione e le versioni scaricabili di Playback. Il codice sorgente e gli archivi personali non sono inclusi nella distribuzione.

© 2026 Marco Todaro.
