## HOW TO USE TALIGHT: PROBLEM MAKER

**A problem maker is whom aspires to transmit a competence. It might be either an employer, or a trainer, or a teacher, or a senior trainee or student. If you want to try yourself as a problem maker then you are at right place!**

The prerequisites are:

* you want to transmit or promote some competences or methodology that you understand something about.

* you have already made a full installation of TALlight on your local machine;

* you have already played with some TALight problems as a problem solver, so that you have a first idea on what these problems might be about and can potentially reach out and offer.


This section of the Wiki does not have a structure yet. We will take some time to sort out the few ideas we have begun collecting here. Right now we are conducting our first experimentations with the design and making of TALight problem.  

We recommend you to take close inspiration (and also sheer borrow shared code) from the examples before developing your own solutions that might isolate you. Similarly, we also recommend you to share what you develope. In this way, you might get extra motivations and even unexpected help. This is a general truth both in the world of open software but also in the education sector.

The problems in our `tutorial collection` prompt and stimulate the problem solver but are also meant to illustrate how making new interesting problems under TALight is in your reach. And actually, some making might also be at reach of your problem solvers, which is an important extra-point in our vision. TALight is meant to be simple to work with and highly democratic. When discovering and learning are placed in the center it is only natural and fully auspicable that these role distinctions dynamically evolve, and TALight might reveal a catalyst and a source of opportunities under this respect.

A well done problem pays care to a few sensible principles:

1. **no one left behind**: the feedback provided to the students should be rich and supportive. Yes, always stimulating, but also make sure no dead point or situation of stale might arise for a problem solver. Always explain with clarity what is the problem in a faulty interaction by the problem solver. Let the problem solver ask for the degree of feedback he might be in need of. But also, and of course, trust he will have a preference for non spoilering feedback and do your best to provide such.
2. **brake on through to the other side**: when solving problems and interacting with the system, problem solvers should grow autonomous and get the desire and competence to become problem makers on their own. In fact, this will be the true mark on how much they have learned and grown. And teaching is so much more rewarding when collaboration arises.
3. **didactic projects articulated into problems** might be better than single problems. Consider going for them when a problems begins to explode with too many services and variations.
5. **sharing and collaborating** on these didactic projects might be highly motivating and rewarding for teachers and an occasion to brake isolation.
6. **your students might actually learn more if you involve them as collaborators** and this might help to solve many problems and deviations of our school systems. 
7. **no installation should be required from problem solvers in the early grades of school**. Didactic toys running in browsers are more than enough to stimulate various competences and deliver a wide range of teachings. And kids also have a lot to play with their bodies and other dimensions. Outliers can always move to materials designed for older kids.    

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/maria-montessory-sociality.jpeg)


We suggest you to consider sharing your repos with collaborators (and consider having your students among them). This might allow for better and new opportunities and energies to come to life. You can collaborate with teachers spread elsewhere in your country but committed to the same topic. This opens the possibility to really join the forces for the design of joint didactic projects and programs and the realization of didactic curricular material.
As for your students, collaborating to the realization of a problem will not only add learning opportunities in depth and in width, but also add meaning, involvement, and participation.

When you have a full installation and launch the `rtald` daemon on a problem collection placed on your local machine then your possibility to test everything will be enanched. Not only you can now test your bots in local before confronting them with the services in the cloud, but now you can also watch them more closely when both ends of this interaction sit on your local machine. Now you can modify also the service server programs by the problem maker and add prints to debug the communication protocol, or even adapt it as you prefer.
This extra freedom in experimenting is also a precious opportunity to get under the hood by doing and has the further benefit to facilitate the transition from problem solver to problem maker. Making is the best and ultimate way of learning and can also offer opportunities for real projects that turn the evaluation from an artificial and frustrating to a stimulating and really inclusive experience. In the next section we will see how the problems can be fully accessed in the backstage. The problem collection is a public git repo. To follow us there you will need to set up `git` on your machine. If you did not already have `git`, go to [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)

## How to create a problem

Clearly, problem making is an art. More than we can say is already in your hearth and passion. Our only intention here in this section is to smooth your way to acquire our tools.

To make a problem you have to:

1. start from a competence you want to transmit, think about it closely decompose it or characterize it as you can, see if you can pose challenges that ask for the various subcomptences, make them alive, and offer a path to go deep into them.

2. compose a document containing the statement of the problem, and think of services that could support, guide, stimulate the problem solver in the explorations activities that he should be facing in working on the problem. Facilitate him on some difficult passages but always avid spoilering.

3. allow the problem solver to set the feedback levels he needs: never give more feedback than strictly required not to spoiler the problem. Always give enough feedback options so that the problem solver is never left alone.


4. also allow the problem solver to set its own goals by offering a quit diverse set of goal options. Use some of the goals to force the problem solver to take certain routes or approaches that might be unnatural to him at first (interactive services offer you many opportunities to do so).

5. summarize these services into the meta.yaml file in the root of the folder of the problem.

If you lounch:

```t
tree ~/TALight/example_problems/tutorial/sum 
```
you will discover the main directories usually comprising the problem folder.
These are:

1. `statement`  is the folder were we keep the statement which can be in any format you might prefer (.txt, .tex, .pdf, .doc, .mp4, .mov, ...) and produced with your preferred tools. This folder can contain docs in various languages, and also multimedia.    

2. `services` is the folder were we organize and obtain the executable codes providing the services. It usually contains one subdirectory for every service.
    In the examples of the tutorial at the next level we have directories for various languages since we want to show to the problem maker that and how he can use the programming language he prefers. There is no need to write more than one code for a same language. One single code in a language of your choice will serve all students (irrespectively of the programming languages they use, if any).

3. `meta.yaml` contains a list of the services with information on the executable to call to satisfy a request and on the possible parameters for these calls.
It is a good idea to begin compiling this file while organizing the statement and taking decision on the problm you want to propose and its services.
The incormation here collected is what is returned by commands like

```t
rtal list morra -v
```

Please, compare the output of this command and what written in the file `meta.yaml`.
Also, try to modify some f its line, like for example substituting
the lines
```t
  sum_and_difference:
    evaluator: [services/sum_and_difference/python/advanced/sum_and_difference_server.py]
```
with the lines
```t
  sum_and_difference:
    evaluator: [services/sum_and_difference/python/simple/sum_and_difference_server.py]
```
in the `~/TALight/example_problems/tutorial/sum/meta.yaml` file 

This should allow you to test the simpler versions of codes that serve the intended service. See how simple serving a problem can be before entering in the (only superficial) obfuscations coming with colored outputting and multilingual support.
As you can see, both for problem `sum` and for problem `morra` all services are implemented both in a simple and in an advanced manner. Starting from the simple and then looking at the advanced should help your way through to all the little proficiency needed on the technical level, and ready to express yourself on the creative side of problem making.

There is also a service for checking whether a `meta.yaml` file is fit:

```t
rtalc ~/TALight/example_problems/tutorial/sum
```
it should out no line of error since/when this file is ok. The path it takes as argument is the path of the folder containing the `meta.yaml` file organizing the services of the problem.


# More stuff


You should consider offering the services for a problem from an internet server when your aim is to manage a competition, scouting selection, exam, or you want to offer a challenge through the internet with some control on the flow of information (for example when with your problems you want to instruct a client to the use of a product). Or possibly when you want to offer a very user friendly and attractive service.

When creating a problem and designing, implementing and experimenting its services within `TALight` you do not need to offer these services online through an internet server. You can experiment them in local and share them by other means with other problem solvers or makers and collaborators to that project. Each of these recipients will have the possibility to make them alive in local with the open source `TALight` platform.
In good conclusion, you need to deploy on the internet only to offer a service on the web for problems where some services to the problem solver require pieces that for some reason you do not want to make public. Though the example problems are fully public (you download them as a whole with this repo), still their directory structure is organized as they were not. In the public directory of a problem it is customary to place links to all the materials of the problem that can be made public without spoilering in any way the problem (as for its intended use). 


# Python packages needed when developing problems in python

When installing TAlight for using it as a problem-maker or problem-deployer you need to install the packages that are needed by the programs that you write, and also by the libraries that have been already developed for supporting you in this task.
Currently, we have implemented such libraries only for python, since python is very good for fast prototyping. This also means that it is most likely you will end up implementing your problems in python.
The set of python packages that you will need to install vary with the problems you want to deploy or make, and the TALight libraries they involve. This set will include:

    1. termcolor
    2. ruamel

come installarli:

Se sei su WIndows, la via principale per installare pacchetti python è usare pip.

Se sei su Unix (Linux o Mac), puoi sempre usare pip come su Windows, ma quando possibile dovresti attenerti ad utilizzare il gestore di pacchetti del tuto sistema operativo, per meglio preservare l'integrità.
Il gestore di pacchetti dipenderà dal tuo sistema operativo e distribuzione, ma resta valido l'approccio del seguente esempio:

ricerca pacchetto (su Linux con distribuzione che ha apt come gestore di pacchetti):
```
   apt search python termcolor
```

installazione:
```
   sudo apt install python3-termcolor
```

Per ruamel faccio:
```
   sudo apt install python3-ruamel.yaml
```
ruamel altrimenti c'è anche su conda

# Support to easy the translation of the feedback messages of a problem into other languages (multilanguage)

I feedbackBooks sono dei file .yaml che servono per la traduzione delle frasi di feedback nelle varie lingue. QUando stai realizzando il tuo problema e i suoi servizi, non curartene: concentrati sul produrre un bel feedback, ricco e stimolante embedded nel servizio che andate implementando. La traduzione rimarrà agevole (e sarà anche più opportuna solo) in una seconda fase. Presta solo questa attenzione:

    Ogni volta che scrivi (printi) un messaggio rivolto al problem solver, usa la funzione:
```
      LANG.render_feedback(chiave, stringa_messaggio)
```
dove:
   chiave è una stringa breve che cerca però di coinvogliare l'idea del ruolo di quel messaggio.
   Nota: puoi usare la stessa chiave in due chiamate diverse di uno stesso servizio solo se anche le stringhe_messaggio sono identiche.

   stringa_messaggio: è la stringa di feedback nella lingua da tè scelta per quelli che saranno i messaggi hardcoded (embeddati dentro il codice che scrivi). IL sistema attorno è fatto per poi poter cambiare facilmente queste stringhe_messaggio con altre di altre lingue semplicmente realizzando unfeedbackBook per ogni lingua che si intende supportare per quel servizio. La realizzazione di un feedbackBook (un file yaml che raccoglie la lista di coppie (chiave,valore) )  non richiederà alcuna competenza di programmazione.
Nota: la stringa_messaggio può essere costruita in loco (dentro la chiamata a LANG.render_feedback), e spesso è di fatto una f-string per facilitare questo processo di costruzione (vedere esempi). 


Esempi:

1.    LANG.render_feedback("not-well-formed-treatment", "We have a problem. The following treatment is not consistent:")
       stampata tale frase poi si procede a stampare l'oggetto trattamento (la sua rappresentazione standard) senza bisogno di coinvolgere LANG.render_feedback   dato che a questo punto non serve diversificare a seconda della lingua.

2.   TAc.print(LANG.render_feedback("not-efficient", f'# No. You solution is NOT efficient. When run on your machine, it took more than one second to unrank a treatments with {n_pills} pills.'), "red", ["bold"])

Notare che tipicamente LANG.render_feedback diventa a sua volta argomento di una chiamata o a print dy python oppure a  TAc.print  che aggiunge la dimensione del colore.
Ad esempio, tornando all'esempio 2:

     TAc.print(LANG.render_feedback("not-efficient", f'# No. You solution is NOT efficient. When run on your machine, it took more than one second to unrank a treatments with {n_pills} pills.'), "red", ["bold"])

## la classe ENV

La classe Env serve per lettura degli argomenti passati da rtal ad rtald al momento della chiamata dle servizio.

TALight è un'architettura client/serve. Il client è rtal ed il server è rtald. Quando sviluppate problemi vi conviene averli entrambi sulla stessa macchina, ma quando depolyate il problema dal cloud, allora il server rtald erogherà i suoi servizi dal cloud. In ogni caso queste due componenti dialogano tramite streams (ossia scambiandosi stringhe). Ad ogni chiamata di servizio, per ogni agomento del servizio, rtal invia a rtald il valore per quell'argomento in una stringa. La libreria Env si occupa di leggere quelle stringhe e di arricchirle semanticamente interpretandole alla luce del loro tipo.
Come fà Env a sapere di che tipo ciascuna di queste stringhe vuole essere? Queste informazioni gliele passi  attraverso  la "args_list".
Pertanto, il file *_driver.py  che implementa ciascun servizio è strutturato con una parte iniziale che in pratica è più un form dove vengono raccolti dati a attivati certi oggetti di libreria intesi a creare un ambiene di sviluppo omogeneo per il problem maker. Poi hai la parte dove occorre  scivere il codice.
Queste due sezioni sono separate in modo netto dalla riga:
```
## START CODING YOUR SERVICE:
```
in modo che al problem maker sia chiaro su quale parte deve concentrare i suoi sforzi più impegnativi.

## TALinputs
   TALight vuole supportare al massimo il problem solver, che può perdersi in una miriade di modi. Ogni colta che l'utene sbaglia qualcosa, TALight vuole fornire un messaggio chiaro che offra tutta l'informazione di contesto in modo trasparente così che alla prossima chiamata del servizio l'utente sappia cosa fare, senza mai rimanere bloccato.
   Fare questo è molto faticoso perchè significa prevedere una pletora di possibilità e gestirle separatamente nel codice, assegnando a ciascuna di esse un messaggio di feedback di estrema prossimità, scritto mettendosi nei panni del problem solver, supportandolo ma evitandolo di spoilerare il problema.
   Per rendere sostenibile questo sforzo vi sono due accorgimenti:
   1. non sforzarsi in alcun modo di tenere in piedi un dialogo, uscendo al primo errore. La politica è: si offre un messaggio di feedback chiaro ed efficace, e si esce con exit(0) perchè per oggi abbiamo fatto abbastanza, ossia il servizio ha funzionato correttamente!
   2. siccome non vogliamo che il problem-maker debba occuparsi di dettagli quali il parsing dell'input (che lo allontanerebbero dall'iperuranio che offre il giusto contesto concettuale del problema) e vogliamo che i vari feedback dei vari servizi e problemi abbiano una certa consistenza che viene rapidamente respirata dal problem solver, la soluzione è avvalersi di librerie per embeddare i livelli più bassi della gestione dell'input.
   Attualmente spingiamo per l'adozione della libreria TALinput, almeno finchè qualcuno non progetterà una librerie che la batta (magari quando il progetto TALight sarà più maturo). 




# i bots

Alcuni servizi TALight offrono dialoghi. IL problem solver può esplorare il servizio affrontando il dialogo in prima persona e cercando di sostenerlo.
In questo modo acquisisce anche il protocollo entro il quale il dialogo deve avvenire.
In un secondo momento, per dimostrare di possedere fino in fondo la competnza esibita tentativamente, o per fornire dimostrazione algoritmica di un certo fatto, può scrivere un bot che gestisca il dialogo in sua vece. Una ricetta che esibisca infallibilmente la competenza costituisce infatti una dimostrazione costruttiva che una certa cosa possa essere sempre fatta, che una soluzione esista sempre, che una proprietà sia universalmente vera.


# Troubleshooting

Question: le volevo chiedere poi se è normale che in alcuni file, ad esempio multilanguage, ci sia scritto semplicemente "../../../../TAL_lib/python/multilanguage.py"

Answer: questi file sono symlinks, e probabilmente se li leggi così, ossia per quello che è il loro contenuto testuale, allora sei su Windows, e prima di fare danni dovresti abilitare il developer mode (disponibile da un certo Windows in poi, si cerchi nel web) e quindi richiedere il supporto dei symlink: dopo aver fatto questo rinstallati git da capo (con la git bash) e questa volta verso la fine dell'installazione ti verrà chiesto se vuoi supportare i symlink. Certo che sì!
I symlink sono utilissimi perchè puntano ad altri file che in questo modo possono essere messi a fattore comune evitando la dublicazione di codice e contenuti con tutti i problemi che essa comporta.

Question: ho problemi a far funzionare i bot

Answer: Romeo Rizzi, [7/16/22 4:42 AM]
riguardo ai bot ci sono più cose da dire.

1. La prima è che, se siete su Windows, allora non basta che abbiate assegnato permessi di esecuzione al vostro file  my_bot.py  perchè windows lo possa considerare un programma eseguibile. Windows guarda infatti che l'estensione sia .exe, è questo il suo criterio per stabilire se il file è eseguibile. 
Pertanto, se per eseguire lo script my_bot.py dovete necessariamente richiamare l'interprete, ossi immettere:
   python my_bot.py
allora allo stesso modo dovete fare quando inserite il bot in una chiamata a servizio dialogante.
Esempio:
```
rtal connect -e parentheses -agoal=efficient  eval_num_sol -- python ../bots/parentheses_all_DP_bot.py num_sol
```
2. Va poi detto che, cosa probablmente ancora più importante, quando si programma un servizio per bot ed un bot che ci dialoga, bisogna avere una certa attenzione e pazienza e metodo nel debugging del processo che scaturisce dal combinare i due agenti.
Si applica infatti questo adagio:

      se per scrive un codice ti serve n allora per debuggarlo ti può servire 2^2
      ma se stai scrivendo codici che interagiscono tra di loro è ancora peggio di così

Pertanto, quando si và a testare un servizio con bot, è cosa importante che si spezzi in due la fase del testing. Fortunatamente il sistema TALight lo consente bene perchè:
   1. potete testare il servizio lanciando lui da solo e svolgendo voi la parte del bot.
   2. potete testare il bot lanciando lui da solo e svolgendo voi la parte del servizio.
Solo quando vi è chiaro come questei due agenti operano (e intenderebbero dialogare) quando presi separatamente, andrete a lanciarli insieme per avere conferma sul fatto che parlino uno stesso protocollo.
Ti sorprenderà scoprire quanto, per scovare la fonte dei problemi, sia più semplice testare i due programmi separatamente: non solo si applica il principio divide et impera ma evitate anche di venire estromessi dal flusso informativo pieno.
Per esemplificare, ecco come si era fatto questo nel caso del problema triangle, dove c'erano dei problemi da correggere.
  Lanciando:
       ./triangle/bots/always_right_bot.py 1
2
76
54 83
R
2
76
54 66
R
   vi si chiarisce il linguaggio che parla il bot.
   E quando lanciate:
       rtal connect triangle eval_feasible_sol
```
...
# We have a triangle whose number of rows is:
2
# Triangle instance of reference:
2
76 
54 83 
# Given this triangle, can you provide a feasible solution?
L
# SUMMARY OF RESULTS:
...
```
(dove ho messo ... (ossia tre punti) per righe (tutte commentante, ossia che iniziano con #) che non erano di grande pertinenza, e dove il server ha chiuso subito a valle della prima richiesta perchè sono stato volutamente lento per rispondere a mano)

Già potete accorgervi che il bot ed il server non parlano lo stesso linguaggio.
Vedete il problema?
Il server scrive per 2 volte il numero 2 che intende rappresentare il numero di righe!
E' ragionevole concludere che in questo caso quello che è più ragionevole rivedere è il server, e forse il problema è stato introdotto quando si è istruito il problema a gestire un doppio formato per l'input.
Se nel meta.yaml riguardate il contratto per il servizio  eval_feasible_sol  scoprite che il servizio, giustamente, non richiede di specificare un formato come argomento. Pertanto basterà rivedere il servizio (triangle/services/eval_feasible_sol_driver.py) perchè impieghi il formato giusto (quello cui manca la riga iniziale che specifica il numero di righe del triangolo).
Vi chiederei di apportare voi questa correzzione al servizio e testare che funzioni, con la necessaria pazienza che è la prassi nel contribuire ad un progetto condiviso. Ad esempio, per condurre in senso pienamente utile questa modifica in un progetto open come TALight, dopo aver sistemato questo aspetto del problema triamgle, controllate anche che lo stesso problema non sia da correggere anche in problemi fratelli come lcs.
Data la natura del problema, saranno da considerare grossomodo fratelli quei problemi che gestiscono un archivio di istanze, ossia potete individuarli lanciando il comando:
```
   ls -d */Makefile
```
che produrrà:
```
lcs/Makefile
model_pirellone/Makefile
model_ANN_verifier/Makefile  slalom/Makefile
model_asteroid/Makefile      triangle/Makefile
model_lcs/Makefile
```

    quindi andranno come minimo controllati lcs e model_lcs ma butterei anche l'occhio su model_pirellone e model_asteroid

3. quando debuggate un servizio con bot è fondamentale avere un doppio terminale apero in modo che dal terminale dove gira il server rtald possiate vedere gli errori (od altro print debugging) generati nell'esecuzione del servizio *_driver.py
    Ad esempio, lanciando:
    ```
        rtal connect -e parentheses -agoal=efficient  eval_num_sol -- python parentheses/bots/parentheses_all_DP_bot.py num_sol
    ```
    come detto sopra, avrete visto che in sostanza il servizio funziona, però vi è un antipatico problema verso la fine. Vorremmo capire questo errore, che evidentemente è una mancata sincronizzazione nella chiusura del canale. Se guardate al terminale dove rtald è in esecuzione vedete che lì non compare alcun problema, ossia nessun errore è stato riscontrato nell'esecuzione di *_driver.py da parte del server rtald, e a questo punto potete meglio interpretare l'errore letto sul terminale dove avete lanciato il servizio:
```
Traceback (most recent call last):
  File "parentheses/bots/parentheses_all_DP_bot.py", line 130, in <module>
    num_sol_bot()
  File "parentheses/bots/parentheses_all_DP_bot.py", line 86, in num_sol_bot
    tmp = input()
EOFError: EOF when reading a line
<  WARN Program exited with non-zero code: exit status: 1
```
In teoria i servizio, quando ha finito, dovrebbe inviare la stringa "# WE HAVE FINISHED" ed il boto dovrebbe riceverla e uscire dal cliclo repl altrimenti infinito di lettura di una consegna e suo ottemperamento terminando la propria esecuzione.

Per meglio gestire queste cose e per facilitare più in genrale la realizzazione di un servizio per bot avevo introdotto la libreria:
```
   ~/TALight/TAL_lib/python/bot_lib.py
```
che introduce la classe Bot
Non solo gestisce questo aspetto sul lato del bot, infatti:
```
fgrep "WE HAVE FINISHED" ~/TALight/TAL_lib/python/bot_lib.py
                if line == '# WE HAVE FINISHED':
```
ma è intesa a facilitare il debugging quando il bot è connesso al servizio e (se il servizio viene chiamato omettendo -e) a prendere in mano il dialogo tra il bot ed il servizio prendendosi cura lei di riproporre come si stà svolgendo il dialogo, in tempo reale (invece che tutto alla fine) sul terminale dell'utente.
Purtroppo questa libreria, da impiegare sul lato dei bot, non è entrata in grande uso nello sviluppo di problemi principalmente perchè non ho saputo come comunicare che c'è.
Per reperire esempi dove viene impiegata:
```
find . -name bot_lib.py
./slalom/bots/bot_lib.py
./game_parenthesis/bots/bot_lib.py
./model_lcs/bots/bot_lib.py
./chococroc/bots/bot_lib.py
./lcs/bots/bot_lib.py
./insertion_sort/services/bot_lib.py
./insertion_sort/bots/bot_lib.py
./triangle/bots/bot_lib.py
./bubble_sort/bots/bot_lib.py
./sum/bots/python/bot_lib.py
```
in particolare chococroc e insert_sort potrebbero essere buoni esempi d'uso.



## List of Useful Tools
- [Online YAML Editor+Parser](https://codebeautify.org/yaml-editor-online)
- [onlineyamltools (visualizza i numeri di riga e le parentesi a coppie)](https://onlineyamltools.com/edit-yaml)
- [Online YAML Parser](https://yaml-online-parser.appspot.com/)
- [CyrilEx Regex Tester](https://extendsclass.com/regex-tester.html#python)
- [Crate regex](https://docs.rs/regex/1.4.3/regex/index.html)



### Directions:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Home](https://github.com/romeorizzi/TALight/wiki/EN_Home)
* [What is TALight - General Introduction](https://github.com/romeorizzi/TALight/wiki/EN_TALight-General-Introduction)
* [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser)
* [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)
  * [Installation on Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
  * [Installation on Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)
* [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight)
  * [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server)
  * [The Problem Solver Tutorial 2 - local server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-local-server)
  * [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)
