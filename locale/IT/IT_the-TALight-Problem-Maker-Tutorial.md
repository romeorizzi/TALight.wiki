## COME USARE TALIGHT: PROBLEM MAKER

**Chi ispira a trasmettere una competeza viene definito Problem Maker. Potrebbe essere un datore di lavoro, un istruttore, un insegnante, un tirocinante o uno studente senior. Se vuoi metterti alla prova come problem maker, allora sei nel posto giusto!**

I prerequisiti sono:

* vuoi trasmettere o promuovere alcune competenze o metodologie in ambiti di tuo interesse;

* hai già effettuato l'installazione completa di TALlight sul tuo computer locale;

* hai già avuto interazioni con alcuni problemi di TALight nel ruolo di problem solver, e quindi hai già una prima idea di cosa potrebbero riguardare questi problemi e cosa puoi potenzialmente offrire.

Questa sezione della Wiki non ha ancora una struttura ben precisa. Ci vorrà un po' di tempo per mettere insieme le poche idee che abbiamo iniziato a raccogliere. In questo momento stiamo conducendo le nostre prime sperimentazioni nella progettazione e realizzazione di problemi con TALight.

Prima di sviluppare le tue soluzioni, ti consigliamo di trarre ispirazione (e anche di prendere in prestito il codice condiviso) dagli esempi già presenti. Allo stesso modo, ti consigliamo anche di condividere ciò che sviluppi, in modo da fornire lo stesso aiuto che hai ricevuto. In questo modo, potresti ottenere motivazioni extra e persino ulteriori aiuti inaspettati. Questa è una verità generale sia nel mondo del software open-source, ma in generale anche nel settore dell'istruzione.

I problemi nella nostra `raccolta di tutorial` stimolano il problem solver; inoltre, hanno anche lo scopo di illustrare come creare nuovi problemi interessanti con TALight. Infatti, alcune attività potrebbero anche essere alla portata dei tuoi problem solver, il che è importante. TALight è pensato per essere uno strimento semplice con cui lavorare. Quando gli obiettivi sono la scoperta e l'apprendimento, è naturale e auspicabile che queste distinzioni di ruoli evolvano dinamicamente, e TALight potrebbe diventare una fonte di opportunità in questo senso.

Un problema ben fatto presta attenzione ad alcuni principi:

1. **nessuno lasciato indietro**: il feedback fornito agli studenti dovrebbe essere ricco e di supporto. Sì stimolante, ma è bene assicurarsi che non sorga nessun punto morto o situazione di stallo per un problem solver. Spiega sempre con chiarezza qual è il problema in un'interazione errata. Lascia che il problem solver chieda il grado di feedback di cui ha bisogno. Ma anche, ed ovviamente, poni fiducia in feedback che non spoilerano la soluzione.
2. **frenare dall'altra parte**: quando si risolvono problemi e si interagisce con il sistema, i problem solver dovrebbero crescere in autonomia e acquisire il desiderio e la competenza di diventare problem maker. In effetti, questo sarà il vero segno di quanto hanno imparato e cresciuto. E l'insegnamento è molto più gratificante quando nasce tramite la collaborazione.
3. **progetti didattici articolati in problemi** potrebbero essere migliori di singoli problemi. Considera questa idea prima che un problema inizi ad esplodere con troppi servizi e variazioni.
4. **condividere e collaborare** a questi progetti didattici potrebbe essere altamente motivante e gratificante per gli insegnanti ed un'occasione per contrastare l'isolamento.
5. **i tuoi studenti potrebbero effettivamente imparare di più se li coinvolgi come collaboratori** e questo potrebbe aiutare a risolvere molti problemi e deviazioni all'interno dei nostri sistemi scolastici.
6. **Nessuna installazione dovrebbe essere richiesta ai problem solver ai primi gradi scolastici**. I "giocattoli didattici" in esecuzione nei browser sono più che sufficienti per stimolare varie competenze e fornire un'ampia gamma di insegnamenti ai più inesperti.

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/maria-montessory-sociality.jpeg)

Ti suggeriamo di condividere i tuoi repository con i collaboratori (e considerare di avere i tuoi studenti tra di loro). Ciò potrebbe consentire la nascita di nuove e migliori opportunità. Puoi collaborare con insegnanti sparsi altrove, ma impegnati nello stesso argomento. Questo apre la possibilità di unire le forze per la creazione di progetti e programmi didattici congiunti e la realizzazione di materiale didattico curriculare.
Per quanto riguarda i tuoi studenti, collaborare alla realizzazione di un problema non solo fornirà a loro l'opportunità di apprendere in profondità ed in ampiezza, ma aggiungerà anche maggior significato, coinvolgimento e partecipazione.

Quando hai un'installazione completa e avvii il demone `rtald` su una raccolta di problemi posizionata sul tuo computer locale, allora avrai una miglior possibilità di testare tutto ciò che ti serve. Quando entrambe le estremità di questa interazione si trovano sulla tua macchina locale puoi testare i tuoi bot prima di confrontarli con i servizi nel cloud, e puoi osservarli più da vicino. Ora puoi modificare anche i programmi del server e aggiungere stampe per eseguire il debug nel protocollo di comunicazione, o adattarlo come preferisci.
Questa libertà nella sperimentazione è una preziosa opportunità per mettersi in gioco facendo, ed ha l'ulteriore vantaggio di facilitare il passaggio dal problem solver al problem maker. "Fare" è il modo migliore per imparare e può offrire opportunità per progetti reali che trasformano la valutazione da un'esperienza programmata e frustrante ad un'esperienza stimolante e davvero inclusiva. Nella prossima sezione vedremo come è possibile accedere completamente ai problemi nel backstage. La raccolta di problemi è un repository git pubblico. Per seguirli lì dovrai impostare `git` sulla tua macchina. Se non hai già `git`, vai su [[Installazione TALight](https://github.com/romeorizzi/TALight/wiki/IT_TALight-Installation).

## Come creare un problema

Chiaramente, creare nuovi problemi è un'arte. Più di quanto è già nel tuo cuore e nella tua passione. La nostra unica intenzione, in questa sezione, è di facilitare la tua acquisizione dei nostri strumenti. Noi ti mettiamo a disposizione un tool e ti insegniamo come usarlo, tu ci metterai l'inventiva.

Per creare un problema devi:

1. partire da una competenza che vuoi trasmettere; pensarla da vicino scomponendola o caratterizzandola, vedere se si possono porre delle sfide che richiedono delle sottocompetenze, renderle vive, e offrire un percorso per approfondirle.

2. comporre un documento contenente la descrizione del problema, e pensare a servizi che possano supportare, guidare, stimolare il problem solver nelle attività di esplorazione che dovrebbe affrontare. Facilitare il problem solver su alcuni passaggi difficili, ma senza dare nessun spoiler.

3. consentire al problem solver di impostare il livello di feedback di cui ha bisogno: l'idea è di non fornire mai più feedback di quanto non è strettamente necessario, per non spoilerare la soluzione del problema. Fornisci sempre un numero sufficiente di opzioni di feedback in modo che il problem solver non si trovi mai in una situazione di stallo.

4. consentire al problem solver di stabilire i propri obiettivi offrendo un insieme diversificato di opzioni. Usa alcuni degli obiettivi per costringere il problem solver a scegliere determinati percorsi o approcci che all'inizio potrebbero essere innaturali per lui (i servizi interattivi ti offrono molte opportunità per farlo).

5. riepilogare questi servizi nel file meta.yaml nella radice della cartella del problema.


Se lanci il comando:

```t
tree ~/TALight/example_problems/tutorial/sum 
```
scoprirai le directory principali, che di solito comprendono la cartella del problema.
Questi sono:

1. `statement` è la cartella in cui conserviamo le istruzioni. Può essere in qualsiasi formato tu voglia (.txt, .tex, .pdf, .doc, .mp4, .mov, ...) e prodotta con il tuo tool preferito. Questa cartella può contenere documenti o file multimediali in varie lingue.

2. `services` è la cartella in cui organizziamo i codici eseguibili che forniscono i servizi. Di solito contiene una sottodirectory per ogni servizio.
    Negli esempi del tutorial al livello successivo abbiamo directory per i vari linguaggi di programmazione, poiché vogliamo mostrare al problem maker che può usare (e come) il linguaggio di programmazione che preferisce. Non è necessario scrivere più di un codice per lo stesso linguaggio. Un unico codice in un linguaggio a tua scelta sarà sufficiente a tutti gli studenti (indipendentemente dai linguaggi di programmazione che utilizzano, se presenti).

3. `meta.yaml` contiene un elenco dei servizi con informazioni sull'eseguibile da richiamare per soddisfare una particolare richiesta, e sui possibili parametri per tali chiamate.
È una buona idea iniziare a compilare questo file mentre organizzi le istruzioni del problema.
Le informazioni qui raccolte sono quelle restituite dai comandi come

```t
rtal list morra -v
```

Per favore, confronta l'output di questo comando e quello scritto nel file `meta.yaml`.
Inoltre, prova a modificare alcune delle sue righe, ad esempio sostituendo
le righe

```t
  sum_and_difference:
    evaluator: [services/sum_and_difference/python/advanced/sum_and_difference_server.py]
```
con le righe
```t
  sum_and_difference:
    evaluator: [services/sum_and_difference/python/simple/sum_and_difference_server.py]
```
nel file `~/TALight/example_problems/tutorial/sum/meta.yaml`. 

Ciò dovrebbe permettere di testare le versioni più semplici dei codici che processano il servizio previsto. Guarda come può essere semplice risolvere un problema prima di entrare negli offuscamenti (solo superficiali) che arrivano con l'output colorato e il supporto multilingue.
Come puoi vedere, sia per il problema `sum` che per il problema `morra` tutti i servizi sono implementati sia in maniera semplice che avanzata. Partire dalle cose semplici e poi passare alle cose più avanzate dovrebbe aiutarti a raggiungere tutte le competenze necessarie a livello tecnico, e darti la tranquillità per esprimerti sul lato creativo nella stesura dei problemi.

C'è anche un servizio per verificare se un file `meta.yaml` è corretto:

```t
rtalc ~/TALight/example_problems/tutorial/sum
```

non dovrebbe restituire nessuna riga di errore quando questo file è ok. L'argomento richiesto è il percorso della cartella contenente il file `meta.yaml` che organizza i servizi del problema.


# Ulteriori informazioni


Dovresti considerare di offrire i servizi di un problema tramite un server Internet quando il tuo obiettivo è: gestire una competizione, una selezione di scouting, un esame o vuoi offrire una sfida tramite Internet con un certo controllo sul flusso di informazioni (ad esempio quando con i tuoi problemi vuoi istruire un cliente all'uso di un prodotto); o forse quando vuoi offrire un servizio molto intuitivo ed attraente.

Quando si crea un problema e si progetta, implementa e sperimenta i suoi servizi all'interno di `TALight` non è necessario offrire questi servizi online tramite un server Internet. Puoi sperimentarli in locale e condividerli tramite altri mezzi con altri problem solver o problem maker che sono collaboratori di quel progetto. Ciascuno di questi destinatari avrà la possibilità di testarli in ​​locale con la stessa piattaforma open source `TALight`.
In conclusione, è necessario distribuire su Internet solo per offrire un servizio sul web per problemi in cui alcuni servizi al problem solver richiedono pezzi che per qualche motivo non si desidera rendere pubblici. Sebbene i problemi di esempio siano completamente pubblici (li scarichi interi con questo repository), la loro struttura di directory è comunque organizzata diversamente. Nella directory pubblica di un problema è consuetudine inserire link a tutti i materiali del problema che possono essere resi pubblici senza spoilerare in alcun modo il problema (come per la sua destinazione d'uso).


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
