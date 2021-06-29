## USARE TALIGHT DA BROWSER: replit

L'intera raccolta di problemi di questo tutorial multistadio è ospitata nel cloud del web service server `wss://talight.tk/tutorial` che espone pubblicamente tutti i servizi dei problemi. Per iniziare in modo naturale con TALight, puoi prima esplorare i problemi di questa raccolta distribuita da questo server.

In questa sezione vediamo come utilizzare un browser per far funzionare un client TALight esportato da un servizio ospitato sul cloud.
Se non hai il permesso di installare nulla sul tuo PC, questo ti permette di esplorare cosa potrebbe offrirti TALight. È possibile utilizzarlo anche da un tablet o da uno smartphone (in quel caso gli impedimenti diventeranno comunque più gravi).

___
Un'ottima opzione per un servizio cloud che consente di utilizzare un client `rtal` è `repl`, un servizio gratuito interessante per l'apprendimento dei linguaggi di programmazione. Dal sito `repl` puoi giocare con il problema anche operando dal tuo linguaggio di programmazione e ambiente preferito.
Pertanto, questa opzione potrebbe essere sufficiente per lavorare sulle problematiche di una collezione TALight per un corso a cui sei iscritto o per un percorso didattico messo a tua disposizione.


## Come accedere ad un client repl TALight nel cloud che supporta il tuo linguaggio di programmazione preferito

Scegli il tuo linguaggio di programmazione preferito dal seguente elenco. Se manca, chiedici di aggiungerlo. Se sei disposto ad interagire anche scrivendo del codice, ti daremo la possibilità di farlo; oppure scegli un elemento nell'elenco se un'interazione diretta senza codice è tutto ciò che potrebbe interessare a te o ai tuoi studenti.

1. [python](https://repl.it/@RomeoRizziUniVR/rtalpython#README.txt)
2. [cpp](https://repl.it/@RomeoRizziUniVR/rtalcpp#README.txt)
3. [c](https://repl.it/@RomeoRizziUniVR/rtalc#README.txt)

Piuttosto che utilizzare direttamente queste repls, ti suggeriamo di creare il tuo account repl (gratuito) e quindi clonare una delle repls di cui sopra per renderla tua e personalizzarla a tuo piacimento. Questo ti rivelerà permessi e modalità d'uso più potenti.


## Come eseguire un fork (biforcare) del repl di TALight che abbiamo impostato per te e personalizzarlo in base alle tue esigenze

1. **Apri un account** (uno gratuito sarà sufficiente) sul fantastico servizio [https://repl.it](https://repl.it).

2. **Sperimenta cosa può offrire questo ambiente** e personalizzalo, visitando il sito [replit](https://replit.com).

3. **Vai sul nostro repl TALlight per quei linguaggi di programmazione che ti piacciono, ed esegui un fork (biforcazione)** per renderli tuoi. In questo modo ti troverai con un ambiente piuttosto personalizzato, che ti offre in un unico posto sia il tuo linguaggio di programmazione preferito, sia i binari che compongono la piattaforma TALight, che i problemi per quel programma/raccolta.

Ovviamente, sarà necessario aggiornare i binari e la raccolta di problemi quando si comincia a lavorarci sopra. Un modo semplice per farlo è tornare al repl originale e biforcarlo di nuovo. Ovviamente, sta a te portare anche in questo nuovo fork tutto il lavoro che hai raccolto nel precedente come, ad esempio, bot e soluzioni che potresti aver sviluppato.


## Cosa fare una volta che sei su rtal repl per il tuo linguaggio di programmazione preferito?

Fare clic sul tab Codice (Code) per visualizzare il README.txt (LEGGIMI.txt) in cui è possibile trovare tutte le informazioni necessarie per utilizzare TALight su replit.
In particolare, apri la shell e richiedi i servizi TALight dalla sua riga di comando. Per fare ciò, digitare l'eseguibile rtal che abbiamo inserito lì. Il comando rtal accetta una serie di argomenti che possono essere ampliati dal problem maker (creatore di problemi). Devi scoprire tu stesso le possibilità arbitrariamente ricche messe a disposizione per ogni singolo problema. Per darti un primo inizio, ecco alcuni esempi di comandi che potresti eseguire per esplorare quali servizi sono offerti:

```bash
./rtal -s wss://talight.tk/tutorial help
./rtal -s wss://talight.tk/tutorial list
./rtal -s wss://talight.tk/tutorial list sum -v
./rtal -s wss://talight.tk/tutorial connect --help
./rtal -s wss://talight.tk/tutorial connect sum synopsis
./rtal -s wss://talight.tk/tutorial connect sum synopsis -a service=free_sum
./rtal -s wss://talight.tk/tutorial connect sum synopsis -a service=help
./rtal -s wss://talight.tk/tutorial connect sum -a page=sum_and_difference help
./rtal -s wss://talight.tk/tutorial connect sum free_sum
```

***

### Indicazioni:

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
