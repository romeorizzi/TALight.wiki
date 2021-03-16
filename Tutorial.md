This section gives general instructions on how the problems sitting in a public collection, and their services, can be actually accessed.

**As such, this first stage of our tutorial should be read by**

1. problem solvers still new to TALight but now enrolled in a course based on TALight problems, or interested into a didactic path developed under TALight they can get from the cloud.
2. all those new to TALight, included those who want to act as problem makers or take part in the project as problem makers or as TALight platform developers or ecosystem designers.

TALight intends to promote autonomous exploration. We wish these explorations might lead you to find out, discover, experiment and develop resources within you, in your machine, in the cloud, in your fellows, and in the community. But, to be more concrete rather than sound too visionary or idealistic, we exhibit now the intended use of the few basic commands which allow you to access the services of a problem and all other problem contents made available by the problem maker and the cloud hosting service.

Knowing how to properly access a problem served from the cloud is at the basis to advance to deal with problems cloned in local on your machine. Playing with the problems in local will give you more freedom and control and enrich your opportunities for a wide and interconnected learning experience. Working on the problems cloned in local allows you to modify and adapt the problems themself to your needs and curiosities. Even if you do not modify the problems and leave them untouched, still the habit to launch an `rtald` daemon dispatching the problem services for the problems sitting in local on your machine and addressing it rather than an opaque `rtald` daemon serving the cloud will give you full control and understanding on the dialogue that occurs between the solutions of the problem solver and the service servers written by the problem maker. All this, besides possibly springing you to become a proficient problem solver, will also make it natural for you to digievolve to the next level up and experiment yourself as a problem maker.

***

The whole problem collection of this multistage tutorial is hosted in the cloud at the web service server `wss://talight.tk/tutorial` that publicly exposes all services of its problems. To have a natural start with TALight, we suggest you to first explore the problems of this collection as deployed by this server. In this stage of the tutorial we illustrate the basic tools through which you can conduct this sort of exploration.

## The two things you need before starting this first exploration as a problem solver and how to get them

In order to ask for the services of a TALight server you need the two things listed here below. If you do not have them you can get them has explained and this is most advisable because you will get a better experience.

### Thing 1: 

You need to have a terminal or a terminal emulator (with a shell like bash or zsh). If you are on Linux or Mac you already have it.

* **What if you are on Windows ?** 
  Be warned that neither cmd nor Powershell do for it. Also for the rest of this tutorial, be told that when we say "terminal" we do actually mean **terminal** (or **terminal emulator**) and not just a surrogate of it. It should offer you a shell like `bash` or `zsh`. However, if you have installed git on your machine, and have been wise enough to opt for the installation that also includes a bash terminal than you already have it. Otherwise, you can get it as follows.

  Install git (and be wise enough to opt for the installation that also includes a bash terminal).

  This is an highly recommendable approach since `git` is good to have and, actually, it is quite likely you will need it anyhow, very soon.

  * **How to install git**
    Whatever is your platform (Linux, Mac, Windows, ...) the [Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) of the [Git Community](https://git-scm.com/community) will give you the best updated instructions on how to install this game changer on your machine. If your are a Windows user, we limit ourselves to remark their suggestion to get the command line version of git as well as the GUI ("We’ll learn more about those things a little later, but suffice it to say they’re things you want.").

### Thing 2

he second and last thing you need is the TALight command `rtal` executable binary specific to your platform (either Linux, or Mac, or Windows).

You have two options on how to get it:

1. **Option 1 [generally recommended]:**
   If you already know you will next advance to later stages of this tutorial, then, after installing git on your local machine and cloning this repo (explained in later stages of this tutorial), build your own binaries to get all of the TALight utilities in one shot. How to [get Rust and build the binaries](https://github.com/romeorizzi/TAlight#obtain-the-binaries) is explained in the file `rtal/README.md` of this repo.
2. **Option 2**
   Download the already compiled binary made available for your platform and set them in.

[How to download the binary and place and test it properly]()

***

## TALight commands

We assume that, in one way or the other, you now have the terminal and an `rtal` executable properly placed and working as explained above. From here, try out the following actions.

To see the list of problems currently available on our tutorial collection server:

```
rtal -s wss://talight.tk/tutorial list
```

(Of course, you should write `rtal.exe` instead of `rtal` if on Windows.)

To get general help:

```
rtal -s wss://talight.tk/tutorial help
```

To get more specific help on an `rtal` subcommand:

```
rtal -s wss://talight.tk/tutorial help connect
```

To list the services of a deployed problem, like e.g. problem sum:

```
rtal -s wss://talight.tk/tutorial list sum
```

To verbose out the format for the arguments supported by a problem service:

```
rtal -s wss://talight.tk/tutorial list -v sum
```

Avendo quindi compre che il problema `sum` offre un servizio di `help` quali siano le opzioni disponibili per quel parametro potremmo andare a scoprire informazioni più specifiche riguardo ai servizi del problema con:

```
./rtal -s wss://talight.tk/tutorial connect sum -a page=sum_and_difference help
```

To request a service:

```
rtal -s wss://talight.tk/tutorial connect sum free_sum
```

To request a service specifying a non-default value for a parameter:

```
rtal -s wss://talight.tk/tutorial connect -a obj=max_product sum free_sum
```

To turn off the colors in the feedback (in case your situation does not support for it and our automatic detection mechanism for this limit has failed, then strange strings (called escape sequences in jargon) will clutter the feedback):

```
rtal -s wss://talight.tk/tutorial connect -n -aobj=max_product sum free_sum
```

To connect a bot of yours to play on your behalf:

```
rtal -s wss://talight.tk/tutorial connect -e -aobj=max_product sum free_sum -- ~/TAlight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

**If you are on Windows than you should write:**

```
rtal -s wss://talight.tk/tutorial connect -e -aobj=max_product sum free_sum -- python ~/TAlight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

**This is because only `.exe` files can be executed on Windows, scripts can not (even if their first line is the correct she-bang).**



**Of course, you can also use this second and longer form of the command also on Linux and Mac, but then it must be the case that the version of python set as default in your current environment is the correct one to run the bot.**

Ok, that bot did not behave that well because it was a simple one, but you can try the `sum_mymaxproductbot.py` in the same directory (of this report that you have cloned in local). Or you can assign to `sum_mysimplebot.py` a simpler task:

```
rtal -s wss://talight.tk/tutorial connect -e sum free_sum -- ~/TAlight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

When you succeed teaching a competence (like when you succeed instructing a bot to do something) then you get confirmed to have acquired that competence in the deep. Therefore, the submission of a bot offers a means to assess the competence. We might thus offer you an evaluation on your submissions. Apart for checking what is going on, you might then prefer to turn off the full report on the interaction between your bot and the program written by the problem maker who designed the service. In this case, just drop the `-e` flag:

```
rtal -s wss://talight.tk/tutorial connect sum free_sum -- ~/TAlight/example_problems/tutorial/sum/bots/python/sum_mysimplebot.py 
```

Since problem `sum` offers an `help` service, you can also get immediate directions about the problem by asking to this service, selecting the specific page through the use of arguments:

```
rtal -s wss://talight.tk/tutorial connect sum help -a sum_and_difference
```

With:

```
rtal -s wss://talight.tk/tutorial get sum
```

you invoke the `get` subcommand of the command `rtal` to download the `.tar` file `sum.tar`. This file is the archive of the public folder of problem `sum` on the `wss://talight.tk` server. Once you untar this folder, you find into it the statement of the problem `sum` and all other material relating to the problem (explanations, videos, links, ...) that the problem maker has collected and decided to make public (i.e., accessible to you through this simple mechanism). The folder `public` may be a rich tree of directories, and the whole tree, together with any material that is symlinked from within the tree (even if the material is placed outside) will then end up in the transmitted archive.

* **How to untar an archive into the original folder**Untar with:

  ```
  tar -xvf sum.tar
  ```

  If the archive is zipped (you can understand this since the extension will be either `.tgz` or `.tar.zip` insetad than `.tar`):

  ```
  tar -xvzf sum.tgz
  ```

  On Windows you can also use any utility like 7-Zip or WinZip.

