Se non vuoi o non puoi scaricare e installare programmi sul tuo PC, allora puoi accedere ai servizi di TALight tramite un browser (vai alla sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser) per saperne di più).

## INSTALLAZIONE SU SISTEMI OPERATIVI UNIX BASED (LINUX, MAC OS, ..)

Di seguito troverai gli step da seguire per un'installazione completa di TALight su Mac OS o Linux (più in generale, per macchine con sistema operativo basato su Unix).

## Step 1: usare e conoscere un terminale adeguato

Sia i problem maker che i problem solver devono utilizzare il terminale. Se avvii sia `rtald` che `rtal` sul tuo computer locale per vedere come interagiscono tra loro (una necessità per i problem maker, ma anche un consiglio per i problem solver), avere un terminale che può essere diviso in più pannelli ridimensionabili migliora significativamente la tua esperienza, e ti evita di perdere stupidamente tempo durante la fase di debug. Sappi che le schede non sostituiscono i pannelli.
<details>
<summary>Se non utilizzi ancora nessun terminale con multipannelli, allora considera ... </summary>

Su Mac, il terminale predefinito attualmente è [iTerm2](https://iterm2.com/) che ha già questa funzione e rappresenta un'ottima opzione (ma puoi continuare a leggere per ulteriori alternative). Se non hai iTerm2, vai su [iTerm2](https://iterm2.com/) per scaricarlo e installarlo, o scegli l'alternativa che preferisci.

Su Linux, il terminale più facile da usare è `Terminator`. Per [installare Terminator su Linux](https://dev.to/xeroxism/how-to-install-terminator-a-linux-terminal-emulator-on-steroids-1m3h) eseguire i seguenti comandi sulla shell bash:

```bash
sudo add-apt-repository ppa:gnome-terminator
sudo apt-get update
sudo apt-get install terminator
```

È facile trovare tutorial e video sull'uso di Terminator in rete, nel caso ti fosse utile ti consigliamo di guardarli.

Qualunque sia il tuo sistema operativo, una soluzione potente e multipiattaforma è [Tmux](https://dev.to/srbruning/making-your-terminal-more-productive-with-tmux-2497). Non solo questo ha l'ulteriore vantaggio di essere indipendente dalla piattaforma (portando Linux, Mac e Windows su un terreno comune) ma ti consente anche di gestire le sessioni.
In effetti, Tmux è un [terminale multiplexer](https://linuxhint.com/tmux_vs_screen/) come `screen`, che può essere posizionato su qualsiasi altro terminale basico di tua preferenza. Sebbene `Tmux` non permetta la condivisione della sessione con altri utenti, è comunque più user-friendly di `screen` e, per questo motivo, tra i due consigliamo `Tmux`. TMux è altamente configurabile, e consente anche di sviluppare progetti la cui modifica è semplificata da un [tmux sessions manager](https://github.com/tmuxinator/tmuxinator).
</details>


## Step 2: accesso ad una shell `bash`

In tutte le nostre istruzioni step-by_step, sia per l'installazione che per l'uso di TALight, assumiamo di usare una shell `bash`. Se hai già questa shell e ti adegui alle nostre scelte per le poche impostazioni richieste (dove dovrai posizionare alcune cartelle o variabili di ambiente), puoi semplicemente copiare ed incollare la maggior parte dei nostri comandi.

<details>
<summary>Ecco le migliori opzioni nel caso in cui la tua shell non sia `bash`</summary>

Su Linux la shell predefinita è la `bash`, in questo caso puoi semplicemente comprimere ed ignorare questo punto.

Se hai una shell diversa come `zsh` o `tcsh`, puoi sempre riadattare i nostri comandi (tutte le shell sono essenzialmente equivalenti e i nostri pochi comandi di base si traducono facilmente l'uno dall'altro) o, con la maggior parte dei sistemi e dei terminali, puoi semplicemente richiedere alla shell che hai a disposizione di avviare l'emulazione di una shell `bash`. Questo viene fatto inserendo il seguente comando:

```t
bash
```

Ora che l'interprete `bash` è in esecuzione su quel terminale, puoi semplicemente copiare ed incollare i nostri comandi per eseguirli.
Quando avrai finito di utilizzare la bash, premi Ctrl-D su quel pannello in modo tale da chiudere l'interprete `bash` e tornare alla shell standard (altrimenti basta chiudere quel pannello e tutto tornerà alla normalità).

La configurazione di un interprete `bash` è impostata dal file `~/.bashrc`, mentre quella di un interprete `zsh` è impostata dal file `~/.zshrc`. Pertanto, quando si impostano le variabili d'ambiente per TALight, si potrebbe considerare di agire su entrambi i file se si è su Mac OS, dove la shell predefinita è solitamente `zsh`. Su Mac OS puoi lanciare l'emulazione di una shell `bash` come spiegato sopra, ma puoi anche avere la shell `bash` disponibile nel sistema, e hai la possibilità di impostarla come shell predefinita nei tuoi terminali. Per impostare la `bash` come shell predefinita per l'applicazione *Terminale* su **Mac OS** utilizza i seguenti comandi:
  * ```chsh -s /bin/bash``` cambia la shell predefinita in `bash`
  * ```chsh -s /bin/zsh``` cambia la shell predefinita ripristinando `zsh`

Si noti che è abbastanza utile passare da uno all'altro.

</details>


## Step 3: installare `git`

Raccomandiamo vivamente l'uso di git, specialmente ai problem maker.
Se stai già usando `git` allora puoi saltare questo passaggio.
<details>
<summary>altrimenti, ecco come puoi installare e/o configurare git, dove trovare le istruzioni per utilizzarlo e perché git è fortemente raccomandato</summary>

È molto probabile che git sia già installato di default sul tuo sistema. Potresti scoprirlo eseguendo i comandi `git --version` e/o `git --help` dal terminale.

Anche se `git` è presente, ciò non significa che sia stato configurato. Puoi verificarlo con il comando `git config --list` e, in caso contrario, puoi configurarlo seguendo le istruzioni in [Per Iniziare - First-Time Git Setup](https://git-scm.com/book/it/v2/Per-Iniziare-First-Time-Git-Setup). 

Se `git` non è presente, allora il [Per Iniziare - Installing-Git](https://git-scm.com/book/it/v2/Per-Iniziare-Installing-Git) della [Community di Git](https://git-scm.com/community) ti fornirà le migliori istruzioni aggiornate su come installarlo sulla tua macchina, qualunque sia la tua piattaforma (Linux, Mac, Windows, ...).

Dopo che `git` è stato installato e configurato, ti consigliamo anche di avere almeno un'idea approssimativa di ciò che questo strumento ha da offrirti. Ancora una volta, la [Pagina della documentazione della community di Git](https://git-scm.com/doc) è il posto ideale dove ottenere informazioni aggiuntive.
Possiamo anche suggerirti questo [video introduttivo](https://www.youtube.com/watch?v=uR6G2v_WsRA).

Le ragioni principali per cui dovresti entrare a far parte della community di `git` sono molteplici: non solo `git` ti offre servizi importanti (gratuiti e solidi) come backup e directory che puoi condividere in semplicità tra i tuoi dispositivi per non perdere il lavoro svolto, ma ti offre anche gli strumenti per collaborare nei tuoi progetti e, di fatto, è il portale principale per i progetti open source (git è stato progettato da Linus Torvalds per ampliare i suoi progetti riguardanti lo sviluppo del sistema operativo Linux ad un'ampia dimensione collaborativa).
Non solo TALight è un software open source, ma prevediamo e favoriamo l'interazione tra problem makers di paesi/regioni differenti (ma magari della stessa disciplina), in modo tale che possano collaborare a progetti didattici di stesso interesse.
</details>

Se, nonostante gli infiniti vantaggi che ti offre, vuoi fare a meno di git, procedi scaricando o ispezionando i repository necessari; oppure clonali. Questa non è la via ottimale da seguire, ma è comunque una cosa fattibile (anche a seconda dei tuoi obiettivi).

## Step 4: clonare questo repository TALight

1. apri una shell (cioè un terminale)
2. vai alla tua directory home (`cd ~`) e scrivi:
```bash
git clone https://github.com/romeorizzi/TALight.git
```
per clonare il contenuto di questo repository.

<details>
<summary>Maggiori dettagli su questo...</summary>

Puoi anche clonare e/o posizionare la cartella TALight in qualsiasi altra cartella di tua preferenza, purché tu interpreti le istruzioni che seguono di conseguenza. Infatti, di seguito assumeremo che `~/TALight` sia il path di questo repository così come clonato sul tuo sistema, ovvero, supponiamo che questo repository sia stato clonato come figlio diretto della tua directory home, che è la scelta che consigliamo. In caso contrario, dovresti adattare i nostri comandi alla tua situazione, sia qui che in seguito.
Anche in futuro, sei libero di rinominare o di spostare la tua cartella TALight altrove, purché adatti tutte le nostre istruzioni di conseguenza (non temere: spostare/rinominare la cartella home di un repository sul tuo computer locale non la disconnetterà dall'originale repo nel cloud, puoi comunque aggiornarlo facendo un `git pull` anche dopo aver cambiato il nome in locale). Per esempio, se usi programmi come Github Desktop per gestire i tuoi repository git (anche se ti suggeriamo di utilizzare il terminale bash), ti viene data la possibilità di scegliere la posizione sul tuo computer locale. Sentiti libero di posizionare la tua cartella repo in base alle tue preferenze. Lo chiameremo comunque `~/TALight` nelle nostre istruzioni. Sostituisci semplicemente `~/TALight` con il tuo path. Ad esempio, `~/testo` diventerà `~/iltuopercorso/testo`.

**Nota:** clonare un repository è molto meglio che scaricarlo, perché clonandolo ti connetti direttamente al repository. Anche se non hai intenzione di contribuire attivamente al progetto, la clonazione ti torna utile poiché, per ottenere gli aggiornamenti di TALight, puoi semplicemente eseguire il comando `git pull` da qualsiasi cartella del repository. Con questa funzione otterrai istantaneamente le nuove versioni degli esercizi e/o funzionalità, magari anche quelle che attualmente sono in fase di sviluppo. (Nel caso in cui hai modificato alcuni file del repository, si verificherà un conflitto. Ciò impedirà l'aggiornamento del nuovo contenuto (altrimenti le tue modifiche andrebbero perse). Se ti trovi bloccato in questa situazione e non vuoi eliminare i file modificati prima di fare il pull della versione ufficiale del repository, puoi semplicemente spostare i file modificati in un'altra cartella o rinominarli con nomi diversi e nuovi in modo che il conflitto, ovvero il rischio di perdere il lavoro svolto, venga risolto.)

**Nota:** Se preferisci gestire i repository da uno strumento che ti fornisce un'interfaccia grafica come [gitkraken](https://www.GitKraken.com/) sei libero di farlo, purché tu sappia come opera questo tool ed interpreti correttamente le cose sopra descritte.

</details>
---


## Step 5: ottenere i binari TALight

TALight è composto da alcuni programmi:
un client, un server ed altre utilità destinate principalmente a chi crea problemi (problem maker). In linea di massima, di tutti questi programmi, il problem solver necessita solo del client (installazione parziale) ma, per quello che costa, gli suggeriamo di procurarsi anche il server (installazione completa). Infatti, il problem solver ha due modi differenti per interagire con un problema; e sono illustrati rispettivamente in [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) e in [Tutorial 2 per Problem Solver - con server locale da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-local-server).

Nella cartella `rtal` di questo repository `TALight` trovi **Rust Turing Arena Light**. Questa è un'implementazione Rust specifica per Turing Arena Light. Attualmente offre tre programmi:
1. `rtal` (l'implementazione rust del client TALight)
2. `rtald` (l'implementazione rust del demone del server TALight)
3. `rtalc` (l'implementazione rust di un verificatore di consistenza per il file `meta.yaml`, che elenca i servizi di un problema)

Dopo aver scaricato questo repository, puoi compilare i file sorgenti Rust di questi programmi per fare il build dei file binari da eseguire sulla tua macchina. L'alternativa è scaricare i binari resi disponibili per la tua piattaforma.

In questo Step&nbsp;5 dell'installazione ti mostriamo come:

<details><summary><strong>Fare il build dei binari per piattaforma che usi</strong></summary>

**Compilare i binari per la tua piattaforma (è semplice)**

Ecco come fare il build di tutti questi binari TALight per la tua architettura. Non spaventarti perché il processo è molto semplice e non avrai bisogno di sapere nulla di Rust: ti seguiremo passo dopo passo.

* **Avrai prima bisogno di un'installazione funzionante del compilatore Rust e di Cargo.**\
Se non li possiedi già, il servizio ufficiale [rustup.rs](https://rustup.rs) della community di rust ti guiderà con delle istruzioni aggiornate attraverso i pochi semplici passi necessari. Il servizio presuppone che tu abbia un terminale a tua disposizione. Il servizio presuppone che tu abbia un terminale a tua disposizione. Se invece Rust è già installato sulla tua macchina, ma non all'ultima versione, ti consigliamo di aggiornarlo (anche ove non dovessero emergere problemi nella compilazione dei sorgenti TALight, è buona pratica mantenere Rust aggiornato per includere ogni suo miglioramento e sicuri della sua garanzia di retrocompatibilità funzionale). Se hai installato Rust via `rustup`, conviene  semplicemente lanciare da terminale:
```bash
rustup update
```
prima di utilizzare Rust per ottenere nuovi binari. 

* **Una volta che Rust è configurato, hai due opzioni per il tipo di build che intendi ottenere:**
  * La **Release build**: è di gran lunga più efficiente in termini di prestazioni.
  * La **Debug build**: ti fornisce informazioni più dettagliate quando la usi.

  Per quello che costa, in realtà ti suggeriamo di farli entrambi. Tuttavia, utilizzare la versione di debug (i binari sono collocati nella cartella `~/TALight/rtal/target/debug`) al posto della versione di release (i binari sono collocati nella cartella `~/TALight/rtal/target/release`) è una scelta pratica e migliore, perché può fornirti maggiori informazioni in caso di problemi. Puoi comunque passare dalla modalità debug alla versione release per quelle poche volte in cui potresti avere bisogno di più prestazioni.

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

Vai alla [pagina di download dei binari](https://github.com/romeorizzi/TALight/releases/), scegli il binario `rtal` corretto per la tua piattaforma e scarica il file. Per Mac hai una sola opzione (64 bit), ed il binario dovrebbe funzionare ugualmente bene su un processore Intel o AMD. Nel caso di Linux assumiamo i 64 bit, ma devi scegliere tra l'architettura Intel-AMD o l'architettura ARM (di solito pensata per i server).

Ora supponiamo tu abbia già clonato o scaricato questo repository posizionandolo nella tua cartella home. Ti consigliamo di posizionare il file compresso che hai appena scaricato nella cartella denominata: `~/TALight/rtal/target/debug`. Ci riferiamo a questo path del nostro repository precedentemente scaricato/clonato sul tuo computer locale (se hai bisogno di creare sottocartelle dal terminale puoi usare il comando `mkdir`).
Dopo aver posizionato il file corretto nel tuo computer locale, procedi come segue.

Hai scaricato un file .xz (l'estensione `.xz` identifica file compressi con l'algoritmo di compressione LZMA/LZMA2). Per decomprimere questo file eseguire il seguente comando da terminale:
```bash
tar xvf filename.tar.xz
```
Se il comando `tar` non riconosce il file, sappi che tar supporta .xz dalla versione 1.22 in poi. Se la tua versione è più vecchia (controllalo con `tar --version`) aggiornala. Altrimenti, prova con un secondo download (dopo aver scaricato con un nome diverso o in una cartella diversa, puoi anche verificare con il comando `diff` se il contenuto dei due download è lo stesso; se lo sono, puoi escludere un problema di trasmissione). Se arrivi a questo punto di stallo, contattaci e chiedici aiuto.

</details> 
---

<details><summary><strong>Controllare che i binari che hai funzionano</strong></summary>

**Di seguito controlliamo che i binari che hai funzionano**
Partiamo dal presupposto che tu abbia compilato i tuoi binari, o scaricato e decompresso il file archiviato come spiegato sopra.
In entrambi i casi, se apri un terminale ed esegui:

```bash
ls -l ~/TALight/rtal/target/debug/rtal
```

dovresti vedere qualcosa del tipo:

```bash
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
```

ciò che conta qui sono i tre caratteri 'x' nella stringa dei permessi: `-rwxrwxr-x`. Questo significa che il file ha tutti e tre i permessi di esecuzione. Nel caso in cui non disponi di questi tre caratteri 'x', dovresti assegnare i permessi di esecuzione a questo file binario.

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

Se hai compilato i tuoi binari, allora hai anche `rtald` e `rtalc` (che rendono l'installazione completa), e dovresti seguire la stessa procedura anche per questi due.

Ora puoi verificare che i binari ottenuti funzionano correttamente, chiedendo loro di visualizzare la pagina di help. Lo fai assegnando loro il parametro `--help`, come segue:

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

Per saperne di più sui parametri e sui sottocomandi di questi tre comandi principali offerti da `TALight`, devi fare riferimento ai Tutorial per il Problem Solver e al Tutorial per il Problem Maker. Nello step successivo e finale di questa guida, spieghiamo come configurare il tuo ambiente in modo che tutto sia comodamente accessibile. Se hai impostato tutto secondo le nostre indicazioni, allora i comandi che seguono possono essere presi alla lettera anche nei tutorial successivi.

</details>
---

## Step 6: impostazione del percorso della variabile d'ambiente

Dover ricordare e digitare l'intero percorso `~/TALight/rtal/target/debug/` per poter usare i comandi `TALight` sembrerà in breve tempo troppo lungo e faticoso.

Ci sono molti modi per risolvere questo problema, li elenchiamo di seguito, partendo dalle soluzioni più veloci alle soluzioni migliori.

* **Aggiungi il path `$HOME/TALight/rtal/target/debug/` alla tua variabile d'ambiente `PATH` e definisci la variabile d'ambiente `TAL_HOME`**\
  Per fare ciò, inserisci le seguenti due righe di comando nel terminale.

  ```bash
  PATH=$PATH:$HOME/TALight/rtal/target/debug/
  export TAL_HOME="$HOME/TALight"
  ```
  Dovrai farlo su ogni terminale dal quale vuoi eseguire comandi TALight.

  Se vuoi che questa modifica si applichi a tutti i terminali a cui accederai in futuro, aggiungi le seguenti due righe al tuo file `~/.bashrc` (e al tuo file `~/.zshrc` se sei su Mac, dove per default utilizzerai la shell `zsh`):

  ```bash
  export PATH="$PATH:$HOME/TALight/rtal/target/debug"
  export TAL_HOME="$HOME/TALight"
  ```

  Nota che questo procedimento non avrà effetto sui terminali già aperti nel momento in cui hai applicato la modifica e salvato la nuova versione del file `~/.bashrc`.
Ad esempio, non avrà effetto sul terminale da cui hai modificato il file o avviato l'editor. Se vuoi che abbia effetto anche sui terminali correnti basta digitare:

  ```bash
  source ~/.bashrc
  ```

* **Raccogli i collegamenti simbolici (symlinks), di tutti i tuoi file binari utili, in una cartella resa accessibile tramite la variabile d'ambiente `PATH`**\
  Questa è una soluzione comoda, ed una volta creata la cartella, puoi usarla anche in futuro e ti aiuterà a mantenere organizzati i tuoi file binari.\
  Questo approccio può essere applicato su qualsiasi piattaforma che concede i simlink (o hardlink), come Unix Based, e in particolare Linux e Mac OS:
  
  Dal terminale, lancia i seguenti comandi:
  ```bash
  mkdir ~/.bin
  cd ~/.bin
  ln -s ~/TALight/rtal/target/debug/rtald ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtalc ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtal ~/.bin/
  ln -s ~/TALight/TAL_utils/problem_solver/TA_send_txt_file.py ~/.bin/ 
  ```
  
  Quindi aggiungi le seguenti righe alla fine del file `~/.bashrc` (e del file `~/.zshrc` se sei su Mac, dove per default utilizzerai la shell `zsh`).
  ```bash
  export PATH="$PATH:$HOME/.bin"
  export TAL_HOME="$HOME/TALight"
  ```

Quando si definisce la variabile d'ambiente `TAL_HOME`, si suppone che questo repository sia stato clonato come figlio diretto della propria directory home, che è la scelta che ti abbiamo consigliato. In caso contrario, dovresti adattare i nostri comandi alla tua situazione.

  Inoltre, come accennato prima, ricorda che questo aggiornamento avrà effetto solo sui terminali che aprirai dopo aver modificato il file `~/.bashrc`.
  Se vuoi che i terminali vecchi ottengano lo stesso aggiornamento, puoi eseguire su di loro il comando:
  ```bash
  source ~/.bashrc
  ```
\
In ogni caso, puoi verificare che i comandi `TALight` siano ora direttamente accessibili tramite:

```bash
rtal --help
```
e

```bash
rtald --help
```

## Quale guida seguire successivamente

L'installazione è completata. Ora puoi passare alla guida utente di TALight presente nella Sezione [Come usare TALight](https://github.com/romeorizzi/TALight/wiki/IT_How-to-use-TALight) di questa Wiki, che comprende una sequenza di tre tutorial (vedi l'indice Wiki qui sotto). Anche se aspiri a diventare un Problem Maker, ti consigliamo di leggerli nel loro ordine. Seguire questi tutorial richiede pochissimo tempo ed è meno impegnativo poiché hai già installato tutto. Inoltre, con il [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) puoi già vedere come interagire con i problemi TALight serviti dal cloud come Problem Solver. Visto che sei arrivato fino a qui, ti consigliamo vivamente di fare questo come prossimo passo, e poi vedrai come procedere.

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
