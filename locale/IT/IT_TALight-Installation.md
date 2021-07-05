TALight ha un'architettura client/server. Ci sono diverse opzioni sulle modalità di accesso per ottenere i problemi e i servizi offerti da TALight:

1. **per avere accesso completo** clona questo repository ed esegui l'installazione completa di TALight sulla tua macchina. In particolare, installa `rtal` (il client di TALight) e `rtald` (il demone del server di TALight). In questo modo ha la possibilità di esplorare ogni funzionalità offerta. Inoltre, questa è l'unica valida alternativa per i problem maker. Tuttavia, se attualmente la tua intenzione è solo quella di esplorare i problemi di TALight e capire come lavora quest'ultimo, puoi procedere senza alcuna installazione, a condizione che tu disponga di un dispositivo connesso ad Internet (vedi Opzione&nbsp;3). Tieni presente, tuttavia, che la tua esperienza utente potrebbe peggiorare quanto più ti affiderai al coinvolgimento di servizi esterni.

2. **per accedere dalla tua macchina locale ai servizi di alcuni problemi di TALight in rete** scarica il client binario `rtal` compatibile con il tuo computer ed installalo definendo alcune variabili d'ambiente. Quindi, usa il comando `rtal` per accedere ai servizi offerti dai problemi di TALight liberamente distribuiti nel cloud (come, ad esempio, i problemi messi a disposizione nei nostri tutorial). Le tue richieste saranno processate da un server demone `rtald` in esecuzione su un server remoto, oppure sulla tua macchina locale. Infatti, se non sei un problem maker e non vuoi creare/distribuire nessun problema con TALight, allora `rtald` non è necessario. Tuttavia, non c'è alcun costo nell'installarlo insieme a `rtal`, al contrario, averlo installato ed eseguirlo in locale significa che puoi lavorare su un problema anche quando non sei connesso alla rete, permettendo anche più libertà e controllo nella fase di debug. Allo stesso modo, anche git non è strettamente richiesto in un'installazione parziale di un problem solver, sebbene questo sia comunque utile da avere, poiché risulta essere un grande strumento gratuito che fornisce un mondo di possibilità e favorisce le collaborazioni anche al di là dei progetti TALight. Per evitare di installare git, scarica semplicemente questo repository o esegui una clonazione (puoi anche limitarti a consultare i file sul sito GitHub quando/se necessario).

3. **evitare qualsiasi installazione** connettendosi ad un servizio in cloud per far funzionare un client TALight `rtal`, il quale accederà ai problemi di TALight resi disponibili sul cloud stesso. In linea di massima, questo può essere fatto anche da uno smartphone, ma a quel punto l'esperienza dell'utente sarà ampiamente compromessa. Al contrario, su un dispositivo più potente come il pc questa opzione consente soluzioni che potrebbero già essere adeguate ad una classe. Una semplice soluzione di questo tipo è suggerita nella Sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser).

4. **usa un client TALight JavaScript in esecuzione sul tuo browser** per accedere ai servizi di alcuni problemi TALight distribuiti in rete. <!--- Sarà comunque necessario clonare/scaricare questo repository, eseguire alcune impostazioni e possibilmente clonare/scaricare i repository per alcuni dei problemi che si desidera risolvere, poiché questi potrebbero offrire strumenti o materiali aggiuntivi specifici per il problema lato client . --> Stiamo sperimentando possibili implementazioni per questa opzione, ma non abbiamo ancora stime sulle tempistiche di quando potranno essere effettive soluzione pronte in fase beta. Questo approccio potrebbe essere particolarmente adatto per risolvere problemi di TALight che non richiedono alcuna competenza di programmazione informatica. Ciò significa che obiettivi e vincoli ulteriori mettono a rischio questa linea di sviluppo, dove è ancora difficile individuare e proporre soluzioni di riferimento con un giusto equilibrio.

**Per riassumere:**
Le opzioni&nbsp;1 e&nbsp;2, rispettivamente, richiedono un'**installazione completa** ed un'**installazione parziale** sul tuo computer locale. Quest'area di installazione della Wiki ha lo scopo di offrire istruzioni passo-passo per eseguire l'installazione completa o parziale. Tuttavia, tramite l'opzione&nbsp;3 puoi anche utilizzare TALight o almeno provarlo senza installare nulla sul tuo computer. L'opzione&nbsp;3 è presente in dettaglio nella sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser).
L'opzione&nbsp;2 è quella che dovremmo sempre prendere come riferimento per il problem solver quando vogliamo risolvere i nostri problemi. Per questo motivo possiamo chiamarla "installazione del problem solver". Per ottenere questa installazione parziale, basta prendere alcune (o tutte) le scorciatoie disponibili nell'installazione completa. Meno scorciatoie prendi, più strumenti avrai a tua disposizione. (Naturalmente avrai sempre la possibilità di fare una nuova installazione da zero in un secondo momento).
L'opzione&nbsp;4 non è attualmente una scelta disponibile, ma ha il potenziale per diventare un sostituto completamente funzionale per l'installazione del problem solver, con funzionalità extra. Tuttavia, l'attuale interfaccia CLI per il problem solver ci piace, e crediamo che manterrà il suo valore laddove sia presente una maturità sufficiente.


## istruzioni step-by-step per l'installazione di TALight sul tuo PC

Innanzitutto, decidi se optare per un'installazione completa o parziale. Se puoi fare un'installazione completa sulla tua macchina, allora ti consigliamo di scegliere questa opzione: sbloccherà ogni possibile funzione ed utilizzo fin dall'inizio e ti darà un maggiore controllo dello strumento. Da notare che un'installazione completa è necessaria quando si vuole operare come problem maker, ma offre anche maggiori possibilità e libertà ai problem solver. Se esegui ogni step della nostra guida di installazione, ti ritroverai con un'installazione completa. Indicheremo quali sono i passaggi opzionali e, per ciascuno di questi passaggi, specificheremo anche se la sua omissione porta automaticamente ad un'installazione parziale destinata solo ai problem solver.

Gli step e gli strumenti generali necessari sono essenzialmente gli stessi per tutti i sistemi operativi, ma alcuni specifici comandi e strumenti, o il modo migliore per eseguire una determinata azione variano tra loro.
Pertanto, per il tutorial di installazione step-by-step bisogna scegliere tra:

* [Installazione su Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Unix-Based)
* [Installazione su Windows](https://github.com/romeorizzi/TALight/wiki/IT_Installation-on-Windows)

Sui sistemi Unix Based è probabile che l'installazione sia più agevole e, se si ha la libertà di scelta del sistema operativo da utilizzare, ti consigliamo un sistema basato su Unix.

### Perché l'installazione completa è l'opzione principale e sempre utile da avere

Le ragioni per cui ti invitiamo ad un'installazione completa riguardano anche alcuni presupposti posti alla base del design di TALight.
Giocare con i problemi in locale ti darà più libertà e controllo, e arricchirà le tue opportunità per un'esperienza di apprendimento ampia ed interconnessa. A maggior ragione, se esegui il server TALight sulla tua macchina, questo ti permetterà di modificare i problemi clonati in locale ed adattarli alle tue esigenze, o creare/esplorare i tuoi problemi e modifiche varie. Anche se non modifichi i problemi e li lasci intatti, resta l'abitudine di lanciare un demone `rtald` che avvia i servizi per i problemi che si trovano in locale sulla tua macchina. Questo ti darà il pieno controllo e comprensione sul dialogo che si verifica tra le soluzioni del problem solver e i servizi scritti dal problem maker.

Tutto questo, oltre a spingerti a diventare un problem solver più abile, renderà anche naturale l'evoluzione al livello successivo per permetterti di sperimentare questo strumento come problem maker.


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
