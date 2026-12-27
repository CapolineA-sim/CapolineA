# CapolineA

![CapolineA](immagini/copertina.jpg)

CapolineA è un simulatore in cui guidi la metro di Roma.

Ti metti in cabina, parti, ti fermi in stazione, apri e chiudi le porte. E se vuoi ti alzi e ti fai un giro sul treno o in banchina.

**[Scarica l'alfa per Windows](../../releases)** · [Android: in arrivo](ANDROID.md) · [Guarda il trailer](https://www.youtube.com/watch?v=L66JuKmwcQg) · [Guarda il gameplay](https://www.youtube.com/watch?v=V3LprWIK10k) · [Canale YouTube](https://www.youtube.com/@matteo93206) · [English](#english)

## Cosa c'è per ora

Per ora è un'alfa, cioè una versione di prova: qualcosa cambierà e le stazioni non sono ancora uguali al 100% a quelle vere.

- La linea A da Battistini a Termini, in tutte e due le direzioni.
- 12 stazioni: Battistini, Cornelia, Baldo degli Ubaldi, Valle Aurelia, Cipro, Ottaviano, Lepanto, Flaminio, Spagna, Barberini, Repubblica e Termini.
- La guida dalla cabina, con le porte da aprire e chiudere a ogni fermata.
- La possibilità di alzarsi e camminare sul treno e in banchina.
- La partenza dalla banchina o dai binari di manovra dietro Battistini.
- Tre livelli di grafica: Alta, Media e Bassa.

Due cose da sapere: i semafori sono sempre verdi e le corse non si salvano, quindi se esci riparti da capo.

L'alfa è gratis.

## Windows

### Come si installa

1. **Apri la pagina del gioco**, nella sezione [Releases](../../releases).
2. **Scarica il file zip**. Scendi fino ad **Assets** e prendi il primo, **Capolinea-Alfa-0.1.1.zip**. Lascia stare i file "Source code": li aggiunge GitHub da solo e dentro non c'è il gioco.
3. **Apri la cartella Download**: è lì che finisce il file.
4. **Estrai tutto**. Fai clic con il tasto destro sul file, scegli **Estrai tutto** e poi premi **Estrai**. Non aprire il gioco da dentro lo zip.
5. **Apri il gioco**. Fai doppio clic sulla cartella **Capolinea**, poi doppio clic su **Capolinea** (su alcuni PC si legge **Capolinea.exe**).

**Se Windows mostra l'avviso "PC protetto da Windows"** è perché il gioco non ha una firma digitale, che si paga. Se l'hai scaricato da questa pagina, premi **Ulteriori informazioni** e poi **Esegui comunque**.

Per toglierlo basta cancellare la cartella.

### Requisiti

- Windows 10 o 11 a 64 bit
- Scheda video: compatibile con DirectX 12 (livello 12_0), con almeno 4 GB di memoria
- Memoria: 8 GB di RAM
- Spazio su disco: circa 400 MB liberi, contando lo zip (123 MB da scaricare)

Memoria e scheda video sono una stima prudente, non provata su un PC così. Per ora l'ho provato solo su Windows 11, con una Radeon RX 6700 XT e 16 GB di RAM. Su computer meno potenti non so ancora come va: se lo provi, fammelo sapere. Se va a scatti, abbassa la grafica in **Impostazioni > Schermo e suono**: alleggerisce il lavoro della scheda video, ma la memoria usata resta quasi uguale.

## Android

La versione Android è in arrivo: per ora non c'è ancora niente da scaricare. Ho già preparato una [guida per installarla](ANDROID.md), con gli avvisi di sicurezza che può mostrare il telefono e cosa fare. Quando esce la trovi solo qui.

## Come si comincia

Dopo **Gioca**, la prima partenza proposta è **Manovra di Battistini**: inizi dai binari dietro la stazione e guidi verso Termini.

La corsa comincia a piedi, fuori dal treno. Segui l'indicatore arancione fino alla cabina, siediti con **E** e sei ai comandi. Se scegli **In arrivo alla fermata dopo**, invece, parti già seduto.

La manetta si ferma sullo zero: se stai frenando e vuoi ripartire, premi **A** due volte, la prima per arrivare a zero e la seconda per accelerare.

Prima del menu c'è un caricamento: sul mio PC dura circa 20 secondi.

## Comandi su Windows

Li trovi anche nel gioco, in **Impostazioni > Comandi**. Con **H** apri il libretto di istruzioni.

| Guida | |
|---|---|
| A | Accelera, tenendo premuto |
| D | Frena, tenendo premuto |
| C | Manetta a zero |
| W | Invertitore in avanti |
| S | Invertitore in neutro |
| Spazio | Emergenza e riarmo |
| P | Porte, da fermo in stazione |
| R | Cambia cabina, da fermo |
| G | Avviamento immediato |

| Cabina | |
|---|---|
| Clic | Usa ciò che guardi |
| Clic tenuto | Trascina la manetta |
| E | Alzati o siediti |
| F | Fari |
| L | Luce in cabina |
| M | Suono |

| Vista | |
|---|---|
| Mouse | Guarda intorno |
| Rotellina | Avanti ingrandisce, indietro allarga la visuale |
| Clic rotellina | Cursore o sguardo |
| Clic destro | Guarda, con il cursore |
| V | Vista esterna |
| O | Gira attorno al frontale |
| Frecce | Sposta la vista esterna |
| Pag ↑ ↓ | Alzala o abbassala |
| Maiusc | Spostala più in fretta |

| A piedi e gioco | |
|---|---|
| W A S D | Cammina |
| Maiusc | Corri |
| Clic sinistro | Risali in banchina dai binari |
| T | Torcia, a piedi |
| H | Libretto di istruzioni |
| Pag ↑ ↓ | Sfoglia il libretto |
| F11 | Schermo intero o finestra |
| Esc | Menu |

## Qualcosa non va?

Nel menu del gioco premi **Segnala un problema** e poi **Apri la pagina delle segnalazioni**, oppure vai alla sezione [Issues](../../issues) di questa pagina: serve un account GitHub gratuito. Se non ce l'hai, scrivimelo nei commenti su YouTube. Mi aiuta sapere:

- che cosa stavi facendo e in quale stazione;
- che computer e che scheda video hai;
- la versione del gioco, scritta nel menu.

Se il gioco si chiude da solo, è utile anche il registro: lo trovi con **Segnala un problema > Apri la cartella dei registri**. Se il gioco non parte, incolla questo indirizzo in Esplora file e apri la cartella `logs`:

```
%APPDATA%\Godot\app_userdata\Capolinea
```

Il gioco non lo invia da solo: se vuoi, lo alleghi tu. Prima dacci un'occhiata, perché in qualche percorso può comparire il tuo nome utente di Windows.

## Privacy

Il gioco non raccoglie e non invia dati, e per giocare non serve internet. I pulsanti **YouTube**, **GitHub** e **Apri la pagina delle segnalazioni** aprono il tuo browser, solo se li premi.

Sul tuo computer salva solo le impostazioni, l'ultima frase mostrata nel menu e i registri, nella cartella qui sopra. Nei registri ci sono la versione del gioco, Windows, il processore, la memoria, la scheda video, lo schermo, la grafica scelta e gli errori.

## Cosa viene dopo

L'obiettivo è fare tutta la metro di Roma: prima il resto della linea A, poi la B. E se me lo chiedete, magari anche altre metro italiane.

Una cosa per essere chiari: vado all'università e lo sviluppo nel tempo libero, usando molto l'intelligenza artificiale. Senza, un progetto così avrebbe richiesto troppo impegno e non l'avrei mai iniziato. Quindi non posso promettere aggiornamenti costanti o veloci, ma ci tengo e vado avanti appena posso.

## Condizioni

Puoi scaricare l'alfa e giocarci gratis, ma non rivenderla. È una versione di prova, fornita così com'è e senza garanzie. I materiali di altri autori, elencati qui sotto, seguono le loro licenze.

Qui trovi solo il gioco da scaricare: il codice sorgente non è pubblico.

Progetto indipendente, non affiliato ad Atac o a Roma Capitale.

## Crediti

**Suoni, modificati rispetto agli originali**

- ["Intercity ICM4 Rotterdam Centraal 080630.wav"](https://freesound.org/s/56625) di LG, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- ["Electric Sparks, Railway, A.wav"](https://freesound.org/s/412313) di InspectorJ (www.jshaw.co.uk), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- ["Train Engine Noise"](https://freesound.org/s/198601) di toam, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)
- ["pneumatic train door close"](https://freesound.org/s/110106) di Tomlija, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

Grazie anche a Kristoffer_Andersson, chungus43A, felix.blume e Joseph Sardin (BigSoundBank.com).

**Mappe**

- Tracciato: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). I file del tracciato modificati sono nella cartella `dati_openstreetmap` dello zip, con la stessa licenza.
- Terreno e palazzi: Regione Lazio, Database Geotopografico 2014, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modificati.

**Motore e caratteri**

- [Godot Engine](https://godotengine.org/license/), licenza MIT.
- Urbanist e Fira Sans Condensed, [SIL Open Font License 1.1](https://openfontlicense.org/).

I crediti completi sono nel gioco, in **Impostazioni > Crediti**.

---

## English

CapolineA is a simulator where you drive the Rome Metro.

You sit in the cab, set off, stop at the stations, and open and close the doors. You can also get up and walk around the train or the platform.

This is an alpha, so a test version: Line A from Battistini to Termini, 12 stations, both directions. Things will change, and the stations don't match the real ones 100% yet. Signals are always green and runs are not saved. The game is in Italian. The alpha is free.

**Requirements:** 64-bit Windows 10 or 11, 8 GB of RAM, a graphics card with at least 4 GB of memory that supports DirectX 12 (feature level 12_0), and about 400 MB of free space including the zip. RAM and graphics memory are a cautious estimate, not tested on such a PC. So far it has only been tested on Windows 11, with a Radeon RX 6700 XT and 16 GB of RAM.

**How to install (Windows)**

1. Open the [latest release](../../releases) and download **Capolinea-Alfa-0.1.1.zip** under **Assets**. Ignore the "Source code" files: GitHub adds them automatically and the game isn't in there.
2. Right-click the zip and choose **Extract All**.
3. Open the **Capolinea** folder, then **Capolinea.exe**. The game isn't digitally signed, so Windows may show a warning. If you downloaded it from this page, click **More info**, then **Run anyway**.

**Android:** coming soon, there's nothing to download yet. The [installation guide](ANDROID.md#english) is ready.

**Getting started:** you begin on foot, outside the train. Follow the orange marker to the cab and press **E** to sit down.

**Basic controls:** hold **A** to accelerate (when braking, press it twice: the lever stops at zero first), hold **D** to brake, **W** reverser forward, **S** reverser neutral, **P** doors, **E** stand up or sit down, **V** outside view, **T** flashlight (on foot), mouse wheel to zoom in or widen the view, **Esc** menu.

The game collects and sends no data, and you don't need the internet to play. The YouTube, GitHub and report page buttons open your browser, only when you press them. The game keeps log files on your PC with its version, your Windows version, hardware, screen, graphics settings and errors: they are never sent, and you choose whether to share them. Check them first, because some paths may include your Windows user name. Found a problem? Tell me in [Issues](../../issues), in English too.

I'm a university student and I work on this in my spare time, using AI a lot. I can't promise regular or quick updates, but I care about it and keep going whenever I can.

You can play the alpha for free, but you may not resell it. It's provided as is, without warranty. Independent project, not affiliated with Atac or the City of Rome. Credits are [above](#crediti).
