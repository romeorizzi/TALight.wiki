TALight has a client/server architecture. There are more options on how you can access TALight problems and services:

1. **to have full access** clone this repo and operate a full installation of TALight on your machine. In particular, install both `rtal` (the TALight client) and `rtald` (the TALight server daemon). With this option, you disclose any possibility. Also, this is the only viable alternative for problem makers in action. However, if your intention right now is only to explore what TALight problems look like, then you can proceed without any installation, provided you have a device connected to the internet (see Option&nbsp;3). Be aware however that your experience may degrade the more you will rely on the involvement of external intermediate servers.   

2. **to access from your local machine the services of some TALight problems in the internet** download or build a client `rtal` binary suitable for your machine and install it conveniently by defining a few environment variables. Then use this `rtal` command to access services of TALight problems openly deployed in the cloud (like, e.g., the problems in our tutorials). Your requests will be served by an `rtald` daemon server running on a remote server rather than on your own local machine. Indeed, if you are not a problem maker, nor you intend to deploy yourself some TALight problems over the internet, then `rtald` is not strictly needed. However, there is no real cost in installing it together with `rtal` whereas having it installed and running il local means that you can work on a problem even when disconnected and gives more freedom and control in debugging everything in local. Consider also that the servers we set up for a public access from the internet are not up with continuity (this might not bother you if you can rest on the service from other servers). Similarly, we also recommend you to get `git` installed (and possibly learn the basics on how to us it). Yes, `git` is not strictly required. To avoid git, simply download this repo rather than cloning it (or you can even limit yourself at consulting its files at the GitHub site when/if needed). However, using `git` will simplify and smooth out certain things expecially when you literally follow our step by step instructions. Consider also that `git` is anyhow nice to have since it is a great free utility that opens an universe of possibilities and fosters collaborations even beyond TALight projects. 

3. **avoid any installation** and rather connect to a cloud service to operate a remote TALight client `rtal` which will access the services of TALight problems made avaiable in the cloud. In principle, this can be done even from a cell phone, but at that point the user experience will be largely compromised. On the contrary, on a PC this option already permits solutions that could be already fully adequate for a class. One simple such solution is suggested in Section [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser).

4. **use a JavaScript TALight client running in your browser** to access the services of some TALight problems deployed in internet. <!--- You will anyhow need to clone/download this repo, do some set up, and possibly clone/download the repos for some of the problems you want to solve since these might offer additional client side problem-specific tools or materials. --> We are experimenting possible implementations for this option but have no estimate on when these further solutions might be ready in beta. This approach might be suitable expecially for delivering TALight problems not requiring any computer programming competence. This means that further and higher goals and constraints jeopardize this line of development where it is still difficult to identify and propose reference solutions with the right balance.   

**To summarize:**
Options&nbsp;1 and&nbsp;2, respectively, require a **full-installation** and a **partial-installation** on your local machine. This Installation Area of the Wiki is meant to offer step by step instructions for you to conduct the full-installation or a partial-installation. However, through Option&nbsp;3 you may also use TALight or at least give it a try without installing anything on your machine. Option&nbsp;3 is explored in Section [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser).
Option&nbsp;2 is the one that a wise problem maker should assume from the problem solver. Though problem solvers can also benefit from a full installation, still it is always better if your problem can be accessed under a minimal set of assumptions and requirements. For this reason the partial installation is also called _the problem solver installation_. To end up with this partial installation you just take some or all of the available shortcuts in the full installation. The less shortcuts you take the more tools you will later have at your disposal. (Of course, you will always have with you the option to do a new installation from scratch at a later time).
Option&nbsp;4 is not an available choice at present but it has the potential to become a fully functional substitute for the problem solver installation with extra features. We however like the current CLI interface for the problem solver and believe it will retain its value when enough maturity can be assumed from the problem solver.


## step by step instructions for installing TALight on your PC

First, decide whether to go for a full or partial installation. If you can conduct a full installation on your machine then you should simply go for it: this will unlock every possible use from the very start and give you more control. Note that a full installation is crucially needed when you operate as a problem maker but also offers more possibilities and freedom to the problem solvers. Free and wider exploration makes for more awareness and authonomy in problem solvers.
Consider also that a partial installation will be of no use when our servers are down and you cannot rest on the service from other servers.

If you accomplish every step of our installation instructions then you end up with a full installation. We will point out which steps are optional and, for each of these optional steps, we will also specify whether its omission automatically leads to a partial installation meant only for problem solvers. Avoid these shortcuts when possible.

The general steps and tools that are needed are essentially the same for all operating systems, but the specific commands and tools, or the best way to perform a certain action unfortunately vary.
Therefore, for the step by step tutorial on the Installation choose between: 

* [Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
* [Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)

On Unix based systems the installation is likely to go smoother and, if you have free choice on which operating system to use, then we suggest a Unix based system. You should consider this only as a mild preference, however.

### Further reasons why you should go for a full installation when possible

The reasons we push for a full installation relate also to a few basic assumptions behind the TALight design.
Playing with the problems in local will give you more freedom and control and enrich your opportunities for a wide and interconnected learning experience. Even more so if you launch the TALight server on your machine, which allows you to modify the problems cloned in local to adapt them to your needs, or make/explore your own problems and variants. Even if you do not modify the problems and leave them untouched, still the habit to launch an `rtald` daemon dispatching the problem services for the problems sitting in local on your machine and addressing it rather than an opaque `rtald` daemon serving the cloud will give you full control and understanding on the dialogue that occurs between the solutions of the problem solver and the service servers written by the problem maker.
All this, besides possibly springing you to become a more proficient problem solver, will also make it natural for you to digievolve to the next level up and experiment yourself as a problem maker.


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
