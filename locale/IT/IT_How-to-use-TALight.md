## COME USARE TALIGHT

Benvenuto nella sezione dei tutorial di questa Wiki. In questa sezione supponiamo che tu abbia già installato TALight sul tuo computer locale seguendo la sezione di [Installazione TALight](https://github.com/romeorizzi/TALight/wiki/IT_TALight-Installation).
Questo è il percorso principale da seguire ma, se per qualsiasi motivo non vuoi o non puoi installare nulla sulla tua macchina, ti invitiamo a leggere la sezione [TALight da Browser](https://github.com/romeorizzi/TALight/wiki/IT_TALight-from-the-Browser) che mostra delle valide alternative.

Questa sezione dedicata all'utilizzo di TALight contiene vari tutorial che mostrano come l'utente può interagire con i problemi di TALight tramite l'uso di un terminale, con una shell come: `bash`, `zsh`, `sh` o `tcsh`. Per prendere confidenza con questo strumento, puoi semplicemente copiare e incollare gli esempi presenti in questi tutorial. Se hai optato per l'installazione completa come suggerito nelle sezioni precedenti, allora ti garantiamo che tutti questi esempi funzioneranno su terminali `bash` e, al di fuori di qualche raro caso, funzioneranno alla lettera anche sulle altre shell. Ad ogni modo, TALight è stato pensato per favorire l'esplorazione autonoma, quindi scrivere i comandi in maniera manuale (pensando e capendo cosa si sta scrivendo) potrebbe migliorare la tua comprensione; mentre seguire una sperimentazione libera dei comandi è la chiave per raggiungere la totale autonomia. Il fatto che i comandi funzionano come scritti è solo per avere un solido riferimento, e può aiutare soprattutto quando i parametri di un comando sono molti o hanno nomi lunghi.

Un **Problem Solver (solitamente uno studente)** è una persona che vuole entrare in contatto con un problema o un argomento, vuole condurre un'indagine attiva e acquisire una competenza. Potrebbe essere uno studente, un tirocinante, un dipendente o un ricercatore. Questo tutorial è pensato sia per i problem solver che per i problem maker. Un **Problem Maker (solitamente un insegnante o uno studente senior)** è una persona che vuole trasmettere una competenza e ha deciso di farlo costruendo un problema, un gioco o una sfida che comprende servizi con cui il problem solver può interagire ed esplorare.

Che tu sia un Problem Solver o un Problem Maker, i tutorial presenti in questa sezione per la guida all'utilizzo di TALight devono essere letti nell'ordine in cui si trovano. Anche se sei un Problem Maker, prima di andare direttamente al relativo [Tutorial del Problem Maker](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Maker-Tutorial) è buona regola conoscere le competenze necessarie per un problem solver. Si possono ottenere queste conoscenze molto rapidamente:

  1. [Tutorial 1 per Problem Solver - con server internet da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial1-internet-server)
    Questa modalità di interazione richiede almeno l'installazione parziale di TALight (ed un server funzionante in internet a cui inviare le richieste).
  2. [Tutorial 2 per Problem Solver - con server locale da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-local-server)
    Questa modalità di interazione richiede l'installazione completa di TALight.

Entrambi i tutorial offrono esempi concreti di problemi che possono essere messi a disposizione su TALight, ma illustrano anche come ci si aspetta che i problem solver affrontino le difficolta, facendo delle richieste ai servizi messi a disposizione dal problem maker. Capire il protocollo generale di interazione, e le varie possibilità di queste, è chiaramente un prerequisito fondamentale per qualsiasi problem maker.

Vai al [Tutorial per Problem Maker](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Maker-Tutorial) solo dopo aver sperimentato entrambe le modalità di accesso ai servizi di un problema da parte del problem solver. Anche quest'ultimo tutorial richiede l'installazione completa di TALight.

I tre tutorial sopra riportati introducono tre diverse modalità per accedere o distribuire i servizi dei problemi di TALight. In particolare, il primo tutorial introduce una modalità che non richiede l'accesso diretto o completo ai file che costituiscono un problema. Inoltre, potrebbe anche essere utile vedere cosa c'è dall'altra parte del muro, per andare più a fondo e comprendere meglio l'interazione tra le due parti. La buona notizia, per operare in questa modalità, è che dopo aver [scaricato questo repository](https://github.com/romeorizzi/TALight/wiki/IT_TALight-Installation) hai già sul tuo pc una serie di problemi di test con cui poter sperimentare l'esperienza utente. Lo stesso problema verrà visto più di una volta dalle diverse prospettive, e avrai sempre un accesso diretto e completo, oltre a quello illustrato con la modalità prevista sopra.

La prima cosa fondamentale da capire è il modo in cui il server e il client interagiscono. La comunicazione che avviene può essere difficile da capire e può creare della confusione all'inizio, ma se segui i tutorial nel loro ordine, ogni mistero verrà risolto gradualmente. Sebbene il comando `rtald` può non essere strettamente necessario al problem solver nella modalità esposta nel Tutorial&nbsp;1 (almeno in linea di principio), qui avrai anche la possibilità di ispezionare ogni file e codice sorgente, oppure potrai avviare sia il server che il client e lasciarli interagire per sperimentare la comunicazione tra i due. Questa è la seconda modalità, trattata nel Tutorial&nbsp;2 dove imparerai come attivare il server `rtald`.

Il server `rtald` è un demone che devi innanzitutto attivare; dopodiché è possibile inviargli le richieste tramite il client `rtal`. Il server offre due principali modalità di attivazione:

1. `rtald` attivato per servire richieste relative a problemi che si trovano sulla tua macchina locale e provenienti dal client locale. In poche parole la comunicazione avviene completamente all'interno del tuo pc. Questa modalità è descritta nel [Tutorial 2 per Problem Solver - con server locale da CLI](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Solver-Tutorial2-local-server).

2. `rtald` attivato da un problem maker o da provider/dispatcher per servire richieste relative a problemi che si trovano sulla tua macchina locale e provenienti da client presenti su altre macchine, ma che arrivano attraverso Internet. In questo caso il tuo demone `rtald` avrà bisogno del bind address e della porta da cui dovrà ascoltare all'esterno e su cui stabilire una connessione con altri demoni `rtald`. Questa modalità è descritta nel [Tutorial per Problem Maker](https://github.com/romeorizzi/TALight/wiki/IT_the-TALight-Problem-Maker-Tutorial).

Nota: TALight suppone che il client `rtal` sia invocato da una shell POSIX-like, in modo che la comunicazione con il server `rtald` avvenga attraverso flussi POSIX standard. Stiamo anche sviluppando soluzioni per accedere a servizi TALight direttamente da browser, ma attualmente non sono disponibili per un utilizzo stabile; al contrario l'interazione con la CLI è presente con l'obiettivo di restare alla base dell'architettura di TALight (anche come competenza da poter usufruire in futuro).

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
