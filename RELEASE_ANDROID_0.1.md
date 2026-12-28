**È uscita la prima alfa di CapolineA per Android!** Porta la linea A di Roma sul telefono, da Battistini a Termini e ritorno. Sono 12 stazioni, con comandi touch e tre visuali.

**Android 0.1 e Windows 0.1.2 seguono due numerazioni indipendenti.** Android parte da 0.1 perché è il primo rilascio su questa piattaforma. Il numero più basso non indica che sia indietro. Alcune funzioni, i comandi e i tempi degli aggiornamenti possono differire.

In questa versione ho corretto un problema della **torcia**. Ora illumina anche i sedili nel salone passeggeri.

## Installazione

1. Apri la [release Android 0.1](https://github.com/CapolineA-sim/CapolineA/releases/tag/android-v0.1) dal telefono. In **Assets** scarica **`CapolineA.apk`** (circa 205 MB). Lo ZIP di Windows e gli archivi “Source code” non servono.
2. Apri il file. Se Android ti chiede il permesso di installare da questa origine, concedilo solo per questa installazione e revocalo al termine.
3. Premi **Installa**. Se il dispositivo segnala una minaccia o blocca l’installazione, fermati e usa il modulo di segnalazione.

Serve un dispositivo Android con **Vulkan**. Come riferimento consiglio Android 10 o successivo, almeno 4 GB di RAM (meglio 6) e circa 450 MB liberi. Le prestazioni dipendono anche dal chip e dai driver.

## Prima corsa

Premi **Gioca**. Se parti dalla manovra di Battistini, segui l’indicatore arancione fino alla cabina. Trascina a sinistra per camminare e a destra per guardarti intorno. Tocca il sedile per sederti. Premi **Avvia** o accendi gli impianti a mano. Sposta la manetta verso l’alto per accelerare e verso il basso per frenare.

I segnali sono sempre verdi e le corse non si salvano. Il gioco è gratuito e indipendente da Atac e Roma Capitale.

[Guida Android](https://github.com/CapolineA-sim/CapolineA/blob/main/ANDROID.md) · [Versione Windows](https://github.com/CapolineA-sim/CapolineA/releases/tag/v0.1.2)

## Stabilità e grafica

È un’alfa. Su Android ci sono molte combinazioni di schermi, chip e driver, e non ho potuto provarle tutte. Sul mio **Pixel 10** ho notato uno sfarfallio di pavimenti e altre superfici durante la marcia. Potrebbe non presentarsi su altri dispositivi. La causa è ancora da verificare.

Apri **Impostazioni → Schermo e suono → Grafica**, scegli un profilo e premi **Applica**. Prova lo stesso tratto con due profili diversi.

| Profilo | Quando usarlo |
| --- | --- |
| **Media** | Parti da qui. È il profilo predefinito, a risoluzione piena. |
| **Alta** | Se noti bordi tremolanti, prova il filtro antialiasing più forte. Può richiedere più potenza. |
| **Bassa** | Se il gioco va a scatti, riduce il dettaglio delle texture mantenendo la risoluzione piena. |
| **Minima** | Per i telefoni più in difficoltà. La risoluzione 3D scende al 75% per lato e si perdono molti dettagli nelle stazioni e nel salone. È normale che la grafica peggiori sensibilmente. |

## Come segnalare un problema

Nel menu scegli **Segnala un problema → Copia il registro → Apri la pagina delle segnalazioni**. Nel [modulo Android](https://github.com/CapolineA-sim/CapolineA/issues/new?template=problema_android.yml) indica telefono, versione di Android, profilo grafico e tratto della linea. Se puoi, allega un breve video. Le segnalazioni sono pubbliche, quindi controlla il registro prima di incollarlo e togli eventuali dati personali.

## English

Android alpha 0.1 is the first mobile release. Windows 0.1.2 follows a separate version history. Features may differ. Download **CapolineA.apk** from the [Android release](https://github.com/CapolineA-sim/CapolineA/releases/tag/android-v0.1) and open it on a Vulkan-capable Android device. The game is in Italian.

The flashlight now lights up passenger seats. Surface flicker has been observed on a Pixel 10 and may vary by device. Try another graphics profile and press **Applica**. **Minima** significantly reduces detail. Use **Segnala un problema** in the game to report issues.
