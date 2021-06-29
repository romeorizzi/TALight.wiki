Se non vuoi o non puoi scaricare e installare programmi sul tuo PC, allora puoi accedere ai servizi di TALight tramite un browser (vai alla Sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser) per saperne di più).

## INSTALLATION ON WINDOWS

Di seguito gli step da seguire per un'installazione completa di TALight su sistema operativo Windows.

I passaggi&nbsp;1 e&nbsp;2 sono consigliati, ma obbligatori solo se desideri collaborare su repository git. Nota che installeremo `git` per procurarti un interprete `bash` como metodo conveniente. Un interprete `bash` funzionante ed un emulatore di terminale (né `CMD` né `PowerShell` funzioneranno) sono strettamente necessari.


## Step 1: aggiorna Windows con la versione 2017 **Creators Update**

**Creators Update** è un aggiornamento gratuito e molto importante. Come verificare se hai già eseguito l'upgrade per includere i Creators Update, e come farlo ora nel caso in cui non lo sia, è [spiegato qui in dettaglio](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/):

[https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/)

Se non sei a conoscenza di questo aggiornamento puoi ottenere suggerimenti sul potenziamento generale e sulle nuove funzionalità che comporta e che dovrebbero interessare anche solo ad un utente consumatore [qui](https://www.computerhope.com/jargon/c/creators-update.htm) e [qui](https://www.howtogeek.com/278132/whats-new-in-windows-10s-creators-update/). Nota, tuttavia, che non ti stiamo facendo pressioni per aggiornare i tuoi driver, il che potrebbe essere una storia diversa (se sei soddisfatto dei tuoi driver potrebbe non esserci motivo per aggiornarli).

## Step 2: attivare la "modalità sviluppatore" ("developer mode")

Questo non è strettamente necessario per i problem solver che non hanno interesse né a diventare problem maker, né a condividere progetti open source, ma renderanno il tuo ambiente Windows un sistema operativo più adeguato. In particolare, la caratteristica che ci interessa è la gestione dei veri collegamenti simbolici (symlink) che evita problemi quando si collabora nei repository.

Puoi trovare le istruzioni qui:
[https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development)

**Nota:** quando installi Git Bash ti viene data la possibilità di attivare i collegamenti simbolici (symlink). Se hai perso questa occasione, o avevi già installato Git Bash prima di installare questo aggiornamento, allora dovresti disinstallare e reinstallare git con Git Bash come spiegato nella sezione successiva.

## Step 3: verificare di avere/installare git + l'emulatore di terminale GitBash

Hai bisogno di due risorse utili:
1. Di sicuro hai bisogno di un emulatore di terminale che offra una shell come bash o zsh. Tieni presente che né cmd né Powershell lo fanno. Anche per il resto di questo tutorial, quando diciamo "terminale" intendiamo effettivamente **terminale** (o **emulatore di terminale**) e non solo un suo surrogato. Dovrebbe offrire una shell come `bash` o `zsh`.
2. Inoltre, avere git è altamente desiderabile (ed essenzialmente richiesto se vuoi essere un creatore di problemi o collaborare a progetti open source).

Ecco come ottenerli entrambi. Se hai installato git sul tuo computer e sei stato abbastanza saggio da optare per l'installazione che include anche un terminale bash che già possiedi (dovresti ripetere l'installazione se eseguita prima dei Creators Update e dell'aggiornamento alla modalità sviluppatore 'Developer Mode'). Altrimenti, puoi ottenere git + GitBash ora come segue.

Il tutorial [Per Iniziare - Installing-Git](https://git-scm.com/book/it/v2/Per-Iniziare-Installing-Git) della [Community di Git](https://git-scm.com/community) ti fornirà le migliori istruzioni aggiornate su come installarlo sulla tua macchina.

Ecco due importanti consigli da seguire nel processo di installazione:

1. **Segui il loro suggerimento (e l'opzione predefinita) per ottenere Git Bash**\
(come si suol dire: "Scopriremo di più su queste cose più tardi, ma è sufficiente dire che sono cose che vuoi").

2. **Chiedi di attivare il supporto per i collegamenti simbolici (symlinks).**\
**Avviso:** anche se questa è un'ottima cosa da fare, non è l'opzione predefinita poiché le versioni di Windows prima dei Creators Update non potevano gestire i collegamenti simbolici in modo nativo (assicurati di avere già quell'aggiornamento prima di installare git. Per questo segui [queste istruzioni](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/).

**Dove attivare i collegamenti simbolici (symlinks) per Git Bash:** ecco uno screenshot della finestra di dialogo di installazione dove attivare i collegamenti simbolici per Git Bash

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/Git_Bash_install_enable_symbolic_links_601x500.png)

Anche se non fai nessun altro uso più avanzato di git, averlo installato semplificherà altri passaggi nel processo di installazione da seguire e, cosa più importante, ti permetterà di connetterti meglio a questo repository o ad altri (possibilmente di problemi TALight). Anche se non intendi contribuire al loro sviluppo continuo, questa cosa significa maggiore facilità nel mantenere aggiornata la tua versione locale dei contenuti e ottenere nuovi esercizi e/o funzionalità attualmente in fase di sviluppo.

Dopo che `git` è stato installato e configurato, ti consigliamo anche di avere almeno un'idea approssimativa di ciò che git ha da offrirti. Anche in questo caso, la [[Pagina della documentazione della community di Git](https://git-scm.com/doc) è un posto ideale dove ottenere indicazioni.
Possiamo anche suggerirti questo [video introduttivo](https://www.youtube.com/watch?v=uR6G2v_WsRA).

Le ragioni principali per cui entri in `git` sono: non solo `git` ti offre servizi importanti (gratuiti e robusti) come backup e directory che puoi condividere in semplicità tra i tuoi dispositivi per non perdere il tuo lavoro, ma ti offre anche i mezzi per condividere e collaborare ai tuoi progetti e, di fatto, è il portale per il mondo dei progetti open source (git è stato progettato da Linus Torvalds per ampliare i suoi progetti riguardanti lo sviluppo del sistema operativo Linux ad un'ampia dimensione collaborativa).
Non solo TALight è un software open source, ma prevediamo e favoriamo che i problem makers di paesi/regioni differenti (ma magari della stessa disciplina) possano collaborare a progetti didattici più o meno aperti.

In realtà ti viene richiesto di ottenere `git` come descritto sopra, a meno che non trovi un altro metodo conveniente per ottenere una shell `bash`. Un interprete `bash` funzionante ed un emulatore di terminale (né `CMD` né `PowerShell` vanno bene) sono strettamente necessari. Dato che comunque ci sei, installa il tuo `git` al meglio, in modo da essere pronto ad usarlo quando arriverà l'occasione.

## Step 4: clonare questo repository TALight

1. apri una shell (cioè un terminale)
2. vai alla tua home directory (`cd ~`) e scrivi:
```bash
git clone -c core.symlinks=true https://github.com/romeorizzi/TALight.git
```
per clonare il contenuto di questo repository.

<details>
<summary>Maggiori dettagli su questo...</summary>

Puoi anche clonare e/o posizionare la cartella TALight in qualsiasi altra cartella di tua preferenza, purché tu interpreti le istruzioni che seguono di conseguenza. Di seguito assumiamo che `~/TALight` sia il percorso di questo repository TALight come clonato sul tuo sistema, ovvero, supponiamo che questo repository sia stato clonato come figlio diretto della tua directory home, che è la scelta consigliata. In caso contrario, dovresti ovviamente adattare di conseguenza i nostri comandi espliciti alla tua situazione, sia qui che in seguito.
Anche in futuro, sei libero di rinominare o spostare la tua cartella altrove purché adatti tutte le nostre istruzioni di conseguenza (non temere: spostare/rinominare la cartella home di un repository sul tuo computer locale non la disconnetterà dall'originale repo nel cloud, puoi comunque aggiornarlo con `git pull` anche se cambi il suo nome in locale in seguito). Per esempio, se usi programmi come Github Desktop per gestire i tuoi repository git (tuttavia suggeriamo di utilizzare il terminale bash), ti viene data la possibilità di scegliere la posizione del repository sul tuo computer locale. Per favore, sentiti libero di posizionare la cartella repo secondo le tue preferenze o convenzioni. Lo chiameremo comunque `~/TALight` nelle seguenti istruzioni. Sostituisci semplicemente `~/TALight` con il tuo percorso. Ad esempio, `~/testo` diventa `~/iltuopercorso/testo`.

**Nota:** clonare un repository è molto meglio che scaricarlo semplicemente poiché in questo modo ti connetti al repository. Anche se non hai intenzione di contribuire al progetto, questo ti torna utile poiché, per ottenere gli aggiornamenti, devi semplicemente eseguire il comando `git pull` da qualsiasi cartella del repository. Con questo otterrai istantaneamente le nuove versioni degli esercizi e/o funzionalità attualmente in fase di sviluppo. (Nel caso in cui hai modificato alcuni file del repository, si verifica un conflitto. Ciò impedisce il download del nuovo contenuto (altrimenti le tue modifiche andranno perse). Se sei bloccato in questa situazione e non vuoi eliminare i file modificati prima di fare il pull della versione ufficiale del repository, puoi semplicemente spostare i file modificati in un'altra cartella o rinominarli con nuovi nomi in modo che il conflitto, ovvero il rischio di perdere il lavoro che hai fatto, venga risolto.)

**Nota:** Se preferisci gestire i repository da un'utilità grafica come [gitkraken](https://www.GitKraken.com/) sei libero di farlo, purché tu sappia cosa fai ed interpreti correttamente le cose sopra descritte.

</details>
---

#### Due note a cui fare molta attenzione per gli utenti Windows
1. Questo repository TAL fa uso di collegamenti simbolici (symlink), poiché aiutano ad evitare duplicazioni inutili e indesiderate di file, ed aiutano a mantenere le cose ben organizzate e facilmente accessibili. Tieni presente che fino alle versioni recenti di Windows 10, Windows non poteva gestire i collegamenti simbolici in modo completamente soddisfacente.
Trattandosi però di una versione di Windows relativamente recente è ora possibile (e vi consigliamo di farlo) attivare la gestione dei veri e propri symlink attivando la "modalità sviluppatore" ("developer mode"). Tutte queste cose sono spiegate in un passaggio precedente. Se non sapevi di questo aggiornamento quando installi git, dovresti disinstallarlo e reinstallarlo come spiegato più sopra.

2. **Windows usa '\\' invece di '/'** (come Unix Based o anche come negli URL a cui accedi dal tuo browser) **per separare i nomi delle cartelle e delle sottocartelle incontrate quando si scorre lungo un percorso in una risorsa (file o cartella) situata nel tuo filesystem**. Pertanto, se sei su Windows, dovresti scrivere `~\TALight` invece di `~/TALight` e interpretare percorsi come `~/iltuopercorso/testo` come se avessimo scritto `~\iltuopercorso\testo` in questo tutorial. In altre parole, dovresti adattare le nostre istruzioni di conseguenza a questo avviso (ed anche adattare ulteriormente questi percorsi nel caso in cui tu abbia posizionato il repository clonato `TALight` in un posto diverso da quello che assumiamo).
Chiedi dov'è la tua cartella home con:

   ```bash
   cd $HOME
   ```
   
   oppure, più in breve, con
   
   ```bash
   cd ~
   ```

## Step 5: ottenere i binari TALight

TALight è composto da alcuni programmi:
un client, un server ed altre utilità destinate principalmente a chi crea problemi (problem maker). In linea di massima, di tutti questi programmi il risolutore (problem solver) necessita solo del client (installazione parziale) ma, per quello che costa a quel punto, gli suggeriamo di procurarsi anche il server (installazione completa). Infatti, il problem solver ha due modi diversi di interagire con un problema, che sono illustrati in [Tutorial 1 per Problem Solver - con server internet](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-with-internet-server) e in [Tutorial 2 per Problem Solver - con server locale](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-with-local-server), rispettivamente.

Nella cartella `rtal` di questo repository pubblico `TALight` trovi **Rust Turing Arena Light**. Questa è un'implementazione Rust della specifica Turing Arena Light. Attualmente offre tre programmi:
1. `rtal` (l'implementazione rust del client TALight)
2. `rtald` (l'implementazione rust del demone del server TALight)
3. `rtalc` (l'implementazione rust di un verificatore della consistenza del file `meta.yaml` che elenca i servizi di un problema)

Dopo aver scaricato questo repository, puoi compilare i file sorgente Rust di questi programmi per fare il build dei file binari da eseguire sulla tua macchina. L'alternativa è scaricare i binari resi disponibili per la tua piattaforma.

In questo Step&nbsp;5 dell'installazione ti mostriamo come:

<details><summary><strong>Build dei binari per la tua piattaforma</strong></summary>

**Compilare i binari per la tua piattaforma (è semplice)**

Ecco come fare il build di tutti questi programmi TALight per la tua architettura. Non spaventarti perché il processo è semplice e non avrai bisogno di sapere nulla di Rust: sarai seguito passo dopo passo.

* **Avrai prima bisogno di un'installazione funzionante del compilatore Rust e di Cargo.**\
Se non li possiedi già, il servizio ufficiale [rustup.rs](https://rustup.rs) della community di rust ti guiderà con istruzioni aggiornate attraverso i pochi semplici passaggi necessari per configurarli. Il servizio presuppone che tu abbia un terminale a tua disposizione.
* **Una volta che Rust è configurato, hai due opzioni per i tipi di build che intendi ottenere.**
  * La **Relase build** è di gran lunga più efficiente in termini di prestazioni.
  * La **Debug build** ti fornisce informazioni più dettagliate quando la usi.

  Per quello che costa, in realtà ti suggeriamo di ottenerli entrambi. Tuttavia, utilizzare la versione di debug (binari collocati nella cartella `~/TALight/rtal/target/debug`) piuttosto che la versione di release (binari collocati nella cartella `~/TALight/rtal/relase/release`) è una scelta pratica ed è la migliore, poiché può fornirti maggiori informazioni in caso di problemi. Puoi passare all'altra in quelle poche situazioni in cui hai bisogno di più prestazioni.

**Debug build**\
Per la build di questo progetto in modalità debug, spostati prima nella directory `rtal` di questo repository come scaricato sul tuo computer locale, quindi esegui il comando:
```bash
cargo build
```
Troverai quindi i binari compilati in `target/debug/`.

**Release build**\
Per la build di questo progetto in modalità release, spostati prima nella directory `rtal` di questo repository come scaricato sul tuo computer locale, quindi esegui il comando:
```bash
cargo build --release
```
Troverai quindi i binari compilati in `target/release/`.

</details>
---

<details><summary><strong>Come scaricare i binari per la tua piattaforma</strong></summary>

**Come scaricare i binari per la tua piattaforma**

Qui ti mostriamo come scaricare l'archivio adatto alla tua architettura, decomprimerlo, posizionare correttamente i binari e assicurarci che ricevano i permessi di esecuzione necessari.

Vai alla [pagina di download dei binari](https://github.com/romeorizzi/TALight/releases/) e scegli il binario `rtal` corretto per la tua piattaforma e scarica il file compresso. Per Windows, i binari dovrebbero funzionare ugualmente bene su un processore Intel o AMD, tuttavia hai due diverse opzioni (32 bit e 64 bit) e puoi [vedere qui](https://support.microsoft.com/it-it/windows/windows-a-32-bit-e-a-64-bit-domande-frequenti-c6ca9541-8dce-4d48-0415-94a3faa2e13d) per istruzioni su come scoprire quale dei due è quello giusto per la tua macchina (oggi quasi sempre a 64 bit).

Supponiamo che tu abbia già clonato o scaricato questo repository posizionandolo nella tua cartella home. Ti consigliamo di posizionare l'archivio compresso scaricato nella cartella denominata `~/TALight/rtal/target/debug`. Questo percorso rientra nella copia di questo repository sul tuo computer locale (per creare sottocartelle puoi usare il comando `mkdir`).
Dopo aver posizionato il file corretto per la tua piattaforma sul tuo computer locale, procedi come segue.

Hai scaricato un file .zip. Per decomprimere questo file usa qualsiasi utility come 7-Zip, WinZip oppure esegui un comando come `unzip` da un terminale:
```bash
unzip filename.zip
```
Se tutti i tuoi tentativi di decomprimere il file falliscono, prova con un secondo download (dopo aver scaricato con un nome diverso o in una cartella diversa, puoi anche controllare con il comando `diff` se i due download del file sono identici; se lo sono, è quindi possibile escludere un problema di trasmissione). Se arrivi qui, contattaci e chiedici aiuto.

</details> 
---

<details><summary><strong>Controlla che i binari che hai funzionino</strong></summary>

**Qui controlliamo che i binari che hai funzionino**
Partiamo dal presupposto che tu abbia creato i tuoi binari o scaricato e decompresso il file archiviato come spiegato sopra.
Nel primo caso si sta andando per un'installazione completa e, se si apre un terminale e si esegue:

```bash
ls -l ~/TALight/rtal/target/debug/rtal*
```

allora, tra le altre, dovresti ottenere tre righe che assomigliano a

```bash
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
-rwxrwxr-x 2 romeo romeo 28010032 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtalc
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
```

**Nota:** se scarichi l'archivio invece di compilarlo, allora hai solo il programma client TALight (installazione parziale). Inoltre, il nome di questo binario sarà `rtal.exe` anziché `rtal`. Considera che la prima opzione è per fare il build dei tuoi binari. Pertanto, se hai preferito il download di root, è probabile che tu sia un utente inesperto o un utente senza diritti sulla macchina e finisci in una categoria "utente protetto". Individueremo le principali implicazioni di questa differenza nel seguito del tutorial, che è altrimenti scritto prendendo come riferimento l'installazione completa.

Oltre al nome del file e al loro numero, ciò che conta nelle righe di output qui sopra sono i tre caratteri 'x' nella stringa dei permessi: `-rwxrwxr-x`. Ciò significa che il file ha tutti e tre i permessi di esecuzione. Nel caso in cui non si disponga di questi tre caratteri 'x', è necessario assegnare i permessi di esecuzione a questi file binari.

<details><summary>Come posso assegnare i permessi ad un file?</summary>

Per cambiare i permessi di un file usa il comando bash `chmod`. Ad esempio, eseguire il seguente comando per concedere l'autorizzazione all'esecuzione ('x'), per il file rtal, a tutti gli utenti (a).

<code>
chmod a+x rtal
</code>
Se hai bisogno di saperne di più su un comando `bash` come `chmod`, puoi leggere le pagine di manuale per il comando scrivendo:

```bash
man chmod
```
Al giorno d'oggi spesso è ancora più conveniente cercare aiuto e istruzioni nel web, ma è anche bene che tu conosca questi sistemi di documentazione vecchio stile, ma ufficiali e specifici per la tua piattaforma e installazione. Questi fanno parte di ciò che l'interazione del terminale ha da offrirti.

</details>
---

Ora puoi verificare che i binari che hai ottenuto funzionino correttamente chiedendo loro di visualizzare la pagina di aiuto principale. Lo fai assegnando loro il parametro `--help`, come:

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

Ovviamente, se hai scaricato i binari invece di compilarli, non puoi eseguire la seconda e la terza azione, e per la prima dovresti digitare

```bash
~/TALight/rtal/target/debug/rtal.exe --help
```

Per saperne di più sui parametri e sui sottocomandi di questi tre comandi `TALight` fare riferimento ai Tutorial per il Problem Solver e al Tutorial per il Problem Maker. Nel passaggio successivo e finale di questa guida all'installazione spieghiamo come configurare il tuo ambiente in modo che tutto sia comodamente accessibile. Se imposti tutto secondo le nostre indicazioni, allora tutti i nostri comandi possono essere presi alla lettera anche nei tutorial successivi.

</details>
---

## Step 6: impostazione del percorso della variabile d'ambiente

Dover ricordare e digitare l'intero percorso `~/TALight/rtal/target/debug/` per poter usare i comandi `TALight` sembrerà in breve tempo troppo lungo e faticoso.

Ci sono molti modi per risolvere questo fastidio, li elenchiamo dalle soluzioni più veloci alle migliori.

Innanzitutto, descriviamo cosa deve essere fatto e come farlo assumendo che tu abbia una shell `bash`. Poi, tratteremo i fastidi da affrontare per far funzionare le cose quando non hai la shell.

* **Aggiungi il percorso `$HOME/TALight/rtal/target/debug/` alla tua variabile d'ambiente `PATH` e definisci la variabile d'ambiente `TAL_HOME`**\
  Per fare ciò, inserisci le seguenti due righe di comando nella Git Bash.

  ```bash
  PATH=$PATH:$HOME/TALight/rtal/target/debug/
  export TAL_HOME="$HOME/TALight"
  ```
  Dovrai farlo su ogni terminale da cui vuoi inviare comandi TALight.

  Se vuoi che questa modifica si applichi a tutti i terminali che accendi in futuro, aggiungi le seguenti due righe al tuo file `~/.bashrc`:

  ```bash
  export PATH="$PATH:$HOME/TALight/rtal/target/debug"
  export TAL_HOME="$HOME/TALight"
  ```

  Nota che questo non avrà effetto sui terminali già aperti nel momento in cui hai aggiunto la riga e salvato la nuova versione del tuo file `~/.bashrc`.
Ad esempio, non avrà effetto sul terminale da cui hai modificato il file o avviato l'editor. Se vuoi che abbia effetto anche su uno di questi terminali basta fare:

  ```bash
  source ~/.bashrc
  ```

* **Raccogli i collegamenti simbolici (symlinks), di tutti i tuoi file binari utili, in una cartella resa accessibile tramite la variabile d'ambiente `PATH`**\
  Questa è una soluzione più comoda ed, una volta creata la cartella, puoi usarla anche in futuro e ti aiuterà a mantenere organizzati i tuoi file binari.\
  Questo approccio può essere applicato su qualsiasi piattaforma che consente simlink (o hardlink), come Windows, ed in particolare con Git Bash.
  
  Da Git Bash, lancia i seguenti comandi:
  ```bash
  mkdir ~/.bin
  cd ~/.bin
  ln -s ~/TALight/rtal/target/debug/rtald ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtalc ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtal ~/.bin/
  ln -s ~/TALight/TAL_utils/problem_solver/TA_send_txt_file.py ~/.bin/ 
  ```
  
  Quindi aggiungi le seguenti righe alla fine del tuo file `~/.bashrc`.

  ```bash
  export PATH="$PATH:$HOME/.bin"
  export TAL_HOME="$HOME/TALight"
  ```
  
Quando si definisce la variabile d'ambiente `TAL_HOME` si suppone che questo repository sia stato clonato come figlio diretto della propria directory home, che è la scelta consigliata. In caso contrario, dovresti ovviamente adattare di conseguenza i nostri comandi espliciti alla tua situazione, sia qui che altrove.

  Inoltre, come prima, ricorda che questo aggiornamento sarà effettivo solo per i terminali che aprirai dopo aver modificato il file `~/.bashrc`.
  Se vuoi che i terminali vecchi ottengano l'aggiornamento, puoi eseguire da loro il comando:
  ```bash
  source ~/.bashrc
  ```
Per quelli con Windows e senza shell, aggiungi il percorso `~/.bin` alla variabile d'ambiente `PATH`. Ed, inoltre, introduci anche una nuova variabile d'ambiente `TAL_HOME` definita in analogia a quanto esplicitamente mostrato sopra.

\
In ogni caso, puoi verificare che i comandi `TALight` siano ora direttamente accessibili con

```bash
rtal --help
```
e

```bash
rtald --help
```

Inoltre, se hai scaricato i binari invece di compilarli, non puoi eseguire la seconda azione, e per la prima dovresti digitare:

```bash
rtal.exe --help
```

**Cosa succede se non hai la shell `bash`**

Ora supponiamo che tu sia su Windows e che non sia possibile installare una shell `bash`, come ad esempio il Git Bash fornito con git.

Quando i file binari e i file dei problemi sono al loro posto con i permessi corretti, allora puoi già chiamare il client TALight dal `CMD`. Ma piuttosto che usare gli esempi nei nostri tutorial alla lettera, dovresti quindi adattare la loro sintassi di conseguenza.

Come negli URL (i localizzatori di risorse uniformi utilizzati ad esempio nei browser), qualsiasi shell utilizza '/' per separare i nomi delle directory quando si scorre lungo un percorso nel filesystem. Al contrario, `PowerShell` e `CMD` usano '\' come nell'anti-standard di Windows. Pertanto, se sei su `CMD` o imposti cose come variabili d'ambiente attraverso i sistemi interni di Windows, allora dovresti scrivere `~\TALight` invece di `~/TALight` e interpretare scritti come `~/iltuopercorso/test` come se avessimo scritto `~\iltuopercorso\testo` in questo tutorial.

Se vuoi chiamare `rtal`, o qualsiasi altra utility, senza dover specificare ogni volta l'intero percorso, puoi aggiornare la variabile di ambiente PATH da una interfaccia grafica di Windows. Puoi facilmente trovare le istruzioni su come funziona in Internet; l'interfaccia grafica dipende dalla versione di Windows, ma la sintassi rimane la stessa da versione a versione.
Per ottenere la sintassi che funziona, puoi provarla prima dal `CMD`. Ti viene detto che la sintassi che stai utilizzando è diversa da quella che utilizzerai da una shell come bash. In particolare:

1. il separatore dei vari percorsi elencati all'interno della variabile `PATH` è `;` invece di `:`

2. usa gli spazi con `\`

3. per fare riferimento al valore corrente di `PATH` (o qualsiasi altra variabile d'ambiente) si scrive `%PATH%` anziché `$PATH`.
   Quindi, per esempio, potresti finire per scrivere qualcosa come:
```
    SET "PATH=%PATH%;C:\Program Files\TALight"
```

Tuttavia, ti suggeriamo di creare la cartella `TALight` (dove posizionare il binario `rtal`) nella tua cartella home (puoi trovarla con `cd %HOME%` o semplicemente `cd ~`).

<details><summary>DESCRIZIONE IN LUNGO per come impostare le variabili di ambiente su Windows</summary>

Windows 10, 8.1, 8

Aprire il menu start,

```
Digitare Modifica variabili d'ambiente (Edit environment variables)
Apri l'opzione Modifica le variabili di ambiente di sistema (Edit the system environment variables)\
Aprire le opzioni 
Click sul bottone Variabili d'ambiente (Environment variables...)
Lì vedi due caselle, nella casella Variabili di sistema (System Variables) trovi il percorso della variabile
Click su Modifica (Edit)
Si apre una finestra, fai clic su Nuovo (New)
Digitare il percorso della directory del tuo file .exe o batch (per directory, ovvero cartella, intendiamo escludere il nome del file dal percorso)
Click Ok su tutte le finestre aperte e avviare un nuovo terminale (quello precedentemente aperto non sarà interessato dalla modifica).
```
</details>

DESCRIZIONE IN BREVE:
Devi inserire il percorso del tuo file .exe nel percorso della variabile di ambiente. Per farlo vai su:
    "Risorse del computer -> proprietà -> avanzate -> variabili di ambiente -> percorso" ("My computer -> properties -> advanced -> environment variables -> path")
e modificare il percorso per aggiungere la directory di .exe.

Nel caso in cui ricevi messaggi di errore che si lamentano del fatto che `rtal` non è stato trovato, controlla il percorso.
Nel caso in cui ricevi messaggi di errore che lamentano che non disponi delle autorizzazioni appropriate per eseguirlo, probabilmente sei su Windows e dovresti istruirlo (o imparare come) ad avviare il terminale come amministratore.
Nel caso in cui ricevi messaggi di errore che lamentano il fatto che il file rtal appena scaricato non è eseguibile, dovresti dire al tuo sistema che dovrebbe considerarlo come eseguibile.


## Step 7: installa ConEmu e impara a usarlo come terminale

Questo step non è strettamente necessario ma spieghiamo perché vale la pena farlo.
Sia i creatori di problemi (problem maker) che i risolutori (problem solver) devono utilizzare il terminale per eseguire `rtald` sulle loro macchine e anche per avere un accesso diretto ai servizi TALight. Se avvii sia `rtald` che `rtal` sulla tua macchina locale per vedere come interagiscono (una necessità per i problem maker, ma anche una modalità che spesso può essere conveniente per i problem solver), allora avere un terminale che puoi dividere in più pannelli ridimensionabili migliorerà significativamente la tua esperienza utente e ti eviterà di perdere molto tempo durante la fase di debug. Sappi che le schede non sostituiscono i pannelli.

Su Windows, una soluzione eccellente è [ConEmu](https://conemu.github.io/).

<details><summary><strong>ConEmu: installazione ed avvio all'uso prime istruzioni</strong></summary>

Dopo aver pigiato il tasto "Download" offerto sulla [pagina ufficiale di ConEmu)](https://conemu.github.io/), seleziona "ConEmu Preview+Alpha, Installer (32-bit, 64-bit)" come raffigurato in figura:
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/ConEmu_download.png)
quindi procedi con l'installazione.

Per utilizzare `ConEmu` apri la `GitBash` (non il `cmd` che ha i suoi ben noti limiti) nel seguente modo:

* digita sulla tastiera "Win+Shift+W" (o scegliere l'opzione "Finestra nuova console")
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console1.png)

* assicurati di aver impostato la GitBash come selezione per la nuova console, e spunta l'opzione per dividere lo schermo
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console2.png)
In questo modo si avrà una finestra divisa in due pannelli terminali.\
La combinazione GitBash + ConEmu migliora l'esperienza di utilizzo del terminale per gli utenti Windows.

</details>


## Where to go next

L'installazione è completata. Ora puoi passare alla guida utente di TALight contenuta nella Sezione [Come usare TALight](https://github.com/romeorizzi/TALight/wiki/IT_How-to-use-TALight) di questa Wiki, che comprende una sequenza di tre tutorial (vedi l'indice Wiki qui sotto). Anche se aspiri a diventare un Problem Maker, ti consigliamo di leggerli nel loro ordine. Seguire questi tutorial richiede pochissimo tempo ed è meno impegnativo poiché hai già installato tutto. Inoltre, con [Tutorial 1 per Problem Solver - con server internet](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-with-internet-server) vedi già come accedere ai problemi TALlight serviti dal cloud come Problem Solver. Visto che sei arrivato fino a qui, ti consigliamo vivamente di fare questo primo passo, e poi vedrai.


***

### Directions:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Presentazione](https://github.com/romeorizzi/TALight/wiki/IT_Home)
* [Cos'è TALight - Introduzione Generale](https://github.com/romeorizzi/TALight/wiki/IT_TALight-General-Introduction)
* [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser)
* [Installazione TALight](https://github.com/romeorizzi/TALight/wiki/IT_TALight-Installation)
  * [Installazione su Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Unix-Based)
  * [Installazione su Windows](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Windows)
* [Come usare TALight](https://github.com/romeorizzi/TALight/wiki/IT_How-to-use-TALight)
  * [Tutorial 1 per Problem Solver - con server internet](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-with-internet-server)
  * [Tutorial 2 per Problem Solver - con server locale](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-with-local-server)
  * [Tutorial per Problem Maker](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Maker-Tutorial)
