## USING TALIGHT ON BROWSER: replit

The whole problem collection of this multistage tutorial is hosted in the cloud at the web service server `wss://talight.tk/tutorial` that publicly exposes all services of its problems. To have a natural start with TALight, you can first explore the problems of this collection as deployed by this server.

In this section we see how to do use a browser to operate a TALight client exported by a cloud hosted service. 
This allows you to explore what TALight might offer if you have no permission to install anything on your PC, or even from a tablet or a smartphone (in which case the impediments will however get more serious).

___
A very good option for a cloud service allowing you to operate an `rtal` client is `repl`, a very notable free facility for learning programming languages. From the `repl` site you can play with the problem also operating from your preferred programming language and environment.
Therefore, this option might suffice to work on the problems of a TALight collection for a course you are enrolled into or for a didactic path made available to you. 


## How to access a repl TALight client in the cloud supporting your preferred programming language

Choose your preferred programming language from the following list. If it is missing, ask us to add it if you are willing to interact also by writing some code, or choose any item in the list if a direct interaction with no coding is all what you or your students might be interested into. 

1. [python](https://repl.it/@RomeoRizziUniVR/rtalpython#README.txt)
2. [cpp](https://repl.it/@RomeoRizziUniVR/rtalcpp#README.txt)
3. [c](https://repl.it/@RomeoRizziUniVR/rtalc#README.txt)

Rather than then directly using these repls, we suggest you to make your own (free) repl account and then clone one of the above repls to make it your own and customize it at your will. This will disclose for you more powerful permissions and modalities of use. 


## How to fork the TALight repl we have set up for you and customize it to your needs


1. **Open an account** (a free one will suffice) on the amazing service [https://repl.it](https://repl.it).

2. **Experiment what this amazing environment can offer** you and customize it, visiting the [replit](https://replit.com) site.

3. **Go on our TALlight repl for those programming languages you like, and fork them** to make them your own. In this way you will end up with a rather personalized environment offering you in one single place both your preferred programming language, the binaries comprising the TALight platform, the problems for that collection/syllabus.

Of course, you will need to update the binaries and the problem collection when they move ahead. One simple way to do this is to return to the original repl and fork it again. Of course, it is up to you to also bring in this new fork all the work you collected in the previous one, like e.g. bots and solutions you may have developed.


# What to do once you are on the rtal repl for your preferred programming language?

Click on Code tab to view the README.txt in which you can find all the information that you need to use TALight on replit.
In particular, open the shell and ask for the TALight services from its command line. To do so, issue the rtal executable we placed there. The rtal command takes in a set of arguments that can be extended by the problem maker. You have to find out yourself the arbitrarily rich possibilities made available for each single problem.
Free exploration is the intended approach within TALight, but, just to give you a first start with this, here are a few examples of commands one could issue to explore what services are offered by the tutorial problems collection hosted at `wss://talight.tk/tutorial`.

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

## Invoking a Service


Some services will interact with the problem solver only in order to get in all the input data they need. Other services demand higher levels of interaction. In any case, the protocol of the interaction has been designed by the problem maker.

## Interactive Services

Some services involve the problem solver in an interaction designed by the problem maker. For a first example of an interaction besed services, try calling the service `free_sum` of the problem `sum`:  

```bash 
rtal -s wss://talight.tk/tutorial connect sum free_sum
```

And here is an example on how to call a service with a non-default value for a parameter:
```bash 
rtal -s wss://talight.tk/tutorial connect -a obj=max_product sum free_sum
```


## Interactive services and bots

The problem solver can make a bot that will conduct that interaction on his behalf. Some interaction based services are meant just for bots.

Here is an example on how you might call service `free_sum` of the problem `sum`, with argument `obj` set to `max_product`.


```bash 
rtal -s wss://talight.tk/tutorial connect -a obj=max_product sum free_sum
```


We suggest you to try out first a simple example service as:

```bash 
rtal -s wss://talight.tk/tutorial connect sum free_sum
```

After having experimented with the interaction offered by a service like `free_sum`, connect to it a bot you have in local.   

```bash 
./rtal -s wss://talight.tk/tutorial connect -e sum free_sum -- python ~/TALight/example_problems/tutorial/sum/bots/python/free_sum_mysimplebot.py
```

<details><summary><b>If you are on Windows than you should write...</b></summary>
<code>
rtal -s wss://talight.tk/tutorial connect -e sum free_sum -- python ~/TALight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
</code>
This is because only `.exe` files can be executed on Windows, scripts can not (even if their first line is the correct she-bang).

Of course, you can also use this second and longer form of the command also on Linux and Mac, but then it must be the case that the version of python set as default in your current environment is the correct one to run the bot. 
</details>


In this way the bot will conduct that same interaction on your behalf and express your competence on the problem. Thanks to the `-e` flag you can observe the dialogue between your bot sitting in local and the service server in the cloud. Here, for this tutorial, you could find the bot `free_sum_mysimplebot.py` among the files of this repo, but the idea is that the problem solver will organize and meta reflect on the involved competences while preparing his own bots. Such a service is meant to offer a convenient way to test the bot and get rich and informative feedback on its behaviuor. This will help to cleanse out the programming bugs at first, but it is meant to assess the competences themselves, and to provide further awareness and challenges. Indeed, the behaviour of most of the services meant for bots can be regulated through arguments which allow the problem solver to set both its own goals and the feedback level he desires from the server. The idea is to let the problem solver authonomously decide when he needs more help or when he does not want to get any spoilering on the problem.  

However, not all TALight services are meant for bots. Indeed, TALight is meant to be used also by problem solvers that do now know how to code and can offer a supportive and entertaining environment also for them. And even problems explicitly addressing coding comptences can comprise a rich set of services meant just for human exploration.

A bot is any automatic system set up by the problm solver. It can be written in any language and then trigger any other software component or library. The problem solver has full control over it since it runs on its local machine.

We assume the bot `sum_mysimplebot.py` run with success, getting positive feedback from the service.
Now, if you run it as follows:

```bash 
rtal -s wss://talight.tk/tutorial connect -e -aobj=max_product sum free_sum -- ~/TALight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

then the feedback you get should dramatically change since what is required from the bot is different. But you can try out the `sum_mymaxproductbot.py` in the same directory (of this report that you have cloned in local). 

When you succeed teaching a competence (like when you succeed instructing a bot to do something) then you get confirmed to have acquired that competence in the deep. Therefore, the submission of a bot offers a means to assess the competence. The service then offers you an evaluation on your submissions.

# OUTDATED SOLUTIONS

OUTDATED 1: Apart for checking what is going on, you might then prefer to turn off the full report on the interaction between your bot and the program written by the problem maker who designed the service. In this case, just drop the `-e` flag.

OUTDATED 2: To turn off the colors in the feedback (in case your situation does not support for it and our automatic detection mechanism for this limit has failed, then strange strings (called escape sequences in jargon) will clutter the feedback) 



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
