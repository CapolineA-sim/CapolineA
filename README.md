# CapolineA

![CapolineA](immagini/copertina.jpg)

CapolineA è un simulatore in cui guidi la metro di Roma.

Ti metti in cabina, parti, ti fermi in stazione, apri e chiudi le porte. E se vuoi ti alzi e ti fai un giro sul treno o in banchina.

## Scarica CapolineA

| Piattaforma | Ultima versione | Installazione e segnalazioni |
| --- | --- | --- |
| **Android** | [Alfa 0.1 · APK](https://github.com/CapolineA-sim/CapolineA/releases/tag/android-v0.1) | [Guida Android](ANDROID.md) · [Segnala un problema Android](https://github.com/CapolineA-sim/CapolineA/issues/new?template=problema_android.yml) |
| **Windows** | [Alfa 0.1.3 · Scarica ZIP](https://github.com/CapolineA-sim/CapolineA/releases/download/v0.1.3/Capolinea-Alfa-0.1.3.zip) · [Novità](https://github.com/CapolineA-sim/CapolineA/releases/tag/v0.1.3) | [Guida Windows](#windows) · [Segnala un problema Windows](https://github.com/CapolineA-sim/CapolineA/issues/new?template=problema.yml) |

[Guarda le novità della 0.1.3](https://www.youtube.com/watch?v=IHMeFUuhqEE) · [Guarda il trailer](https://www.youtube.com/watch?v=L66JuKmwcQg) · [Guarda il gameplay](https://www.youtube.com/watch?v=V3LprWIK10k) · [Canale YouTube](https://www.youtube.com/@matteo93206) · [English](#english)

## Cosa c'è per ora

Per ora è un'alfa, cioè una versione di prova: qualcosa cambierà e le stazioni non sono ancora uguali al 100% a quelle vere.

- La linea A da Battistini a Termini, in tutte e due le direzioni.
- 12 stazioni: Battistini, Cornelia, Baldo degli Ubaldi, Valle Aurelia, Cipro, Ottaviano, Lepanto, Flaminio, Spagna, Barberini, Repubblica e Termini.
- La guida dalla cabina, con le porte da aprire e chiudere a ogni fermata.
- La possibilità di alzarsi e camminare sul treno e in banchina.
- Su Windows, la modalità **Passeggero**: scegli stazione, direzione e orario, aspetti il treno in banchina, sali e viaggi.
- Su Windows, il traffico dei treni gestiti dal computer. **Per ora c'è solo in modalità Passeggero**: da Macchinista sei l'unico treno in linea.
- Su Windows, il gioco anche in inglese (**Impostazioni > Lingua / Language**). Cartelli e schermi restano in italiano.
- La partenza dalla banchina o dai binari di manovra dietro Battistini.
- Livelli di grafica regolabili (su Windows: Alta, Media e Bassa; su Android: Minima, Bassa, Media e Alta).

Due cose da sapere: le corse non si salvano, quindi se esci riparti da capo, e su Android i semafori sono sempre verdi. Su Windows diventano rossi quando il tratto davanti è occupato.
L'alfa è gratis.

## Windows

### Come si installa

1. Apri la pagina del gioco, nella sezione [Releases](https://github.com/CapolineA-sim/CapolineA/releases/tag/v0.1.3).
2. Scarica il file zip. Scendi fino ad **Assets** e prendi `Capolinea-Alfa-0.1.3.zip`. Lascia stare i file "Source code": li aggiunge GitHub da solo e dentro non c'è il gioco.
3. Apri la cartella **Download**: è lì che finisce il file.
4. Estrai tutto. Fai clic con il tasto destro sul file, scegli **Estrai tutto** e poi premi **Estrai**. Non aprire il gioco da dentro lo zip.
5. Apri il gioco. Fai doppio clic sulla cartella `Capolinea`, poi doppio clic su `Capolinea` (su alcuni PC si legge `Capolinea.exe`).

Verifica di aver scaricato lo ZIP dalla release ufficiale. Se Windows segnala una minaccia, fermati.
Per toglierlo basta cancellare la cartella.

### Requisiti

- Windows 10 o 11 a 64 bit
- Scheda video: compatibile con DirectX 12 (livello 12_0) o Vulkan, con almeno 4 GB di memoria
- Memoria: 8 GB di RAM
- Spazio su disco: circa 550 MB liberi, contando lo zip (166 MiB da scaricare)

Memoria e scheda video sono una stima prudente, non provata su un PC così. Per ora l'ho provato solo su Windows 11, con una Radeon RX 6700 XT e 16 GB di RAM. Su computer meno potenti non so ancora come va: se lo provi, fammelo sapere. Se va a scatti, abbassa la grafica in **Impostazioni > Schermo e suono**: alleggerisce il lavoro della scheda video, ma la memoria usata resta quasi uguale.

## Android

**È uscita la prima alfa di CapolineA per Android!** Porta la linea A di Roma sul telefono, da Battistini a Termini e ritorno. Sono 12 stazioni, con comandi touch e tre visuali.

**Android 0.1 e Windows 0.1.3 seguono due numerazioni indipendenti.** Android parte da 0.1 perché è il primo rilascio su questa piattaforma. Il numero più basso non indica che sia indietro. Alcune funzioni, i comandi e i tempi degli aggiornamenti possono differire.

In questa versione ho corretto un problema della **torcia**. Ora illumina anche i sedili nel salone passeggeri.

### Installazione

1. Apri la [release Android 0.1](https://github.com/CapolineA-sim/CapolineA/releases/tag/android-v0.1) dal telefono. In **Assets** scarica **`CapolineA.apk`** (circa 205 MB). Lo ZIP di Windows e gli archivi “Source code” non servono.
2. Apri il file. Se Android ti chiede il permesso di installare da questa origine, concedilo solo per questa installazione e revocalo al termine.
3. Premi **Installa**. Se il dispositivo segnala una minaccia o blocca l’installazione, fermati e usa il modulo di segnalazione.

Serve un dispositivo Android con **Vulkan**. Come riferimento consiglio Android 10 o successivo, almeno 4 GB di RAM (meglio 6) e circa 450 MB liberi. Le prestazioni dipendono anche dal chip e dai driver.

### Stabilità e grafica

È un’alfa. Su Android ci sono molte combinazioni di schermi, chip e driver, e non ho potuto provarle tutte. Sul mio **Pixel 10** ho notato uno sfarfallio di pavimenti e altre superfici durante la marcia. Potrebbe non presentarsi su altri dispositivi. La causa è ancora da verificare.

Apri **Impostazioni → Schermo e suono → Grafica**, scegli un profilo e premi **Applica**. Prova lo stesso tratto con due profili diversi.

| Profilo | Quando usarlo |
| --- | --- |
| **Media** | Parti da qui. È il profilo predefinito, a risoluzione piena. |
| **Alta** | Se noti bordi tremolanti, prova il filtro antialiasing più forte. Può richiedere più potenza. |
| **Bassa** | Se il gioco va a scatti, riduce il dettaglio delle texture mantenendo la risoluzione piena. |
| **Minima** | Per i telefoni più in difficoltà. La risoluzione 3D scende al 75% per lato e si perdono molti dettagli nelle stazioni e nel salone. È normale che la grafica peggiori sensibilmente. |

### Come segnalare un problema

Nel menu scegli **Segnala un problema → Copia il registro → Apri la pagina delle segnalazioni**. Nel [modulo Android](https://github.com/CapolineA-sim/CapolineA/issues/new?template=problema_android.yml) indica telefono, versione di Android, profilo grafico e tratto della linea. Se puoi, allega un breve video. Le segnalazioni sono pubbliche, quindi controlla il registro prima di incollarlo e togli eventuali dati personali.

## Come si comincia

Su Windows, dopo **Gioca** scegli **Macchinista** o **Passeggero**. Da Passeggero scegli stazione, direzione e orario (al minuto, oppure **Adesso**), aspetti il treno in banchina e sali con un clic.

Da Macchinista, la prima partenza proposta è **Manovra di Battistini**: inizi dai binari dietro la stazione e guidi verso Termini.
La corsa comincia a piedi, fuori dal treno. Segui l'indicatore arancione fino alla cabina, siediti (con `E` su Windows o toccando il sedile su Android) e sei ai comandi. Se scegli **In arrivo alla fermata dopo**, invece, parti già seduto.
La manetta si ferma sullo zero: su Windows, se stai frenando e vuoi ripartire, premi `D` due volte, la prima per arrivare a zero e la seconda per accelerare; su Android sposti la manetta in alto per accelerare e in basso per frenare.
Prima del menu c'è un caricamento: sul mio PC dura circa 20 secondi.

## Comandi su Windows

Li trovi anche nel gioco, in **Impostazioni > Comandi del treno** (quelli da passeggero nella pagina **Passeggero**). Con `H` apri il libretto di istruzioni.

Dalla 0.1.3 i comandi di marcia sono invertiti: **`D` accelera, `A` frena**.

- **Guida**: `D` Accelera, tenendo premuto | `A` Frena, tenendo premuto | `C` Manetta a zero | `W` Invertitore in avanti | `S` Neutro, trascina per la retromarcia | `Spazio` Emergenza e riarmo | `P` Porte, da fermo in stazione | `R` Cambia cabina, da fermo | `G` Avviamento immediato
- **Cabina**: `Clic sinistro / destro` Usa o gira il comando | `Clic tenuto` Trascina leve e selettori | `T` Torcia | `E` Alzati o siediti | `F` Fari | `L` Luce in cabina | `M` Suono
- **Vista**: `Mouse` Guarda intorno | `Rotellina` Zoom o gira il selettore | `Clic rotellina` Cursore o sguardo | `Clic destro` Guarda, con il cursore | `Tab` Cambia visuale | `1` Prima persona | `2` o `V` Vista esterna | `3` o `O` Gira attorno al treno | `Frecce` Sposta la vista esterna | `Pag ↑ ↓` Alzala o abbassala | `Maiusc` Spostala più in fretta
- **A piedi e gioco**: `W A S D` Cammina | `Maiusc` Corri | `Clic sinistro` Risali in banchina dai binari | `T` Torcia, a piedi | `H` Libretto di istruzioni | `Pag ↑ ↓` Sfoglia il libretto | `F11` Schermo intero o finestra | `Esc` Menu
- **Da Passeggero**: `W A S D` Cammina | `Maiusc` Corri | `Mouse` Guarda intorno | `Rotellina` Zoom | `Clic` Sali, siediti o muovi una porta | `E` Siediti o alzati | `T` Torcia | `F11` Schermo intero o finestra | `Esc` Menu

## Qualcosa non va?

Nel menu del gioco premi **Segnala un problema** e poi **Apri la pagina delle segnalazioni**, oppure vai alla sezione [Issues](https://github.com/CapolineA-sim/CapolineA/issues) di questa pagina (scegliendo il modulo **Windows** oppure **Android**): serve un account GitHub gratuito. Se non ce l'hai, scrivimelo nei commenti su YouTube. Mi aiuta sapere:

- che cosa stavi facendo e in quale stazione;
- su Windows: che computer e che scheda video hai; su Android: che modello di telefono e che versione di Android hai;
- la versione del gioco (scritta nel menu) e il livello di grafica scelto.

Se il gioco si chiude da solo, è utile anche il registro:
- Su **Windows**: lo trovi con **Segnala un problema > Apri la cartella dei registri** (oppure `%APPDATA%\Godot\app_userdata\Capolinea\logs`). Prima dacci un'occhiata, perché in qualche percorso può comparire il tuo nome utente di Windows.
- Su **Android**: premi **Segnala un problema > Copia il registro** e incollalo nel [modulo Android](https://github.com/CapolineA-sim/CapolineA/issues/new?template=problema_android.yml).

Il gioco non invia mai niente da solo: se vuoi, lo alleghi tu.

## Privacy

Il gioco non raccoglie e non invia dati, e per giocare non serve internet. I pulsanti **YouTube**, **GitHub** e **Apri la pagina delle segnalazioni** aprono il tuo browser, solo se li premi.
Sul dispositivo salva solo le impostazioni, l'ultima frase mostrata nel menu e i registri. Nei registri ci sono la versione del gioco, il sistema operativo, il modello del telefono o il processore, la memoria, la scheda video, lo schermo, la grafica scelta e gli errori.

## Cosa viene dopo

L'obiettivo è fare tutta la metro di Roma: prima il resto della linea A, poi la B. E se me lo chiedete, magari anche altre metro italiane.
Una cosa per essere chiari: vado all'università e lo sviluppo nel tempo libero, usando molto l'intelligenza artificiale. Senza, un progetto così avrebbe richiesto troppo impegno e non l'avrei mai iniziato. Quindi non posso promettere aggiornamenti costanti o veloci, ma ci tengo e vado avanti appena posso.

## Condizioni

Puoi scaricare l'alfa e giocarci gratis, ma non rivenderla. È una versione di prova, fornita così com'è e senza garanzie. I materiali di altri autori, elencati qui sotto, seguono le loro licenze.
Qui trovi solo il gioco da scaricare: il codice sorgente non è pubblico.
Progetto indipendente, non affiliato ad Atac o a Roma Capitale.

## Crediti

Suoni, modificati rispetto agli originali
- ["Intercity ICM4 Rotterdam Centraal 080630.wav"](https://freesound.org/s/56625) di LG, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- ["Electric Sparks, Railway, A.wav"](https://freesound.org/s/412313) di InspectorJ ([www.jshaw.co.uk](http://www.jshaw.co.uk/)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- ["Train Engine Noise"](https://freesound.org/s/198601) di toam, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)
- ["pneumatic train door close"](https://freesound.org/s/110106) di Tomlija, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)
Grazie anche a Kristoffer_Andersson, chungus43A, felix.blume e Joseph Sardin (BigSoundBank.com).

Mappe
- Tracciato: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). I file del tracciato modificati sono nella cartella `dati_openstreetmap` dello zip, con la stessa licenza.
- Terreno e palazzi: Regione Lazio, Database Geotopografico 2014, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modificati.

Motore e caratteri
- [Godot Engine](https://godotengine.org/license/), licenza MIT.
- Urbanist e Fira Sans Condensed, [SIL Open Font License 1.1](https://openfontlicense.org/).

I crediti completi sono nel gioco, in **Impostazioni > Crediti**.

## English

Android alpha 0.1 is the first mobile release. Windows 0.1.3 follows a separate version history. Features may differ. Download **CapolineA.apk** from the [Android release](https://github.com/CapolineA-sim/CapolineA/releases/tag/android-v0.1) and open it on a Vulkan-capable Android device. The Android version is in Italian.

The flashlight now lights up passenger seats. Surface flicker has been observed on a Pixel 10 and may vary by device. Try another graphics profile and press **Applica**. **Minima** significantly reduces detail. Use **Segnala un problema** in the game to report issues.

CapolineA is a simulator where you drive the Rome Metro.
You sit in the cab, set off, stop at the stations, and open and close the doors. You can also get up and walk around the train or the platform.
This is an alpha, so a test version: Line A from Battistini to Termini, 12 stations, both directions. Things will change, and the stations don't match the real ones 100% yet. Runs are not saved. The alpha is free.

**New on Windows (0.1.3):** ride as a passenger, with computer-driven trains (traffic is only available in Passenger mode for now; as a driver yours is the only train), signals that turn red, and an English language option (**Impostazioni → Lingua / Language**; signs and screens stay in Italian). **Controls are swapped: D accelerates, A brakes.** On Android signals are still always green and the game is in Italian.

**Windows:** 64-bit Windows 10 or 11, 8 GB of RAM, a graphics card with at least 4 GB of memory supporting DirectX 12 (level 12_0) or Vulkan, and ~550 MB free space. Open the [Windows release](https://github.com/CapolineA-sim/CapolineA/releases/tag/v0.1.3), download `Capolinea-Alfa-0.1.3.zip` under Assets (ignore "Source code"), extract all, and open `Capolinea.exe`.

**Android:** Android phone with Vulkan support, 4+ GB RAM (6+ GB recommended), ~450 MB free space. Open the [Android release](https://github.com/CapolineA-sim/CapolineA/releases/tag/android-v0.1), download `CapolineA.apk` under Assets, and follow the [installation guide](ANDROID.md#english).

The game collects and sends no data, and you don't need the internet to play. Found a problem? Tell me in [Issues](https://github.com/CapolineA-sim/CapolineA/issues), in English too.
I'm a university student and I work on this in my spare time, using AI a lot. I can't promise regular or quick updates, but I care about it and keep going whenever I can.
You can play the alpha for free, but you may not resell it. It's provided as is, without warranty. Independent project, not affiliated with Atac or the City of Rome. Credits are [above](#crediti).
