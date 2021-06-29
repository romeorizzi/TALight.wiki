TALight ha un'architettura client/server. Ci sono più opzioni su come accedere ai problemi e ai servizi di TALight:

1. **per avere accesso completo** clona questo repository ed esegui un'installazione completa di TALight sulla tua macchina. In particolare, installa sia `rtal` (il client TALight) sia `rtald` (il demone del server TALight). Con questa opzione, esplora ogni possibilità. Inoltre, questa è l'unica valida alternativa per i creatori di problemi (problem maker). Tuttavia, se la tua intenzione in questo momento è solo quella di esplorare l'aspetto dei problemi di TALight, puoi procedere senza alcuna installazione, a condizione che tu disponga di un dispositivo connesso ad Internet (vedi Opzione&nbsp;3). Tieni presente, tuttavia, che la tua esperienza potrebbe peggiorare quanto più ti affiderai al coinvolgimento di server intermedi esterni.

2. **per accedere dalla tua macchina locale ai servizi di alcuni problemi di TALight in internet** scarica o costruisci un client `rtal` binario adatto alla tua macchina e installalo comodamente, definendo alcune variabili d'ambiente. Quindi usa questo comando `rtal` per accedere ai servizi di problemi TALight liberamente distribuiti nel cloud (come, ad esempio, i problemi nei nostri tutorial). Le tue richieste saranno processate da un server demone `rtald` in esecuzione su un server remoto, piuttosto che sulla tua macchina locale. Infatti, se non sei un creatore di problemi (problem maker) e non vuoi distribuire nessun problema con TALight, allora `rtald` non è necessario. Tuttavia, non c'è alcun costo reale nell'installarlo insieme a `rtal`, mentre averlo installato ed eseguire in locale significa che puoi lavorare su un problema anche quando non sei connesso alla rete, e permette più libertà e controllo nella fase di debug in locale. Allo stesso modo, anche git non è strettamente richiesto in un'installazione parziale di un problem-solver (risolutore di problemi), sebbene questo sia comunque piacevole da avere, poiché è una grande utility gratuita che apre un mondo di possibilità e favorisce le collaborazioni anche al di là dei progetti TALight. Per evitare git, scarica semplicemente questo repository piuttosto che clonarlo (o puoi anche limitarti a consultare i suoi file sul sito GitHub quando/se necessario).

3. **evitare qualsiasi installazione** e piuttosto connettersi ad un servizio cloud per far funzionare un client TALight remoto `rtal`, il quale accederà ai servizi di problemi TALight resi disponibili nel cloud. In linea di massima, questo può essere fatto anche da un telefono cellulare, ma a quel punto l'esperienza dell'utente sarà ampiamente compromessa. Al contrario, su PC questa opzione consente soluzioni che potrebbero già essere del tutto adeguate ad una classe. Una semplice soluzione di questo tipo è suggerita nella Sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser).

4. **usa un client TALight JavaScript in esecuzione sul tuo browser** per accedere ai servizi di alcuni problemi TALight distribuiti in Internet. <!--- Sarà comunque necessario clonare/scaricare questo repository, eseguire alcune impostazioni e possibilmente clonare/scaricare i repository per alcuni dei problemi che si desidera risolvere, poiché questi potrebbero offrire strumenti o materiali aggiuntivi specifici per il problema lato client . --> Stiamo sperimentando possibili implementazioni per questa opzione, ma non abbiamo ancora stime su quando queste ulteriori soluzioni potrebbero essere pronte in beta. Questo approccio potrebbe essere particolarmente adatto per risolvere problemi TALight che non richiedono alcuna competenza di programmazione informatica. Ciò significa che obiettivi e vincoli ulteriori, e più elevati, mettono a rischio questa linea di sviluppo, dove è ancora difficile individuare e proporre soluzioni di riferimento con un giusto equilibrio.

**Per riassumere:**
Le opzioni&nbsp;1 e&nbsp;2, rispettivamente, richiedono un'**installazione completa** ed un'**installazione parziale** sul tuo computer locale. Questa area di installazione della Wiki ha lo scopo di offrire istruzioni passo-passo per eseguire l'installazione completa o parziale. Tuttavia, tramite l'opzione&nbsp;3 puoi anche utilizzare TALight o almeno provarlo senza installare nulla sul tuo computer. L'opzione&nbsp;3 è presente in dettaglio nella Sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser).
L'opzione&nbsp;2 è quella che dovremmo sempre prendere come riferimento per il problem solver quando risolviamo i nostri problemi. Per questo motivo possiamo chiamarla installazione del problem solver. Per ottenere questa installazione parziale, basta prendere alcune o tutte le scorciatoie disponibili nell'installazione completa. Meno scorciatoie prendi, più strumenti avrai in seguito a tua disposizione. (Naturalmente avrai sempre con te la possibilità di fare una nuova installazione da zero in un secondo momento).
L'opzione&nbsp;4 non è attualmente una scelta disponibile, ma ha il potenziale per diventare un sostituto completamente funzionale per l'installazione del problem solver, con funzionalità extra. Tuttavia, ci piace l'attuale interfaccia CLI per il problem solver, e crediamo che manterrà il suo valore laddove si possa assumere una maturità sufficiente.


## istruzioni step-by-step per l'installazione di TALight sul tuo PC

Innanzitutto, decidi se optare per un'installazione completa o parziale. Se puoi eseguire un'installazione completa sulla tua macchina, allora ti consigliamo di farlo: questo sbloccherà ogni possibile funzione ed utilizzo fin dall'inizio e ti darà un maggiore controllo. Si noti che un'installazione completa è necessaria quando si opera come creatore di problemi (problem maker), ma offre anche maggiori possibilità e libertà ai risolutori di problemi (problem solver). L'esplorazione libera ed ampia consente una maggiore consapevolezza e autonomia nei problem solver. Se esegui ogni step della nostra guida di installazione, ti ritroverai con un'installazione completa. Indicheremo quali sono i passaggi opzionali e, per ciascuno di questi passaggi opzionali, specificheremo anche se la sua omissione porta automaticamente ad un'installazione parziale destinata solo ai problem solver.

Gli step e gli strumenti generali necessari sono essenzialmente gli stessi per tutti i sistemi operativi, ma purtroppo i specifici comandi e strumenti, o il modo migliore per eseguire una determinata azione variano.
Pertanto, per il tutorial di installazione step-by-step bisogna scegliere tra:

* [Installazione su Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Unix-Based)
* [Installazione su Windows](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Windows)

Sui sistemi Unix Based è probabile che l'installazione sia più agevole e, se si ha la libera scelta del sistema operativo da utilizzare, si consiglia un sistema basato su Unix.

### Perché un'installazione completa è l'opzione principale e sempre utile da avere

Le ragioni per cui invitiamo ad un'installazione completa riguardano anche alcuni presupposti alla base del design di TALight.
Giocare con i problemi in locale ti darà più libertà e controllo, e arricchirà le tue opportunità per un'esperienza di apprendimento ampia e interconnessa. A maggior ragione, se esegui il server TALight sulla tua macchina, questo ti permette di modificare i problemi clonati in locale per adattarli alle tue esigenze, o creare/esplorare i tuoi problemi e varianti. Anche se non modifichi i problemi e li lasci intatti, resta l'abitudine di lanciare un demone `rtald` che avvia i servizi per i problemi che si trovano in locale sulla tua macchina, piuttosto che un demone `rtald` opaco che serve il cloud, ti darà il pieno controllo e comprensione sul dialogo che si verifica tra le soluzioni del problem solver e i servizi scritti dal problem maker.

Tutto questo, oltre a spingerti a diventare un problem solver più abile, renderà anche naturale l'evoluzione al livello successivo per sperimentare te stesso come problem maker.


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
