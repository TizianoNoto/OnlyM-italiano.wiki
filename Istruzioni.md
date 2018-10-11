Questa pagina fornisce brevi istruzioni sull'uso del software di riproduzione multimediale OnlyM. funziona su Windows 10 e richiede .NET framework 4.7

# Installazione

Scarica ed esegui il file [OnlyMItaSetup.exe](https://github.com/TizianoNoto/OnlyM/releases/latest). OnlyM non installa DLL di sistema, registra file o pasticcia con il sistema in altri modi. Al termine dell'installazione, esegui OnlyM dal collegamento sul desktop o nel menu Start.

# Configurazione

## In Breve

Seleziona un monitor nella pagina Impostazioni. trascina e rilascia i file multimediali (immagini, video o file audio) nella finestra principale di OnlyM. Usa i pulsanti Play, Stop e Pausa per controllare la riproduzione.  Si noti che le immagini sono automaticamente nascoste quando viene visualizzato un altro elemento (ad esempio, è possibile avviare un video anche quando è già visualizzata un'immagine; l'immagine si chiude automaticamente). Tuttavia, i video e gli audio devono essere fermati manualmente prima di poter visualizzare altri elementi.

## In Dettaglio

Questa sezione descrive nel dettaglio ciascuna delle impostazioni. Si noti che io \[l'autore\] cerco di mantenere aggiornata la documentazione e a volte può riferirsi a funzioni o impostazioni disponibili solo in una versione preliminare del software. \[Il sottoscritto controlla periodicamente eventuali modifiche da riportare in questa traduzione.\] 

**Schermo => Monitor multimedia** - OnlyM elenca tutti i dispositivi di visualizzazione collegati al PC. Seleziona quello su cui vuoi visualizzare gli elementi multimediali.

**Schermo => Sfondo sempre visibile** - se selezionato, OnlyM visualizzerà uno sfondo nero sul monitor multimediale anche quando non è visualizzato alcun elemento. Questa opzione è disabilitata quando si seleziona "Modalità compatibilità con JW Library" poiché JW Library deve poter mostrare gli elementi multimediali sullo stesso monitor.

**Schermo => Aggiungi elemento "Schermo nero"** - Se selezionato, un elemento intitolato "Schermo nero" viene visualizzato nella parte superiore dell'elenco dei media. Si noti che questa opzione è disponibile solo quando non c’è lo "Sfondo sempre attivo" e consente di oscurare lo schermo tra una riproduzione e l'altra, ove appropriato.

**Schermo => Modalità compatibilità con JW Library** - Se selezionata, OnlyM proverà a cooperare con l'app JW Library (e l'app JW Library Sign Language) per l'uso del monitor multimediale. Vedi maggiori informazioni [[qui|Compatibilità-con-JW-Library]]. Se si utilizza questa modalità, si consiglia di impostare in Windows uno sfondo nero nel monitor multimediale.

**File multimediali => Cartella multimedia** - specificare la cartella in cui sono archiviati i file multimediali. Utilizzare l'elenco a discesa per selezionare tra quelle utilizzate di recente. Nota che, per comodità, la pagina principale ha un pulsante "cartella" che mostra il contenuto di tale cartella in Windows Explorer. La posizione predefinita è "Documents\OnlyM\Media". Si prega di vedere inoltre [[qui|Cartelle-del-calendario]] per i dettagli sulle sottocartelle del calendario.

**File multimediali => Usa miniature incorporate se disponibili** - Alcuni video contengono miniature incorporate (piccole immagini rappresentative). Quando questa opzione è selezionata OnlyM usa tali immagini incorporate, altrimenti crea le proprie.

**File multimediali => Usa titoli incorporati se disponibili** - Alcuni file multimediali contengono titoli incorporati. Quando questa opzione è selezionata OnlyM fa riferimento all'elemento tramite il titolo incorporato, altrimenti utilizza il nome del file.

**File multimediali => Abilita pannello comandi** - se selezionato, OnlyM visualizza un pulsante per il pannello dei comandi a sinistra degli elementi multimediali. Il pannello contiene i comandi per nascondere ed eliminare l'elemento. Si noti che il comando Elimina rimuove effettivamente il file dal disco.

**File multimediali => Numero massimo di elementi** - OnlyM non è progettato per gestire centinaia di elementi multimediali. Se si specifica una cartella multimediale che contiene un numero elevato di file, potrebbe essere necessario un po’ di tempo prima che l'applicazione visualizzi gli elementi e le immagini di anteprima. Qui puoi impostare un limite adatto. Il valore predefinito è 50.

**File multimediali => Svuota cache miniature** - OnlyM conserva una cache delle miniature. È possibile svuotare la cache utilizzando questo comando (in genere necessario solo se sembrano esserci problemi nel visualizzare le miniature).

**Immagini => Stile dissolvenza** - Seleziona uno stile di dissolvenza da usare con le immagini (predefinito: incrociata).

**Immagini => Velocità dissolvenza** - seleziona una velocità di dissolvenza da usare con le immagini (predefinita: normale).

**Immagini => Cache immagini** - Se selezionata, OnlyM memorizza nella cache le immagini utilizzate di recente (predefinito: attivato)

**Immagini => Rotazione automatica** - Se selezionata, OnlyM ruota automaticamente le immagini in base a eventuali dati EXIF incorporati. I file immagini (salvati nella cartella multimedia) saranno in realtà modificati e i dati EXIF rimossi.

**Video e audio => Motore di rendering** - Selezionare "Media Foundation" (predefinito) o "Ffmpeg". Media Foundation è meno dispendioso in termini di risorse ma Ffmpeg può riprodurre molti più tipi di file video senza dover installare codec aggiuntivi.

**Video e audio => Mostra sottotitoli se disponibili** - Se selezionato, OnlyM visualizza i sottotitoli se sono stati trovati nel video. Puoi cambiare questa opzione anche mentre un video è in riproduzione.

**Video e audio => Consenti ricerca posizione** - Se selezionato, OnlyM ti consente di cercare una posizione da cui riprodurre.

**Video e audio => Consenti scorrimento in pausa** - Se selezionato, OnlyM visualizza i fotogrammi mentre cerchi una posizione per la riproduzione (funziona solo quando il video è in pausa).

**Video e audio => Consenti pausa** - Se selezionato, OnlyM ti consente di mettere in pausa i video e gli audio.

**Video e audio => Mostra comando "Ferma" nel pannello comandi** - Se selezionato, OnlyM visualizza una casella di controllo intitolata "Ferma" nel pannello dei comandi per gli elementi video. Quando l'opzione "Ferma" è selezionata, il video si mette automaticamente in pausa sul fotogramma finale.

**Video e audio => Conferma all'arresto** - Se selezionato, OnlyM chiede conferma quando si interrompe la riproduzione di un elemento. Questa funzione opera dopo alcuni secondi di riproduzione (consentendo di interrompere rapidamente un elemento avviato per errore).

Nota: se le tue esigenze prevedono sempre la riproduzione di un video dall'inizio alla fine potresti decidere di disabilitare le funzioni "ricerca posizione" e "pausa" per evitare il rischio di incidenti! 

**Margini** - specifica eventuali margini dello schermo durante il rendering di video e immagini. Questo può essere utile se lo schermo multimediale è un proiettore e si preferisce limitare i contenuti multimediali a una piccola porzione dello schermo.

**Varie => Data odierna** - Quando viene avviato OnlyM, questo è sempre impostato sulla data corrente. La data viene utilizzata quando si stabilisce quale sottocartella del calendario (se esistente) deve essere utilizzata. Dovresti avere bisogno di cambiare la data solo quando verifichi che le tue [[cartelle del calendario|Cartelle-del-calendario]] siano configurate correttamente.

**Varie => Finestra principale sempre in primo piano** - Se selezionata, la finestra di OnlyM rimane sopra le altre. Si noti che OnlyM rimane in primo piano automaticamente durante la visualizzazione di elementi multimediali.

**Varie => Livello di log** - si riferisce al livello di dettaglio registrato nei file di registro di OnlyM. I livelli appaiono in ordine discendente di verbosità. Il valore predefinito è "Informazione". È importante NON impostare il livello su Debug o Prolisso a meno che non si stia indagando su un problema. I file di registro sono memorizzati in "Documents\OnlyM\Logs".

# Funzionamento

Gestisci i file usando Esplora risorse (fai clic sul pulsante Cartella in fondo alla finestra principale). Puoi anche trascinare e rilasciare i file multimediali nella finestra principale, in tal caso vengono create delle copie dei file nella cartella multimediale. Gli elementi multimediali sono ordinati alfabeticamente; non è previsto il riordino se non rinominando i file, ad es. con il prefisso "01…", "02…", ecc.

Visualizza i contenuti multimediali utilizzando il pulsante Play / Stop. Si noti che è possibile mostrare file di immagini e contemporaneamente riprodurre file audio.

Se il pannello dei comandi è abilitato (vedi pagina Impostazioni => File multimediali => Abilita pannello comandi), puoi aprire il pannello dei comandi di un elemento e usare i pulsanti **Nascondi** e **Elimina**.

## Opzioni della riga di comando

È possibile specificare l'opzione della riga di comando "/id=" per includere un identificativo univoco durante la memorizzazione delle impostazioni. Ad esempio, se aggiungi "/id=Warwick" (senza le virgolette) nella destinazione di un collegamento sul desktop di OnlyM e quindi avvii il programma, le impostazioni saranno specifiche per il collegamento "Warwick".

Il parametro "--nogpu" può essere specificato se desideri disabilitare tutta l'accelerazione grafica hardware per l'applicazione OnlyM. Questo dovrebbe essere usato solo se la finestra principale non viene visualizzata correttamente (molto raramente un driver di dispositivo della grafica è incompatibile con le applicazioni Microsoft WPF).

Il parametro "--nosettings" può essere specificato desideri nascondere il pulsante "Impostazioni".

Il parametro "--nofolder" può essere specificato se desideri nascondere il pulsante "Cartella multimedia".

l'opzione "/source=" può essere utilizzata per specificare la cartella multimediale (ignorando il valore nella pagina Impostazioni dell'applicazione).

## Sincronia audio / video

Se la riproduzione del video è in ritardo rispetto all'audio, potresti trarre beneficio dall'utilizzo di uno strumento per ritardare l'audio. L'utilità "Equalizer APO" può essere usata per aggiungere un ritardo configurabile e aiutare a sincronizzare audio e video. Vedi il seguente link:

[https://equalizerapo.com/](https://equalizerapo.com/)

Ciò è d'aiuto quando i problemi di sincronizzazione sono causati dalla pipeline dell'hardware.

# Log

OnlyM mantiene un registro (un semplice file di testo) di attività che può essere utile se si verificano dei problemi. Il registro è memorizzato nella cartella "Documents\OnlyM\Logs".