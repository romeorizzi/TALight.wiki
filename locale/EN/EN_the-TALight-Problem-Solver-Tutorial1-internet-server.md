# User Guide: the Problem Solver TUTORIAL 1

## General Introduction

Once the two executable `rtal` and `rtald` are built and conveniently available then you can already use `TALight` both in local and in connection to an external server exposing TALight problems and other material for a course, a didactic path or project, a competition, a scouting selection, a challenge, or a game.

Whether you are a **Problem Solver (usually a student)** or a **Problem Maker (usually a teacher, or a senior student)**, a general truth and assumption in `TALight` is that [working first in local](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation), whenever possible, is the best way to experiment, learn and develop. You go out in the wide when ready. Active learning is better organized as a multistage process.

After [downloading this repo](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation) you already have on your machine a set of working test problems to experiment with, and this section offers you a tutorial on them.

The first thing to understand is the way the server and the client interact. This can be confusing at first but every mistery will soon be dispelled. Though the `rtald` command might not be necessary (at least in principle) to the student in certain settings, for experimenting with the problems in our tutorial you need to launch both the server and the client and let them interact. The server `rtald` is the daemon and you need to activate it first, then you can issue many requests to it through the client `rtal`. The server offers two main modalities of activation:

1. `rtald` activated to serve requests concerning problems sitting on your local machine and coming from the local client.

2. `rtald` activated by a problem maker or provider/dispatcher to serve requests concerning problems sitting on your local machine and coming from clients on other machines but reaching it through the internet. In this case your `rtald` daemon will need the bind address and the port from where to listen from the outside world and on which to establish connection with other `rtald` daemons.

In this tutorial we start with examples concerning modality 1 since all main features appear there.
In particular, this is certainly true with the problems of this tutorial that are entirely public and already downloaded with this repo.
Moreover, working in local prompts you to action, makes for a more concrete understanding, and fosters your experimental attitudes and skills which is one of the goals of `TALight`.

* **As a [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server)
  * [The Problem Solver Tutorial 2 - local server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-local-server)**, the time to connect to the internet comes only when you want to work on problems that (in full or in part) are not openly published (competitions, exams, didactic reasons, privacy reasons, copyright reasons, ...) or to multiplayer problems or games.

* **As a [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)**, you should consider offering the services for a problem from an internet server when your aim is to manage a competition, scouting selection, exam, or you want to offer a challenge through the internet with some control on the flow of information (for example when with your problems you want to instruct a client to the use of a product). Or possibly when you want to offer a very user friendly and attractive service.

When creating a problem and designing, implementing and experimenting its services within `TALight` you do not need to offer these services online through an internet server. You can experiment them in local and share them by other means with other problem solvers or makers and collaborators to that project. Each of these recipients will have the possibility to make them alive in local with the open source `TALight` platform.
In good conclusion, you need modality 2 almost only to offer a service on the web for problems where some services to the problem solver require pieces that for some reason you do not want to make public. Though the example problems are fully public (you download them as a whole with this repo), still their directory structure is organized as they were not. In the public directory of a problem it is customary to place links to all the materials of the problem that can be made public without spoilering in any way the problem (as for its intended use). 

In the case of the problems of this tutorial the whole of the materials comprising them is included in the directory with their names.
Nonetheless, one of the first uses of the `rtal` client you will see in this tutorial is how to get the public material for a problem.


## Some commands to prove the available functionalities
**We assume that, in one way or the other ([TALight on browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Browser-replit) or [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)), you now have the terminal and an `rtal` executable properly placed and working as explained above.**
From here, try out the following actions.

To get general help on the `rtal` command and its subcommands:

```bash 
rtal -s wss://talight.tk/tutorial help
```

To get more specific help on an `rtal` subcommand:

```bash 
rtal -s wss://talight.tk/tutorial help connect
```

To see the list of problems currently available on our tutorial collection as deployed from `wss://talight.tk/tutorial`, use the `list` subcommand of the `rtal command`:

```bash 
rtal -s wss://talight.tk/tutorial list
```

With:

```bash 
rtal -s wss://talight.tk/tutorial get sum
```

you invoke the `get` subcommand to download the `.tar` file `sum.tar`. This file is the archive of the public folder of problem `sum` on the `wss://talight.tk` server. Once you untar this folder, you find into it the statement of the problem `sum` and all other material relating to the problem (explanations, videos, links, ...) that the problem maker has collected and decided to make public (i.e., accessible to you through this simple mechanism). The folder `public` may be a rich tree of directories, and the whole tree, together with any material that is symlinked from within the tree (even if the material il placed outside) will then end up in the archive downoladed by the problem solver.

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


By using the `-v` flag of the `list` subcommand

```bash 
rtal -s wss://talight.tk/tutorial list -v
```

you get a more verbose output where, for each problem, all services currently available for that problem are also listed out in a sublist.
However, this whole list will be too long while usually you are interested in exploring the one single problem on which you are working. The best way to conduct this sort of exploration is by means of the `synopsis` service but, for now, just issue the following command in order to get information specific to one single problem, e.g. to problem `sum`:

```bash 
rtal -s wss://talight.tk/tutorial list sum
```

```
- sum
  * free_sum
    # lang [it]
    # num_questions [10]
    # numbers [twodigits]
    # obj [any]
  * help
    # lang [it]
    # page [help]
  * sum_and_difference
    # lang [it]
    # num_questions [10]
    # numbers [onedigit]
  * sum_and_product
    # lang [it]
    # num_questions [10]
    # numbers [onedigit]
  * synopsis
    # lang [it]
    # service [synopsis]
```

In this way you learn that 5 services are currently available for problem `sum`:
`free_sum`, `sum_and_difference`, `sum_and_product`, `help` and `synopsis`.
For each of these services you also get the sublist of its arguments. An argument may have a default value (reported within the brackets), in which case the argument is optional. Otherwise the argument is mandatory. When an argument is optional and you do not specify a value for it, then its default value is assumed.

But how do you know the set of possible values for a given parameter?
To verbose out all possible options for the arguments use:

```bash 
rtal -s wss://talight.tk/tutorial list -v sum
```

Here you should get a list with the very same length and items as the one displayed above, but the description of the items is now expanded.
For example, looking only at the items relating to the `free_sum` service we now read:

```bash 
  * free_sum
    # lang [it] ^(hardcoded|en|it)$
    # num_questions [10] ^([1-9]|[1-2][0-9]|30)$
    # numbers [twodigits] ^(onedigit|twodigits|big)$
    # obj [any] ^(any|max_product)$
```
Notice how the possible values of an argument are specifyied by means of a regular expression.
Therefore, the 3 possible values for the argument `lang` are `hardcoded`, `en` and `it` whereas the 30 possible values for the argument `num_questions` are the integers in the closed interval [1,30].
We refer to [regexp syntax](https://docs.rs/regex/1.4.3/regex/#syntax) to know more about the syntax of the regular expressions we have adopted (the standard ones for the Rust language).

### the `synopsis` service 

All problems offer a `synopsis` service. This is meant to provide help and convey time contextual information on the porpuse, usage, and syntax for a best possible use of any service problem. To specify the service use the `service` argument as follows:

```bash
./rtal -s wss://talight.tk/tutorial connect sum synopsis -a service=free_sum
```

In this syntax `synopsis` is regarded as a service of the problem `sum` and has ben called with its `service` argument set to `free_sum`.
In this way the user gets all the pertinent information on the `free_sum` service of the `sum` problem. In particular, the user gets a list of all the arguments of the `free_sum` service. The `synopsis` service is much more informative and supportive than the `list` subcommand since it also provides meaning, intended use, and examples.

To know more about the `synopsis` service just call it as follows.

```bash
./rtal -s wss://talight.tk/tutorial connect sum synopsis
```

Indeed, the default argument for the synopsis service is usually `synopsis` itself.


### the `help` service 

Problem `sum` also offers an `help` service

```bash
./rtal -s wss://talight.tk/tutorial connect sum -a page=sum_and_difference help
```

This is meant to expose a sort of man pages on a problem. What written in these pages is less constrained and follows a less rigid format than the information conveyed by the `synopsis` service.
However, currently we have done this only for the `sum` problem and we still have to take decisions on whether and how to structure and/or organize this further information channel.




***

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
