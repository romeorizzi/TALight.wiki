#### Guida Utente - Problem Solver TUTORIAL 2:
# COME USARE TALIGHT CON IL CLIENT E CON IL SERVER IN ESECUZIONE IN LOCALE

Questo secondo tutorial su come usare TALight presuppone che tu abbia un'installazione completa di TALight sulla tua macchina. Se disponi solo dell'installazione parziale, puoi accedere come problem solver ai servizi per quei problemi di TALight che vengono distribuiti in Internet. Questo può essere fatto come mostrato nel [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) oppure, se per qualche motivo non vuoi o non puoi installare nulla sulla tua macchina, allora puoi adottare le soluzioni proposte nella sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser) presente in questa Wiki.

Questo secondo tutorial ti dà la possibilità di giocare con un problema che non è distribuito da un server web in internet a cui hai accesso, ti permette di lavorarci anche quando sei disconnesso e ti consente anche di avere un'interazione più diretta con i servizi dei problemi, avendo maggiore libertà e controllo. Questa modalità più evoluta è necessaria per il problem maker, ma può essere utile anche al problem solver e, a seconda di vari fattori, può essere la più consigliata anche a quest'utlimo.

<details><summary>dal punto di vista del problem solver</summary>

Per prima cosa, potresti non avere la possibilità di scegliere tra l'avvio di un server `rtal` locale o il ricorso a uno disponibile in Internet, in entrambi i casi:

 - non puoi risolvere i problemi dalla tua macchina locale quando non puoi ottenere l'installazione completa di TALight sul tuo dispositivo, o quando non hai accesso ai codici sorgente dei servizi che contengono un problema specifico o una raccolta di problemi. Il problem maker, infatti, può decidere di rendere disponibili i propri problemi solo attraverso i propri servizi in quanto distribuiti da un server internet. Le ragioni e i consigli generali su queste scelte sono discussi nel [Tutorial per Problem Maker](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Maker-Tutorial). Concorsi, esami, organizzazione o stile didattico, destinatari, privacy, copyright, ... tutte queste considerazioni potrebbero incidere e offrire buone ragioni per non pubblicare apertamente (in tutto o in parte) una serie di problemi.

 - non puoi accedere ai servizi per un problema da internet quando non hai una connessione internet, ma anche quando nessun server è stato configurato per la loro distribuzione da internet, o quando dei determinati servizi sono limitati e non hai le credenziali per accedervi, oppure quando questo server è inattivo o è protetto da un firewall.

Tutti i problemi nella raccolta di tutorial sono disponibili integralmente nella directory `TALight/example_problems/tutorial/` di questo repository. In quanto tali, li hai già nel tuo file system locale. Ogni problema si trova in una sotto-directory diversa che non solo contiene tutte le fonti per i servizi, ma cerca anche di offrire tutto il materiale ausiliario che potrebbe essere utile. Pertanto, avrai sempre la possibilità di sperimentare questi problemi grazie al tuo demone `rtald` in esecuzione in locale, come spiegato in questo secondo tutorial. Ciò garantisce che puoi seguire questo tutorial passo dopo passo sperimentando te stesso con le tue variazioni. Ti suggeriamo di abbracciare questo approccio di esplorazione libera.

Offriamo anche l'accesso ai servizi dei problemi nella raccolta di tutorial da un server Internet pubblico, esposto all'URL `wss://talight.tk/tutorial`. Ciò ti consentirà di sperimentare e interagire con i problemi di TALight anche quando non puoi installare nulla sul tuo dispositivo, purché ti offra un browser e una connessione Internet. Sfortunatamente, però, non possiamo garantire che il nostro server sarà sempre attivo e funzionante.

Supponendo che tu abbia la possibilità di scegliere, ciò che è meglio, è che tu lo scopra provando le varie possibilità. Ti suggeriamo di sfruttare i problemi della collezione di tutorial anche per renderti conto delle differenze. Come regola generale, dovresti abbracciare l'approccio discusso in questo secondo tutorial ogni volta che questa opzione ti è disponibile. Questa disponibilità potrebbe anche essere manomessa per gli utenti meno esperti, che potrebbero sentirsi intimiditi dalla CLI. Che tu sia un problem solver o un problem maker, una regola in `TALight` è che lavorare prima in locale è il modo migliore per sperimentare, imparare e sviluppare. Per i problem solver, l'apprendimento attivo è meglio organizzato come processo a più fasi. Inoltre, lavorare in locale porta ad una comprensione più concreta e favorisce le tue attitudini e abilità sperimentali che è uno degli obiettivi principali di `TALight`.

</details>

<details><summary>dal punto di vista del problem maker</summary>

Innanzitutto, dovresti leggere anche le voci espandibili specificamente indirizzate al problem solver, come quella sopra.

Un problem maker cercherà di accedere ai servizi distribuiti da Internet solo per test finali o occasionali e anche per ottenere una migliore prospettiva dei problem solver.
Infatti, sviluppare e sperimentare è più conveniente in locale, dove qualsiasi comportamento può essere osservato e affrontato in modo più diretto.

Tuttavia, dovresti mantenere una doppia prospettiva nella tua mente.

Da un lato, non c'è dubbio che resterai sul tuo server `rtald` in locale per assisterti nella fase di sviluppo e test.
Attiverai `rtald` per un servizio presente in cloud da un tuo server solo per motivi di distribuzione; e solo se hai la disponibilità di avere tale server. Infatti, che tu scelga o meno una tale distribuzione dei tuoi problemi da Internet, avrai sempre l'opzione principale per rendere disponibili le fonti dei tuoi problemi (in tutto o in parte) ad un gruppo di utenti ristretto oppure a chiunque. Il metodo suggerito è quello di usare un repository `git`. Questo darà maggior valore ai tuoi problemi e aprirà possibilità a collaborazioni. L'utilizzo di entrambe le modalità potrebbe facilmente essere l'opzione migliore.

Dall'altro lato, nonostante potrebbe essere utile e didatticamente gratificante consentire e promuovere gli studenti per un uso più maturo e indipendente dei problemi TALight, dovresti comunque prestare attenzione a progettare le cose in modo tale che i tuoi problemi possano essere utilizzati anche dagli studenti, che per un motivo o per l'altro possono accedervi solo tramite un servizio Internet. Ciò può ampliare in modo significativo il pubblico per i tuoi problemi, e consentire un accesso molto più accattivante e inclusivo ad essi attraverso interfacce grafiche. Anche a seconda del pubblico di destinazione, c'è molto spazio per muoverti in questa direzione pur rimanendo responsabile di non scambiare il classico metodo per il cambiamento. E mentre ti consigliamo di guardare prima al tuo pubblico previsto, c'è anche un valore nella progettazione di problemi che potrebbero raccogliere un interesse più ampio.

</details>

In questo secondo tutorial imparerai come attivare il server `rtald` sulla tua macchina locale, in modo che possa servire le tue richieste per problemi  TALight che si trovano sulla tua macchina locale. Il modo in cui inviare queste richieste dal client `rtal` locale per farle processare dal server differirà solo in un piccolo dettaglio rispetto a quello che abbiamo visto nel primo tutorial, quindi questo sarà trattato in maniera breve per evitare ridondanze. Piuttosto, ci concentreremo maggiormente all'esplorazione delle nuove possibilità e forniremo consigli generali.

## Tre prerequisiti

1. una CLI `bash`, e sia `rtal` che `rtald` installati sulla tua macchina

2. i problemi che intendi sperimentare dovrebbero essere presenti nel tuo file system locale. Queste cartelle contenenti i problemi dovrebbero includere i codici sorgente dei servizi del server preparati dal problem maker. Tutti i problemi di questo tutorial sono completamente pubblici e, in realtà, li hai già clonati nella loro interezza sulla tua macchina grazie a questo repository.

3. assicurati che il tuo `python` predefinito sia `python3`

Un quarto prerequisito sarebbe quello di avere il tuo terminale con la bash CLI opportunamente configurato come spiegato nelle sezioni precedenti di questa Wiki. In particolare, sarà presto utile sapere come suddividerlo in pannelli ridimensionabili. Inoltre, sarà utile se il prompt mostra informazioni rilevanti come l'ora corrente con precisione.

Ora esaminiamo il perché e il come per questi prerequisiti. Se li hai già a posto, puoi saltare questa parte preparatoria.

#### prerequisito 1: se sei arrivato a questa sezione della Wiki allora `rtal` e `rtald` sono già entrambi installati sulla tua macchina e hai una CLI `bash`. Tuttavia, potrebbero essere utili ulteriori personalizzazioni dell'interfaccia CLI. Qui ne proponiamo alcune.

<details><summary><b>Come personalizzare il tuo prompt?</b></summary>
Il punto è e dovrebbe rimanere: vogliamo personalizzare il prompt con l'obiettivo di renderlo più utile, non di renderlo più fantasioso (e impressionare le nostre amiche, vero ragazzi?).

Attualmente, il modo migliore per ottenere un ottimo prompt è installare [starship prompt util](https://starship.rs/). È altamente robusto e veloce (scritto in Rust).

Il prompt starship è [altamente personalizzabile](https://starship.rs/config/#prompt). Quando lo fai, è conveniente installare anche alcuni font Nerd come i font Fira Code Nerd. Su Ubuntu questo può essere fatto con:

<code>
sudo apt-get install -y fonts-firacode
</code>

La configurazione di `starship` è scritta in un file `.toml` solitamente chiamato `starship.toml`) e collocato nella cartella ~/.config.
Nella cartella `starship` di questo repository offriamo due possibili versioni per questo file, che potrebbe essere utile assumere quando si collabora su problemi TALight.
Usa il file `starship-no-nerd-fonts.toml` se hai installato alcuni font Nerd, o `starship-no-nerd-fonts.toml` altrimenti.

Il vecchio modo per personalizzare l'aspetto del prompt era di lavorare sulla variabile d'ambiente `PROMPT` (alcune istruzioni sono fornite di seguito, ma suggeriamo di usare `starship`).

Un prompt utile dovrebbe mostrare il percorso e l'ora (e non dimenticare l'ambiente in cui stai operando). Ti consigliamo di eseguire questa personalizzazione ora. Segui [queste istruzioni](https://starship.rs/config/#prompt) su come farlo tramite starship.


<details><summary><b>Alla vecchia maniera (prima di starship)</b></summary>

Dobbiamo aprire e modificare il file `./bashrc`, quindi usiamo il comando:
 <code>
 vi ./baschrc
 </code>
 
 Apparirà un file come questo:  
 
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/bashrc.png)  
 
 quindi premiamo 'i' e aggiungiamo la riga:   
 ```export PS1=" your_customization $"``` 
 dove your_customization è una combinazione, a tuo piacimento, di:   

*   `\ d` date
*   `\ t` time
*   `\ h` host name
*   `\ #` number of commad
*   `\ u` username
*   `\ W `current directory
*   `\ w` directory and complete path
 
dopo aver scelto e aggiunto la riga, premere e digitare:  

 1. `esc`  
 2. `:w` e invio: questo ci permette di salvare ciò che abbiamo scritto   
 3. `:q` e invio: questo ci permette di uscire  
 per mostrare il nuovo prompt usiamo `source ~/.bashrc`
 
 
 Qualche esempio:

 
 * <code>export PS1="\d \h \u@\W $"</code> il prompt visualizza la data, l'host, il nome utente e la directory corrente in questo modo:   
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/example1.png)
 *   <code>export PS1="\t\u@\w $"</code> il prompt visualizza ora, nome utente e percorso completo in questo modo:  
   ![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/example2.png)

</details>
</details>

#### prerequisito 2: il modo migliore per avere i file del problema nel file system locale è aver clonato questo repository. Se sei qui, supponiamo che tu l'abbia già fatto.

#### prerequisite 3: assicurati che il tuo `python` predefinito sia `python3`

Per verificare che `python3` sia il python predefinito sul tuo computer locale:
```bash
python --version
```
In caso contrario, è il momento di impostare `python3` come python predefinito. Se sei su Ubuntu, questo può essere ottenuto con il seguente comando:

```bash
sudo apt install python-is-python3 
```

Se sei su Mac, segui [queste istruzioni](https://dev.to/malwarebo/how-to-set-python3-as-a-default-python-version-on-mac-4jjf) per impostare python3 come versione predefinita di python su MacOS. In breve, se hai già installato `python3`, ma la versione predefinita è rimasta `python2`, crea il collegamento simbolico con `ln -s -f your_python3_path /usr/local/bin/python`.

Se sei su Windows, segui [queste istruzioni](https://wittysparks.com/ways-to-make-python3-default-in-windows-os/).


#### Perché il terzo requisito relativo a `python`

TALight è indipendente dal linguaggio. In particolare, il problem solver può codificare le sue soluzioni e i suoi bot nel linguaggio che preferisce.
Anche il problem maker può scegliere liberamente il linguaggio con cui preferisce lavorare e implementare i suoi problemi, ma, ogni volta che userà `python`, quello sarà effettivamente `python3`, poiché questo è lo standard attuale per `python`; con `python2` che sta gradualmente diventando obsoleto.


Al momento, python potrebbe essere il linguaggio più conveniente per scrivere i servizi dei server. Le ragioni di ciò sono le seguenti:

1. python è un linguaggio ad alto livello, molto adatto alla prototipazione veloce. In quanto tale, offre un'elevata competenza mentre i suoi principali inconvenienti non sembrano avere un impatto reale;

2. tutti i problemi che abbiamo sviluppato per questo tutorial hanno avuto la loro prima implementazione in python, e questo vale anche per le librerie che abbiamo sviluppato e organizzato, che potrebbero essere utili per altri problemi. Quando si sviluppa un nuovo problema si tende a prendere in prestito codice e struttura da quelli già disponibili.

Quando attraverso il client `rtal` chiedi al server `rtald` di eseguire un servizio di un problema, tutti e tre presenti sulla tua macchina, e questo servizio è un programma che è stato scritto in `python3`, allora è essenziale che `python3` sia la versione impostata di `python` anche sulla tua macchina.


## Avvio del demone TALight

Per lavorare con problemi che hai sulla tua macchina locale, devi prima attivare il demone TALight `rtald` in modo che, in seguito, processerà le richieste del client `rtal` provenienti dalla tua macchina. Quando si avvia il demone, è una buona regola attivare prima la registrazione, impostando la variabile d'ambiente RUST_LOG=info.

#### Come impostare correttamente la variabile d'ambiente `RUST_LOG=info`

Inserisci il seguente comando nel terminale dal quale intendi avviare il demone `rtald` e monitorarne le interazioni e il funzionamento:
```bash
export RUST_LOG=info
```

L'elenco ordinato delle possibili opzioni qui è: info, debug, trace.

Puoi verificare che la variabile d'ambiente sia impostata con:
```bash
echo $RUST_LOG
```
Se è impostato correttamente, ottieni la stringa "info" nella riga successiva, altrimenti, se la variabile non è impostata ottieni una riga vuota.

Il modo più semplice ed efficace per annullare il settaggio di tutte le variabili d'ambiente impostate per il terminale attuale dopo la sua istanziazione? Basta chiudere il terminale e aprirne un altro. Ma di solito non ci sarà bisogno di un aggiornamento.

I comandi precedenti funzionano su qualsiasi shell standard come `bash`, `zsh`, `sh` o `tcsh`). Funzionano anche su Windows poiché supponiamo che tu operi dal terminale Git Bash che hai installato insieme a `git` (vedi la sezione installazione di questa Wiki).

#### La directory contenente i problemi di TALight

Quando attivi il demone `rtald` devi specificare la directory contenente i problemi `TALight` che dovrebbe servire le chiamate del client. Si presume che questa directory si trovi nel file system locale e che ogni problema sia una sua sottodirectory diretta.
Nel caso dei problemi che compongono questo tutorial, essi sono collocati nella directory `~/TALight/example_problems/tutorial`. Pertanto, se vuoi sperimentare con questi esempi (che è il piano di questo tutorial) attiva il demone `TALight` con il seguente comando da un terminale in cui la variabile d'ambiente `RUST_LOG` è stata impostata come sopra:

```bash
rtald -d ~/TALight/example_problems/tutorial
```

Se la variabile `RUST_LOG` non è stata impostata, puoi impostarla ora, ed in particolare per questa esecuzione di `rtald`:

```bash
RUST_LOG=info rtald -d ~/TALight/example_problems/tutorial
```
Questa seconda variante funziona solo per `bash` ma ha il vantaggio che quando fermi il demone (per fermare il demone in esecuzione dovresti premere `Ctrl-d` nel pannello del terminale dove lo hai lanciato; questo è anche il pannello che invia i suoi messaggi di feedback quando si richiedono servizi con il client `rtal`, emettendo comandi da un altro pannello) allora le variabili d'ambiente per quella shell sono esattamente come prima del lancio del demone. Questa variante non funzionerà per il `zsh` che ti viene fornito di default se sei su Mac. (Puoi comunque lanciare un'altra shell, come la `bash`, dalla `zsh`. Basta inserire il comando `bash` e, dopo questo, la `bash` è operativa su quel terminale. A questo punto è disponibile la seconda opzione anche per te, su quel terminale.)

Il demone `rtald` è ora attivo e pronto a servire le richieste relative ai problemi presenti nella directory `~/TALight/example_problems/tutorial`.
Il terminale in cui hai rilasciato la sua attivazione sarà ora il luogo in cui il server `rtald` ti aggiorna sulle richieste di servizio che riceve e su cosa sta succedendo con loro. Se `RUST_LOG` non è stato impostato, riceverai solo i messaggi di errore dal servizio del server (quello chiamato quando hai inviato una richiesta tramite il client `rtal`), se si blocca o non funziona correttamente, ma se la variabile è stata impostata riceverai ulteriori utili feedback che possono aiutarti nel debugging, specialmente se sei un problem maker.

La pagina di help del comando `rtald` elenca i suoi parametri facoltativi che consentono di esporre il servizio.
Tuttavia, durante la creazione e la sperimentazione, avvierai `rtald` come sopra e opererai senza bisogno di una connessione Internet. Solo al momento della distribuzione (e se l'uso previsto lo richiede) esporrai i servizi per i tuoi problemi a richieste provenienti dall'esterno.
Un modo per fermare il demone è usare `Ctrl-C` quando il focus è su quel terminale.

#### Come muoversi all'interno del terminal

Ora che il demone `rtald` è attivo e pronto a soddisfare le nostre richieste per una raccolta di problemi, accederemo ai servizi disponibili per questi problemi tramite il client `rtal`.
 
Poiché il terminale precedente è ora il canale a valle del demone che hai attivato, per usufruire ed esplorare i servizi a cui ti dà accesso, devi aprire un altro terminale. Meglio ancora, piuttosto che aprire un altro terminale, in realtà ti suggerisco di dividere verticalmente il terminale in due, lasciare che il pannello di sinistra alla visualizzazione ed inserire i comandi client `rtal` nel pannello di destra in modo da essere costantemente aggiornato sulle interazioni tra i due (particolarmente utile per il problem maker).

Se non sai come dividere un terminale in pannelli ridimensionabili, ti reindirizziamo alle istruzioni di installazione in cui un intero passaggio di quel tutorial è stato dedicato a questo problema (l'ultimo passaggio con ConEmu nel caso di Windows e il primissimo passo se sei su un sistema basato su Unix).

## Richiedere i servizi con il client `rtal`

Innanzitutto, per elencare i problemi disponibili, e quindi verificare che sia il client che il server stiano funzionando, prova il seguente comando che fornisce un help generale sul comando `rtal` e sui suoi sottocomandi:

```bash 
rtal help
```

Dalla pagina di aiuto visualizzata puoi intuire che l'opzione `--server`, o `-s` in breve, ti permette di specificare l'URL del server a cui il client `rtal` sta inviando la richiesta. Nota che nella sezione [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) abbiamo usato lo stesso sottocomando `help` di cui sopra, ma nella forma più lunga:

```bash 
rtal -s wss://talight.tk/tutorial help
```
Qual è la differenza? Quando hai specificato l'URL del server, la tua richiesta ha viaggiato attraverso Internet e la pagina di help ti è stata inviata da `wss://talight.tk/tutorial`. Quando si omette il parametro dell'URL, la richiesta viene indirizzata al server `rtald` lanciato in locale come spiegato più sopra. Se il tuo terminale è diviso in due pannelli come suggerito, e se la variabile d'ambiente `RUST_LOG` è stata impostata su `info` (come spiegato in precedenza), dovresti aver notato che il tuo demone `rtald` in locale ha stampato alcuni log sul suo pannello del terminale. Questo stesso pannello visualizzerà ogni log di `rtald` in esecuzione in locale ma anche ogni messaggio di errore stampato dal programma scritto dal problem solver per implementare il servizio del problema richiesto. In questo modo potrai monitorare a tuo piacimento cosa succede su entrambi i lati. Questo ti dà il pieno controllo sul processo in atto, motivo per cui lavorare con un server `rtal` locale è l'opzione predefinita per il problem maker, ma è anche abbastanza consigliabile per un problem solver che vuole espandere la sua comprensione ed ottenere il pieno controllo di cosa sta succedendo.

Da qui in avanti, questa sezione centrale e principale di questo tutorial replicherà semplicemente gli stessi passaggi della sezione [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server), con l'unica differenza che consiste nell'eliminare la sottostringa `-s wss://talight.tk/tutorial` da ogni comando che ti proponiamo di digitare ed eseguire.

Evitiamo di replicare la parte centrale sull'uso del client `rtal` qui in questa pagina, per evitare qualsiasi noiosa ridondanza.
Ci auguriamo che tu sia d'accordo con questa scelta e tu sia felice di essere reindirizzato alla sezione [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server) per questa parte centrale del tutorial.


## Nuove possibilità

Quando il server `rtald` viene eseguito in locale e risolve problemi sul tuo file system locale, puoi giocare su entrambi i lati del "muro".
Iniziamo con l'ottenere solo qualche personalizzazione extra.

È possibile modificare i valori di default dei parametri di un problema, modificando il file `meta.yaml` nella directory del problema. Ad esempio, prova a cambiare il valore predefinito per il parametro `lang` come specificato nel file `meta.yaml`.
Non tutti i parametri che `rtal` invia al demone per adattare il comportamento dei servizi sono specificati nel `meta.yaml`.
Ad esempio, per tutti i problemi puoi chiedere che il feedback ti venga inviato in bianco e nero anche quando `rtal` rileva che il tuo `tty` supporta l'uso dei colori. In ogni caso, puoi imporre la soppressione dei colori con il flag `-no-color` (`-n` è la sua forma abbreviata). Puoi conoscere questi flag e parametri indipendenti dal servizio digitando `rtal connect --help`.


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
  