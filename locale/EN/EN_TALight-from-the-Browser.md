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


## What to do once you are on the rtal repl for your preferred programming language?

Click on Code tab to view the README.txt in which you can find all the information that you need to use TALight on replit.
In particular, open the shell and ask for the TALight services from its command line. To do so, issue the rtal executable we placed there. The rtal command takes in a set of arguments that can be extended by the problem maker. You have to find out yourself the arbitrarily rich possibilities made available for each single problem. To give you a first start with this, here are a few examples of commands one could issue to explore what services are offered:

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
