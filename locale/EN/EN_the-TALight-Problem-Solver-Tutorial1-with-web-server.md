## HOW TO USE TALIGHT

Welcome to the User Guide Area of this Wiki. It assumes you have installed TALight on your machine following the [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation) Section.
The User Guide Area comprises tutorials that show you how to interact with TALight problems from a terminal with a shell like `bash`, `zsh`, `sh` or `tcsh`. You can simply copy and paste the examples in these tutorials and you will quickly get into the game. If you have installed everything as suggested all these examples are guaranteed to work on the `bash` and, with the exception of very few of them, they also work verbatim on the other shells as well. Anyhow, TALight is meant to foster exploration and to grow faster your authonomy we suggest you to retype yourself these commands and freely experiment with variants in the arguments. The fact that the commands should work as written is only for the benefit of a solid reference and to speed up the editing when the arguments of a command get many or have long names.

The tutorials are meant to be read in their order. Before aiming at the [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial) one should first have all competences required for a problem solver. One can get these very quickly going through:

  * [The Problem Solver Tutorial 1 - with internet server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-with-internet-server)
  * [The Problem Solver Tutorial 2 - with local server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-with-local-server)

which offer not only concrete examples of problems that can be rendered in TALight but also explain how the problem solvers are expected to apprach them by appealing to the services made available by the problem maker. Understanding the general protocol and possibilities of these interactions is clearly a fundamental prerequisite for any problem maker.

Note: TALight assumes that the `rtal` client is invoked from a POSIX-like shell so that the communication with the `rtald` server happens through standard POSIX streams. We are also developing solutions to access TALight services directly from your browser, but they currently are in their infancy and the CLI interaction is here to stay: it will remain at the basis of the TALight architecture and a key competence to have also in the future.

## Introduction

Once the two executable `rtal` and `rtald` are built and conveniently available then you can already use `TALight` both in local and in connection to an external server exposing TALight problems and other material for a course, a didactic path or project, a competition, a scouting selection, a challenge, or a game.

Whether you are a **Problem Solver (usually a student)** or a **Problem Maker (usually a teacher, or a senior student)**, a general truth and assumption in `TALight` is that [working first in local](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation), whenever possible, is the best way to experiment, learn and develop. You go out in the wide when ready. Active learning is better organized as a multistage process.

After [downloading this repo](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation) you already have on your machine a set of working test problems to experiment with, and this section offers you a tutorial on them.

The first thing to understand is the way the server and the client interact. This can be confusing at first but every mistery will soon be dispelled. Though the `rtald` command might not be necessary (at least in principle) to the student in certain settings, for experimenting with the problems in our tutorial you need to launch both the server and the client and let them interact. The server `rtald` is the daemon and you need to activate it first, then you can issue many requests to it through the client `rtal`. The server offers two main modalities of activation:

1. `rtald` activated to serve requests concerning problems sitting on your local machine and coming from the local client.

2. `rtald` activated by a problem maker or provider/dispatcher to serve requests concerning problems sitting on your local machine and coming from clients on other machines but reaching it through the internet. In this case your `rtald` daemon will need the bind address and the port from where to listen from the outside world and on which to establish connection with other `rtald` daemons.

In this tutorial we start with examples concerning modality 1 since all main features appear there.
In particular, this is certainly true with the problems of this tutorial that are entirely public and already downloaded with this repo.
Moreover, working in local prompts you to action, makes for a more concrete understanding, and fosters your experimental attitudes and skills which is one of the goals of `TALight`.

* **As a [The Problem Solver Tutorial 1 - with internet server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-with-internet-server)
  * [The Problem Solver Tutorial 2 - with local server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-with-local-server)**, the time to connect to the internet comes only when you want to work on problems that (in full or in part) are not openly published (competitions, exams, didactic reasons, privacy reasons, copyright reasons, ...) or to multiplayer problems or games.

* **As a [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)**, you should consider offering the services for a problem from an internet server when your aim is to manage a competition, scouting selection, exam, or you want to offer a challenge through the internet with some control on the flow of information (for example when with your problems you want to instruct a client to the use of a product). Or possibly when you want to offer a very user friendly and attractive service.

When creating a problem and designing, implementing and experimenting its services within `TALight` you do not need to offer these services online through an internet server. You can experiment them in local and share them by other means with other problem solvers or makers and collaborators to that project. Each of these recipients will have the possibility to make them alive in local with the open source `TALight` platform.
In good conclusion, you need modality 2 almost only to offer a service on the web for problems where some services to the problem solver require pieces that for some reason you do not want to make public. Though the example problems are fully public (you download them as a whole with this repo), still their directory structure is organized as they were not. In the public directory of a problem it is customary to place links to all the materials of the problem that can be made public without spoilering in any way the problem (as for its intended use). 

In the case of the problems of this tutorial the whole of the materials comprising them is included in the directory with their names.
Nonetheless, one of the first uses of the `rtal` client you will see in this tutorial is how to get the public material for a problem.


## Some commands to prove the available functionalities
**We assume that, in one way or the other ([TALight on browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Browser-replit) or [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)), you now have the terminal and an `rtal` executable properly placed and working as explained above.**
From here, try out the following actions.

To see the list of problems currently available on our tutorial collection server:

```bash 
rtal -s wss://talight.tk/tutorial list
```

(Of course, you should write `rtal.exe` instead of `rtal` if on Windows.)

To get general help:

```bash 
rtal -s wss://talight.tk/tutorial help
```

To get more specific help on an `rtal` subcommand:

```bash 
rtal -s wss://talight.tk/tutorial help connect
```

To list the services of a deployed problem, like e.g. problem sum:

```bash 
rtal -s wss://talight.tk/tutorial list sum
```

To verbose out the format for the arguments supported by a problem service:

```bash 
rtal -s wss://talight.tk/tutorial list -v sum
```

Avendo quindi compreso che il problema `sum` offre un servizio di `help`  quali siano le opzioni disponibili per quel parametro potremmo andare a scoprire informazioni più specifiche riguardo ai servizi del problema con:
```bash
./rtal -s wss://talight.tk/tutorial connect sum -a page=sum_and_difference help
```

To request a service:

```bash 
rtal -s wss://talight.tk/tutorial connect sum free_sum
```

To request a service specifying a non-default value for a parameter:
```bash 
rtal -s wss://talight.tk/tutorial connect -a obj=max_product sum free_sum
```

To turn off the colors in the feedback (in case your situation does not support for it and our automatic detection mechanism for this limit has failed, then strange strings (called escape sequences in jargon) will clutter the feedback):
```bash 
rtal -s wss://talight.tk/tutorial connect -n -aobj=max_product sum free_sum
```

To connect a bot of yours to play on your behalf:

```bash 
rtal -s wss://talight.tk/tutorial connect -e -aobj=max_product sum free_sum -- ~/TALight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```
<details><summary><b>If you are on Windows than you should write...</b></summary>
<code>
rtal -s wss://talight.tk/tutorial connect -e -aobj=max_product sum free_sum -- python ~/TALight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
</code>
This is because only `.exe` files can be executed on Windows, scripts can not (even if their first line is the correct she-bang).

Of course, you can also use this second and longer form of the command also on Linux and Mac, but then it must be the case that the version of python set as default in your current environment is the correct one to run the bot. 
</details>


Ok, that bot did not behave that well because it was a simple one, but you can try the `sum_mymaxproductbot.py` in the same directory (of this report that you have cloned in local). Or you can assign to `sum_mysimplebot.py` a simpler task:

```bash 
rtal -s wss://talight.tk/tutorial connect -e sum free_sum -- ~/TALight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

When you succeed teaching a competence (like when you succeed instructing a bot to do something) then you get confirmed to have acquired that competence in the deep. Therefore, the submission of a bot offers a means to assess the competence. We might thus offer you an evaluation on your submissions. Apart for checking what is going on, you might then prefer to turn off the full report on the interaction between your bot and the program written by the problem maker who designed the service. In this case, just drop the `-e` flag:

```bash 
rtal -s wss://talight.tk/tutorial connect sum free_sum -- ~/TALight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

Since problem `sum` offers an `help` service, you can also get immediate directions about the problem by asking to this service, selecting the specific page through the use of arguments:

```bash 
rtal -s wss://talight.tk/tutorial connect sum help -a sum_and_difference
```

With:

```bash 
rtal -s wss://talight.tk/tutorial get sum
```

you invoke the `get` subcommand of the command `rtal` to download the `.tar` file `sum.tar`. This file is the archive of the public folder of problem `sum` on the `wss://talight.tk` server. Once you untar this folder, you find into it the statement of the problem `sum` and all other material relating to the problem (explanations, videos, links, ...) that the problem maker has collected and decided to make public (i.e., accessible to you through this simple mechanism). The folder `public` may be a rich tree of directories, and the whole tree, together with any material that is symlinked from within the tree (even if the material il placed outside) will then end up in the archive downoladed by the problem solver.

<details><summary><b>How to untar an archive</b></summary>  

Untar with:

<code>
tar -xvf sum.tar
</code>

If the archive is zipped (you can understand this since the extension will be either `.tgz` or `.tar.zip` insetad than `.tar`):


<code> 
tar -xvzf sum.tgz
</code>

On Windows you can also use any utility like 7-Zip or WinZip.

</details>


***

### Directions:

### Directions:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Home](https://github.com/romeorizzi/TALight/wiki/EN_Home)
* [What is TALight - General Introduction](https://github.com/romeorizzi/TALight/wiki/EN_TALight-General-Introduction)
* [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser)
* [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)
  * [Installation on Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
  * [Installation on Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)
* [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight)
  * [The Problem Solver Tutorial 1 - with internet server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-with-internet-server)
  * [The Problem Solver Tutorial 2 - with local server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-with-local-server)
  * [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)
