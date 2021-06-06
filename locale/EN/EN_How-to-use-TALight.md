## HOW TO USE TALIGHT

Welcome to the User Guide Area of this Wiki. It assumes you have installed TALight on your machine following the [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation) Section.
This is the main avenue to follow but, if for any reason you do not want or cannot install anything on your machine, then see Section [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser) for possible alternatives.

This User Guide Area comprises tutorials that show you how to interact with TALight problems from a terminal with a shell like `bash`, `zsh`, `sh` or `tcsh`. You can simply copy and paste the examples in these tutorials and you will quickly get into the game. If you have installed everything as suggested then all these examples are guaranteed to work on the `bash` and, with the exception of very few of them, they also work verbatim on the other shells as well. Anyhow, TALight is meant to foster exploration and retyping yourself these commands might speed up your fluency while freely experimenting with variants is key to achieve authonomy. The fact that the commands should work as written is only for the benefit of a solid reference and gets convenient when the arguments of a command get many or have long names.

A **Problem Solver (usually a student)** is a person who wants to get into a problem or subject, to carry an active investigation, and to acquire a competence and insight. Could be a student, a trainee, an emplyee or a researcher. This tutorial is meant both for problem solvers and for problem makers. A **Problem Maker (usually a teacher, or a senior student)** is a person who wants to transmit a lively competence and has decided to do so by designing a problem, or a toy, or a challenge comprising services with which the problem solver can interact and explore.

Whether you are a Problem Solver or a Problem Maker, the tutorials in this User Guide Area are meant to be read in their order. Before aiming at the [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial) one should first have all competences needed by a problem solver. One can get these very quickly going through:

  1. [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server)
    This interaction modality requires at least a partial installation of TALight (and a running server in the internet where you can send your requests). 
  2. [The Problem Solver Tutorial 2 - local server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-local-server)
    This interaction modality requires a full installation of TALight. 

Both tutorials offer concrete examples of problems that can be rendered in TALight but also illustrate how the problem solvers are expected to approach them by appealing to the services made available by the problem maker. Understanding the general protocol and possibilities of these interactions is clearly a fundamental prerequisite for any problem maker.

Go to the [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial) only after having experimented yourself both of these modalities to access the services of a problem. Also this last tutorial requires a full installation of TALight.

The three tutorials introduce three different modalities to access or deploy the services of problems. In particular, the first tutorial introduces a modality of access that does not require to have direct nor full access to the files comprising a problem. However, you might prefer to also see what is on the other side of the wall in order to get a deeper comprehension. The good news here is that after [downloading this repo](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation) you already have on your machine a whole set of working test problems to experiment with, and all our tutorias revolve on them. The same problem will be seen more than once from the different perspectives and you will always have a direct full access, beyond the one illustrated with the intended modality. 

A first thing to understand is the way the server and the client interact. This can be confusing at first but if you follow the tutorials in their order then every mistery will be gradually dispelled. Though the `rtald` command might not be strictly necessary (at least in principle) to the problem solver in most settings (i.e., in the modality exposed in the Tutorial&nbsp;1), here you will also have the possibility to inspect every file and source code, or to launch both the server and the client and let them interact in order to experiment and find out more. This is the second modality, which is covered in Tutorial&nbsp;2 where you will learn how to activate the server `rtald`.

The server `rtald` is a daemon and you need to activate it first, then you can issue many requests to it through the client `rtal`. The server offers two main modalities of activation:

1. `rtald` activated to serve requests concerning problems sitting on your local machine and coming from the local client. This modality is introduced in [The Problem Solver Tutorial 2 - local server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-local-server).

2. `rtald` activated by a problem maker or provider/dispatcher to serve requests concerning problems sitting on your local machine and coming from clients on other machines but reaching it through the internet. In this case your `rtald` daemon will need the bind address and the port from where to listen from the outside world and on which to establish connection with other `rtald` daemons. This modality is introduced in [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial).


Note: TALight assumes that the `rtal` client is invoked from a POSIX-like shell so that the communication with the `rtald` server happens through standard POSIX streams. We are also developing solutions to access TALight services directly from your browser, but they currently are in their infancy and the CLI interaction is here to stay: it will remain at the basis of the TALight architecture and a valuable competence to have also in the future.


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
