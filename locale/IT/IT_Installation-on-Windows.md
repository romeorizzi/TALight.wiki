Se non vuoi o non puoi scaricare e installare programmi sul tuo PC, allora puoi accedere ai servizi di TALight tramite un browser (vai alla sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser) per saperne di più).

## INSTALLAZIONE SU WINDOWS

Di seguito troverai gli step da seguire per un'installazione completa di TALight su sistema operativo Windows.

I passaggi&nbsp;1 e&nbsp;2 sono consigliati; sono però essenziali e obbligatori se desideri collaborare su un repository di git. Nota che ti faremo installare `git` per fornirti un interprete `bash` in maniera efficiente. Un interprete `bash` funzionante ed un emulatore di terminale sono strettamente necessari (non funzioneranno né `CMD` né `PowerShell`).


## Step 1: aggiorna Windows con la versione 2017 **Creators Update**

**Creators Update** è un aggiornamento gratuito ed importante. Per verificare se hai già eseguito l'upgrade per i Creators Update, o come eseguirlo in questo momento (nel caso in cui non sia aggiornato), è [spiegato qui in dettaglio](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/):

[https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/)

Se non conosci questo aggiornamento, puoi ottenere dei suggerimenti sul potenziamento generale e sulle nuove funzionalità che comporta e che dovrebbero interessarti anche solo come utente base: [qui](https://www.computerhope.com/jargon/c/creators-update.htm) e [qui](https://www.howtogeek.com/278132/whats-new-in-windows-10s-creators-update/). Nota, tuttavia, che non ti stiamo obbligando ad aggiornare i tuoi driver; infatti se sei soddisfatto dei tuoi driver potresti non avere nessun motivo di aggiornarli.

## Step 2: attivare la "developer mode" ("modalità sviluppatore")

Questo non è strettamente necessario per i problem solver che non hanno interesse né a diventare problem maker e nemmeno a condividere progetti open source, ma renderà il tuo ambiente Windows un sistema operativo più adeguato per la nostra situazione. In particolare, la caratteristica che ci interessa è la gestione dei symlink (dei veri e propri collegamenti simbolici) che evita problemi che possono incorrere quando si collabora nei repository.

Puoi trovare le istruzioni qui:
[https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development)

**Nota:** quando installi Git Bash ti viene data la possibilità di attivare i collegamenti simbolici (symlink). Se hai perso questa opzione per strada, o avevi già installato Git Bash prima di installare questo aggiornamento, allora dovresti disinstallare e reinstallare git con Git Bash come spiegato nella sezione successiva.

## Step 3: verificare di avere o installare: git + l'emulatore di terminale GitBash

Hai bisogno di due risorse utili:
1. Sicuramente di un emulatore di terminale che ti offra una shell come bash o zsh. Tieni presente che né cmd né Powershell mettono a disposizione ciò che ci serve. Anche nelle sezioni successive di questo tutorial, quando diciamo "terminale" intendiamo effettivamente **terminale** (o **emulatore di terminale**) e non solo un suo surrogato (deve offrire una shell come `bash` o `zsh`).
2. Inoltre, avere git è altamente consigliato (ed essenziale se vuoi essere un problem maker o vuoi collaborare in progetti open source).

Ecco come ottenerli entrambi: se hai già installato git sul tuo computer e sei stato abbastanza prudente da optare per l'installazione che include anche un terminale bash, allora dovresti ripetere l'installazione (se eseguita prima dei Creators Update e dell'aggiornamento alla modalità 'Developer Mode'). Altrimenti, puoi ottenere git + GitBash ora come segue.

Il tutorial [Per Iniziare - Installing-Git](https://git-scm.com/book/it/v2/Per-Iniziare-Installing-Git) della [Community di Git](https://git-scm.com/community) ti darà le istruzioni aggiornate su come installarlo sulla tua macchina.

Di seguito ti indichiamo due importanti consigli da seguire nel processo di installazione:

1. **Segui il loro suggerimento (e l'opzione predefinita) per ottenere Git Bash**\
(come si suol dire: "Scopriremo di più su queste cose più tardi, ma per ora è sufficiente dire che sono cose che vuoi").

2. **Chiedi di attivare il supporto per i symlinks (collegamenti simbolici).**\
**Avviso:** anche se questa è un'ottima cosa da fare, non è l'opzione predefinita poiché le versioni di Windows prima dei Creators Update non potevano gestire i collegamenti simbolici in modo nativo (assicurati di avere già quell'aggiornamento prima di installare git. Per fare ciò segui [queste istruzioni](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/).

**Dove attivare i symlinks per Git Bash:** ecco di seguito uno screenshot della finestra di dialogo di installazione, dove puoi attivare i collegamenti simbolici per Git Bash

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/Git_Bash_install_enable_symbolic_links_601x500.png)

Anche se non fai nessun altro uso avanzato di git, averlo installato sul tuo pc semplificherà altri step presenti nel processo di installazione da seguire e, ancora più importante, ti permetterà di connetterti meglio a questo repository o ad altri (possibilmente di problemi presenti su TALight). Anche se non intendi contribuire al loro sviluppo, questa installazione ti permette di avere maggiore facilità nel mantenere aggiornata la tua versione locale e di ottenere nuovi esercizi e/o funzionalità che sono attualmente in fase di sviluppo.

Dopo che `git` è stato installato e configurato, ti consigliamo di avere almeno un'idea approssimativa di ciò che git ti può offrire. Anche in questo caso, la [[Pagina della documentazione della community di Git](https://git-scm.com/doc) è ideale per ottenere indicazioni.
Possiamo anche consigliarti di vedere questo [video introduttivo](https://www.youtube.com/watch?v=uR6G2v_WsRA).

Le ragioni principali per cui dovresti entrare a far parte della community di git sono molteplici: non solo git ti offre servizi importanti (gratuiti e solidi) come backup e directory che puoi condividere in semplicità tra i tuoi dispositivi per non perdere il lavoro svolto, ma ti offre anche gli strumenti per collaborare nei tuoi progetti e, di fatto, è il portale principale per i progetti open source (git è stato progettato da Linus Torvalds per ampliare i suoi progetti riguardanti lo sviluppo del sistema operativo Linux ad un'ampia dimensione collaborativa). Non solo TALight è un software open source, ma prevediamo e favoriamo l'interazione tra problem makers di paesi/regioni differenti (ma magari della stessa disciplina), in modo tale che possano collaborare a progetti didattici di stesso interesse.

Noi ti richiediamo di ottenere `git` come descritto poco sopra, a meno che non conosci un metodo più conveniente per ottenere una shell `bash`. Un interprete `bash` funzionante ed un emulatore di terminale (non vanno bene né `CMD` né `PowerShell`) sono strettamente necessari. Dato che ci sei, installa `git` al meglio, in modo da essere pronto ad usarlo quando ci sarà l'occasione.

## Step 4: clonare il repository TALight

1. apri una shell (cioè un terminale)
2. vai alla tua home directory (`cd ~`) e scrivi:
```bash
git clone -c core.symlinks=true https://github.com/romeorizzi/TALight.git
```
per clonare il contenuto di questo repository.

<details>
<summary>Maggiori dettagli su questo...</summary>

Puoi anche clonare e/o posizionare la cartella TALight in qualsiasi altra cartella di tua preferenza, purché tu interpreti le istruzioni che seguono di conseguenza. Infatti, di seguito assumeremo che `~/TALight` sia il path di questo repository così come clonato sul tuo sistema, ovvero, supponiamo che questo repository sia stato clonato come figlio diretto della tua directory home, che è la scelta che consigliamo. In caso contrario, dovresti adattare i nostri comandi alla tua situazione, sia qui che in seguito. 
Anche in futuro, sarai libero di rinominare o di spostare la tua cartella TALight altrove, purché adatti tutte le nostre istruzioni di conseguenza (non temere: spostare/rinominare la cartella home di un repository sul tuo computer locale non la disconnetterà dall'originale repo nel cloud, puoi comunque aggiornarlo facendo un git pull anche dopo aver cambiato il nome in locale). Per esempio, se usi programmi come Github Desktop per gestire i tuoi repository git (anche se ti suggeriamo di utilizzare il terminale bash), ti viene data la possibilità di scegliere la posizione sul tuo computer locale. Sentiti libero di posizionare la tua cartella repo in base alle tue preferenze. Lo chiameremo comunque `~/TALight` nelle nostre istruzioni. Sostituisci semplicemente `~/TALight` con il tuo path. Ad esempio, `~/testo` diventerà `~/iltuopercorso/testo`.

Nota: clonare un repository è molto meglio che scaricarlo, perché clonandolo ti connetti direttamente al repository. Anche se non hai intenzione di contribuire attivamente al progetto, la clonazione ti torna utile poiché, per ottenere gli aggiornamenti di TALight, puoi semplicemente eseguire il comando `git pull` da qualsiasi cartella del repository. Con questa funzione otterrai istantaneamente le nuove versioni degli esercizi e/o funzionalità, magari anche quelle che attualmente sono in fase di sviluppo. (Nel caso in cui hai modificato alcuni file del repository, si verificherà un conflitto. Ciò impedirà l'aggiornamento del nuovo contenuto (altrimenti le tue modifiche andrebbero perse). Se ti trovi bloccato in questa situazione e non vuoi eliminare i file modificati prima di fare il pull della versione ufficiale del repository, puoi semplicemente spostare i file modificati in un'altra cartella o rinominarli con nomi diversi e nuovi in modo che il conflitto, ovvero il rischio di perdere il lavoro svolto, venga risolto.)

**Nota:** Se preferisci gestire i repository da uno strumento che ti fornisce un'interfaccia grafica come [gitkraken](https://www.GitKraken.com/) sei libero di farlo, purché tu sappia come opera questo tool ed interpreti correttamente le cose sopra descritte.

</details>
---

#### Due note a cui fare molta attenzione per gli utenti Windows
1. Questo repository TALight fa uso di symlink (collegamenti simbolici), in quanto questi aiutano ad evitare la generazione di duplicazioni inutili e indesiderate di file; inoltre aiutano a mantenere le cose ben organizzate e facilmente accessibili. Tieni presente che fino alle versioni recenti di Windows 10, Windows non aveva la possibilità di gestire i collegamenti simbolici in modo completamente soddisfacente.
Trattandosi però di una versione di Windows relativamente recente è ora possibile attivare la gestione dei veri e propri symlink (e vi consigliamo di farlo) attivando la "developer mode" (modalità sviluppatore). Tutte queste cose sono spiegate in dettaglio in un passaggio precedente, in cui sono presenti anche le singole istruzioni da seguire. Se non sapevi di questo aggiornamento, quando hai installato git, dovresti disinstallarlo e reinstallarlo nuovamente, come spiegato più sopra.

2. **Windows usa '\\' invece di '/'** (come Unix Based o anche come negli URL a cui accedi dal tuo browser) **per separare i nomi delle cartelle e delle sottocartelle quando si scorre lungo un percorso in una risorsa (file o cartella) situata nel tuo filesystem**. Pertanto, se sei su Windows, dovresti scrivere `~\TALight` invece di `~/TALight` e interpretare i percorsi come ad esempio `~/iltuopercorso/testo` nel seguente modo: `~\iltuopercorso\testo`. In altre parole, dovrai adattare le nostre istruzioni di conseguenza; oltre che adattare anche i percorsi (nel caso in cui tu abbia posizionato il repository clonato `TALight` in un posto diverso da quello che assumiamo).
Per sapere dov'è la tua cartella home esegui il comando:

   ```bash
   cd $HOME
   ```
   
   oppure, più in breve, con:
   
   ```bash
   cd ~
   ```

## Step 5: ottenere i binari TALight

TALight è composto da alcuni programmi: 
un client, un server ed altre utilità destinate principalmente a chi crea problemi (problem maker). In linea di massima, di tutti questi programmi, il problem solver necessita solo del client (installazione parziale) ma, per quello che costa, gli suggeriamo di procurarsi anche il server (installazione completa). Infatti, il problem solver ha due modi differenti per interagire con un problema; e sono illustrati rispettivamente in [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) e in [Tutorial 2 per Problem Solver - con server locale da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-local-server).

Nella cartella `rtal` di questo repository `TALight` trovi **Rust Turing Arena Light**. Questa è un'implementazione Rust specifica per Turing Arena Light. Attualmente offre tre programmi:

1. `rtal` (l'implementazione rust del client TALight)
2. `rtald`(l'implementazione rust del demone del server TALight)
3. `rtalc` (l'implementazione rust di un verificatore di consistenza per il file meta.yaml, che elenca i servizi di un problema)
Dopo aver scaricato questo repository, puoi compilare i file sorgenti Rust di questi programmi per fare il build dei file binari da eseguire sulla tua macchina. L'alternativa è scaricare i binari resi disponibili per la tua piattaforma.

In questo Step&nbsp;5 dell'installazione ti mostriamo come:

<details><summary><strong>Fare il build dei binari per piattaforma che usi</strong></summary>

**Compilare i binari per la tua piattaforma (è semplice)**

Ecco come fare il build di tutti questi binari TALight per la tua architettura. Non spaventarti perché il processo è molto semplice e non avrai bisogno di sapere nulla di Rust: ti seguiremo passo dopo passo.

* **Avrai prima bisogno di un'installazione funzionante del compilatore Rust e di Cargo.**\
Se non li possiedi già, il servizio ufficiale [rustup.rs](https://rustup.rs) della community di rust ti guiderà con istruzioni aggiornate attraverso i pochi semplici passaggi necessari. Il servizio presuppone che tu abbia un terminale a tua disposizione. Se invece Rust è già installato sulla tua macchina, ma non all'ultima versione, ti consigliamo di aggiornarlo (anche ove non dovessero emergere problemi nella compilazione dei sorgenti TALight, è buona pratica mantenere Rust aggiornato per includere ogni suo miglioramento e sicuri della sua garanzia di retrocompatibilità funzionale). Se hai installato Rust via `rustup`, conviene  semplicemente lanciare da terminale:
```bash
rustup update
```
prima di utilizzare Rust per ottenere nuovi binari. 


* ** Una volta che Rust è configurato, hai due opzioni per il tipo di build che intendi ottenere:**
  * La **Release build**: è di gran lunga più efficiente in termini di prestazioni.
  * La **Debug build**: ti fornisce informazioni più dettagliate quando la usi.

Per quello che costa, in realtà ti suggeriamo di farli entrambi. Tuttavia, utilizzare la versione di debug (i binari sono collocati nella cartella `~/TALight/rtal/target/debug` al posto della versione di release (i binari sono collocati nella cartella `~/TALight/rtal/target/release`) è una scelta pratica e migliore, perché può fornirti maggiori informazioni in caso di problemi. Puoi comunque passare dalla modalità debug alla versione release per quelle poche volte in cui potresti avere bisogno di più prestazioni.

**Debug build**\
Per la build di questo progetto in modalità debug, spostati prima nella directory `rtal` di questo repository sul tuo computer locale, ed esegui il comando:
```bash
cargo build
```
Dopo questo comando troverai i binari compilati in `target/debug/`.

**Release build**\
Per la build di questo progetto in modalità release, spostati prima nella directory `rtal` di questo repository sul tuo computer locale, ed esegui il comando:
```bash
cargo build --release
```
Dopo questo comando troverai i binari compilati in `target/release/`.

</details>
---

<details><summary><strong>Scaricare i binari per la piattaforma che usi</strong></summary>

**Come scaricare i binari per la tua piattaforma**

Di seguito ti mostriamo come scaricare l'archivio adatto alla tua architettura, decomprimerlo, posizionare correttamente i binari e assicurarci che ricevano i permessi di esecuzione necessari.

Vai alla [pagina di download dei binari](https://github.com/romeorizzi/TALight/releases/), scegli il binario `rtal` corretto per la tua piattaforma e scarica il file. Per Windows, i binari dovrebbero funzionare bene sia su processori Intel sia AMD, tuttavia hai due diverse opzioni da scegliere (32 bit e 64 bit) e puoi [vedere qui](https://support.microsoft.com/it-it/windows/windows-a-32-bit-e-a-64-bit-domande-frequenti-c6ca9541-8dce-4d48-0415-94a3faa2e13d) per ottenere le istruzioni su come capire quale delle due alternativa è quella corretta per la tua macchina (oggi quasi tutti i pc hanno 64 bit).

Ora supponiamo tu abbia già clonato o scaricato questo repository posizionandolo nella tua cartella home. Ti consigliamo di posizionare il file compresso che hai appena scaricato nella cartella denominata: `~/TALight/rtal/target/debug`. Ci riferiamo a questo path del nostro repository precedentemente scaricato/clonato sul tuo computer locale (se hai bisogno di creare sottocartelle dal terminale puoi usare il comando `mkdir`). 
Dopo aver posizionato il file corretto nel tuo computer locale, procedi come segue.

Hai scaricato un file .zip. Per decomprimere questo file puoi usare qualsiasi strumento come 7-Zip o WinZip, oppure puoi eseguire il seguente comando da un terminale:
```bash
unzip filename.zip
```
Se tutti i tuoi tentativi di decomprimere il file falliscono, prova con un secondo download (dopo aver scaricato con un nome diverso o in una cartella diversa, puoi anche verificare con il comando `diff` se il contenuto dei due download è lo stesso; se lo sono, puoi escludere un problema di trasmissione). Se arrivi a questo punto di stallo, contattaci e chiedici aiuto.

</details> 
---

<details><summary><strong>Controllare che i binari che hai funzionano</strong></summary>

**Di seguito controlliamo che i binari che hai funzionano**
Partiamo dal presupposto che tu abbia compilato i tuoi binari, o scaricato e decompresso il file archiviato come spiegato sopra. In entrambi i casi, se apri un terminale ed esegui:

```bash
ls -l ~/TALight/rtal/target/debug/rtal*
```

allora, tra le altre, dovresti vedere qualcosa del tipo:

```bash
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
-rwxrwxr-x 2 romeo romeo 28010032 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtalc
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
```

**Nota:** se scarichi l'archivio invece di compilarlo, allora hai solo il programma client TALight `rtal` (installazione parziale). Inoltre, il nome di questo binario sarà `rtal.exe` invece di `rtal`. Tieni in considerazione che la prima opzione deve essere quella di compilare i file binari. Pertanto, se hai preferito il download di root, è probabile che tu sia un utente inesperto o un utente senza i permessi sulla macchina e di conseguenza finisci in una categoria di "utente protetto". Individueremo le principali implicazioni di questa differenza nel seguito del tutorial, che è scritto prendendo come riferimento l'installazione completa.

In ogni caso, ciò che conta qui sono i tre caratteri 'x' nella stringa dei permessi: `-rwxrwxr-x`. Questo significa che il file ha tutti e tre i permessi di esecuzione. Nel caso in cui non disponi di questi tre caratteri 'x', dovresti assegnare i permessi di esecuzione a questo file binario.

<details><summary>Come posso assegnare i permessi ad un file?</summary>
Per cambiare i permessi di un file usa il comando bash `chmod`. Ad esempio, eseguire il seguente comando per concedere l'autorizzazione all'esecuzione ('x'), per il file rtal, a tutti gli utenti (a).

<code>
chmod a+x rtal
</code>
Se hai bisogno di saperne di più sul comando `chmod`, puoi leggere le pagine del manuale scrivendo:

```bash
man chmod
```

Al giorno d'oggi risulta spesso più conveniente cercare aiuto e istruzioni direttamente sul web, ma è anche buona cosa che tu conosca questi sistemi di documentazione in vecchio stile, ma comunque ufficiali e specifici per la tua piattaforma. Questi fanno parte di ciò che l'interazione con il terminale ha da offrirti.

</details>
---

Ora puoi verificare che i binari ottenuti funzionano correttamente, chiedendo loro di visualizzare la pagina di help. Lo fai assegnando loro il parametro `--help`, come segue:

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

Ovviamente, se hai scaricato i binari invece di compilarli, non puoi eseguire il secondo e il terzo comando; mentre per il primo dovresti digitare:

```bash
~/TALight/rtal/target/debug/rtal.exe --help
```

Per saperne di più sui parametri e sui sottocomandi di questi tre comandi principali offerti da `TALight`, devi fare riferimento ai Tutorial per il Problem Solver e al Tutorial per il Problem Maker. Nello step successivo e finale di questa guida, spieghiamo come configurare il tuo ambiente in modo che tutto sia comodamente accessibile. Se hai impostato tutto secondo le nostre indicazioni, allora i comandi che seguono possono essere presi alla lettera anche nei tutorial successivi.

</details>
---

## Step 6: impostazione del percorso della variabile d'ambiente

Dover ricordare e digitare l'intero percorso `~/TALight/rtal/target/debug/` per poter usare i comandi `TALight` sembrerà in breve tempo troppo lungo e faticoso.

Ci sono molti modi per risolvere questo problema, li elenchiamo di seguito, partendo dalle soluzioni più veloci alle soluzioni migliori.

Innanzitutto, descriviamo la procedura assumendo che tu abbia una shell `bash`. In un secondo momento, tratteremo le problematiche da affrontare nel caso in cui tu non possa usare la shell.

* **Aggiungi il percorso `$HOME/TALight/rtal/target/debug/` alla tua variabile d'ambiente `PATH` e definisci la variabile d'ambiente `TAL_HOME`**\
  Per fare ciò, inserisci le seguenti due righe di comando nella Git Bash.

  ```bash
  PATH=$PATH:$HOME/TALight/rtal/target/debug/
  export TAL_HOME="$HOME/TALight"
  ```
  Dovrai farlo su ogni terminale dal quale vuoi eseguire comandi TALight.

  Se vuoi che questa modifica si applichi a tutti i terminali che accendi in futuro, aggiungi le seguenti due righe al tuo file `~/.bashrc`:

  ```bash
  export PATH="$PATH:$HOME/TALight/rtal/target/debug"
  export TAL_HOME="$HOME/TALight"
  ```

  Nota che questo procedimento non avrà effetto sui terminali già aperti nel momento in cui hai applicato la modifica e salvato la nuova versione del file ~/.bashrc. 
  Ad esempio, non avrà effetto sul terminale da cui hai modificato il file o avviato l'editor. Se vuoi che abbia effetto anche sui terminali correnti basta digitare:

  ```bash
  source ~/.bashrc
  ```

* **Raccogli i collegamenti simbolici (symlinks), di tutti i tuoi file binari utili, in una cartella resa accessibile tramite la variabile d'ambiente `PATH`**\
  Questa è una soluzione comoda, ed una volta creata la cartella, puoi usarla anche in futuro e ti aiuterà a mantenere organizzati i tuoi file binari.\
  Questo approccio può essere applicato su qualsiasi piattaforma che consente simlink (o hardlink), come Windows, ed in particolare è possibile farlo con Git Bash.
  
  Da Git Bash, lancia i seguenti comandi:
  ```bash
  mkdir ~/.bin
  cd ~/.bin
  ln -s ~/TALight/rtal/target/debug/rtald ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtalc ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtal ~/.bin/
  ln -s ~/TALight/TAL_utils/problem_solver/TA_send_txt_file.py ~/.bin/ 
  ```
  
  Quindi aggiungi le seguenti righe alla fine del file `~/.bashrc`:

  ```bash
  export PATH="$PATH:$HOME/.bin"
  export TAL_HOME="$HOME/TALight"
  ```

  Quando si definisce la variabile d'ambiente `TAL_HOME`, si suppone che questo repository sia stato clonato come figlio diretto della propria directory home, che è la scelta che ti abbiamo consigliato. In caso contrario, dovresti adattare i nostri comandi alla tua situazione.
  Inoltre, come accennato prima, ricorda che questo aggiornamento avrà effetto solo sui terminali che aprirai dopo aver modificato il file `~/.bashrc`. Se vuoi che i terminali vecchi ottengano lo stesso aggiornamento, puoi eseguire su di loro il comando:

  ```bash
  source ~/.bashrc
  ```
Per chi ha Windows, ma non ha la possibilità di usare la shell, è necessario aggiungere il percorso `~/.bin` alla variabile d'ambiente `PATH`. Inoltre, bisogna anche introdurre una nuova variabile d'ambiente `TAL_HOME` definita in analogia a quanto esplicitamente mostrato sopra.

\
In ogni caso, puoi verificare che i comandi `TALight` siano ora direttamente accessibili tramite:

```bash
rtal --help
```
e

```bash
rtald --help
```

Inoltre, se hai scaricato i binari invece di compilarli, non puoi eseguire il secondo comando, mentre per il primo dovresti eseguire:

```bash
rtal.exe --help
```

**Cosa succede se non hai la shell `bash`**

Ora supponiamo che tu sia su Windows, ma senza la possibilità di installare una shell `bash`, come ad esempio Git Bash fornito con git.

Quando i file binari e i file dei problemi sono nei path indicati e con i permessi corretti, allora puoi richiamare il client TALight direttamente dal `CMD`. Questo implica che non dovrai usare gli esempi dei nostri tutorial alla lettera, ma dovrai adattare la loro sintassi di conseguenza.

Esattamente come negli URL, qualsiasi shell utilizza '/' per separare i nomi delle directory per scorrere lungo un percorso presente nel filesystem. Al contrario, `PowerShell` e `CMD` usano il carattere '\' come nell'anti-standard di Windows. Pertanto, se sei su `CMD` o imposti delle variabili d'ambiente attraverso i sistemi interni di Windows, ricordati che devi scrivere `~\TALight` invece di `~/TALight` e interpretare i path come `~/iltuopercorso/test` come se avessimo scritto `~\iltuopercorso\testo`.

Se vuoi chiamare `rtal`, o qualsiasi altro strumento messo a disposizione, senza dover specificare ogni volta l'intero percorso, puoi aggiornare la variabile d'ambiente `PATH` tramite l'interfaccia grafica di Windows. In particolare, puoi facilmente trovare la procedura dettagliata in Internet: non ti spieghiamo la procedura specifica da interfaccia in quanto questa dipende dalla versione specifica di Windows.
La sintassi, però, rimane la stessa da versione a versione, e per questo ti daremo dei consigli su quest'ultima. In particolare:

1. il separatore dei vari percorsi elencati all'interno della variabile `PATH` è `;` invece di `:`

2. usare gli spazi con `\`

3. per fare riferimento al valore corrente di `PATH` (o qualsiasi altra variabile d'ambiente) si scrive `%PATH%` anziché `$PATH`.
   Quindi, per esempio, potresti scrivere:
```
    SET "PATH=%PATH%;C:\Program Files\TALight"
```

Tuttavia, ti suggeriamo di creare la cartella `TALight` (dove posizionare il binario `rtal`) nella tua cartella home (puoi trovarla con `cd %HOME%` o semplicemente `cd ~`).

<details><summary>Descrizione estesa su come impostare le variabili d'ambiente su Windows</summary>

Windows 10, 8.1, 8

Aprire il menu start,

```
Digitare 'Modifica variabili d'ambiente' (Edit environment variables)
Apri l'opzione 'Modifica le variabili d'ambiente di sistema' (Edit the system environment variables)
Aprire le opzioni 
Click sul bottone 'Variabili d'ambiente' (Environment variables...)
Lì puoi vedere due caselle, nella casella 'Variabili di sistema' (System Variables) trovi il percorso della variabile
Click su 'Modifica' (Edit)
Si apre una finestra, fai clic su 'Nuovo' (New)
Digitare il percorso della directory del tuo file .exe o batch (per directory, ovvero cartella, intendiamo escludere il nome del file dal percorso)
Click 'Ok' su tutte le finestre aperte e avviare un nuovo terminale (quello precedentemente aperto non subirà la modifica richiesta).
```
</details>

<details><summary>Breve descrizione:</summary>
Inserire il percorso del file .exe nel percorso della variabile d'ambiente. Per farlo vai su:
```
"Risorse del computer -> proprietà -> avanzate -> variabili di ambiente -> percorso" ("My computer -> properties -> advanced -> environment variables -> path")
Modificare il percorso per aggiungere la directory contenente il file .exe.
```
</details>

Nel caso in cui dovessi ricevere un messaggio di errore in cui viene detto che `rtal` non è stato trovato, controlla il percorso.
Nel caso in cui dovessi ricevere un messaggio di errore in cui viene detto che non disponi delle autorizzazioni appropriate per eseguirlo, dovresti avviare il terminare come amministratore.
Nel caso in cui dovessi ricevere un messaggio di errore in cui viene detto che il file `rtal` appena scaricato non è eseguibile, dovresti assegnargli i permessi di esecuzione.


## Step 7: installare ConEmu ed usarlo come terminale

Questo step non è strettamente necessario, ma ti spieghiamo perché può valere la pena farlo.
Sia i problem maker che i problem solver devono utilizzare il terminale per eseguire comandi `rtald` sulle loro macchine o per avere un accesso diretto ai servizi TALight. Se avvii sia `rtald` che `rtal` sulla tua macchina locale per vedere come interagiscono (una necessità per i problem maker, ma anche una possibilità che può essere utilizzata dai problem solver), allora è utile avere un terminale nel quale è possibile ottenere più pannelli ridimensionabili. Questo ti permetterà di migliorare significativamente la tua esperienza utente e ti eviterà di perdere tempo durante la fase di debug. Attenzione: le schede non sostituiscono i pannelli.

Su Windows, una soluzione eccellente è [ConEmu](https://conemu.github.io/).

<details><summary><strong>ConEmu: installazione ed utilizzo</strong></summary>

Dopo aver cliccato il tasto "Download" presente sulla [pagina ufficiale di ConEmu)](https://conemu.github.io/), selezionare "ConEmu Preview+Alpha, Installer (32-bit, 64-bit)" come in figura:
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/ConEmu_download.png)
quindi procedi con una classica installazione.

Per utilizzare `ConEmu`, aprire la `GitBash` (non il `cmd` che ha i suoi limiti) nel seguente modo:

* digitare sulla tastiera la combinazione di tasti "Win+Shift+W" (oppure scegliere l'opzione "Finestra nuova console")
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console1.png)

* assicurarsi di aver impostato la GitBash come selezione per la nuova console, e spuntare l'opzione disponibile per dividere lo schermo
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console2.png)
In questo modo si avrà una finestra divisa in due pannelli terminali.\
La combinazione GitBash + ConEmu migliora notevolmente l'esperienza di utilizzo del terminale.

</details>


## Quale guida seguire successivamente

L'installazione è completata. Ora puoi passare alla guida utente di TALight presente nella Sezione [Come usare TALight](https://github.com/romeorizzi/TALight/wiki/IT_How-to-use-TALight) di questa Wiki, che comprende una sequenza di tre tutorial (vedi l'indice Wiki qui sotto). Anche se aspiri a diventare un Problem Maker, ti consigliamo di leggerli nel loro ordine. Seguire questi tutorial richiede pochissimo tempo ed è meno impegnativo poiché hai già installato tutto. Inoltre, con [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) puoi già vedere come interagire con i problemi TALight serviti dal cloud come Problem Solver. Visto che sei arrivato fino a qui, ti consigliamo vivamente di fare questo come prossimo passo, e poi vedrai come procedere.

***

### Indice:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Presentazione](https://github.com/romeorizzi/TALight/wiki/IT_Home)
* [Cos'è TALight - Introduzione Generale](https://github.com/romeorizzi/TALight/wiki/IT_TALight-General-Introduction)
* [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser)
* [Installazione TALight](https://github.com/romeorizzi/TALight/wiki/IT_TALight-Installation)
  * [Installazione su Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Unix-Based)
  * [Installazione su Windows](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Windows)
* [Come usare TALight](https://github.com/romeorizzi/TALight/wiki/IT_How-to-use-TALight)
  * [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server)
  * [Tutorial 2 per Problem Solver - con server locale da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-local-server)
  * [Tutorial per Problem Maker](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Maker-Tutorial)
