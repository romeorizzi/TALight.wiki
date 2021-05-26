TALight has a client/server architecture. There are more options on how you can access TALight problems and services:

1. **to have full access** clone this repo and operate a full installation of TALight on your machine. In particular, install both `rtal` (the TALight client) and `rtald` (the TALight server daemon). This is the main option and the suggested route to follow. Also, this is the only viable alternative for problem makers in action. However, if your intention right now is only to explore what TALight problems look like, then you can proceed without any installation, provided you have a device connected to the internet (see Option&nbsp;3). Be aware that your experience will degrade the more you will rely on the involvement of external servers.   

2. **to access from your local machine the services of some TALight problems in the internet** download a client `rtal` binary suitable for your machine and install it by properly defining a few environment variables. Then use your `rtal` command to access services of TALight problems openly deployed in the cloud (like, e.g., the problems in our tutorials). Your requests will be served by an `rtald` daemon server running on a remote server rather than on your own local machine. Indeed, if you are not a problem maker AND do not want to deploy yourself some TALight problems then `rtald` is not strictly needed, virtually. However, there is no real cost in installing it together with `rtal` whereas having it installed is useful also to the problem solver that might be interested in more control in debugging his solutions in local, or in working on a problem even when disconnected from the internet. Similarly, also git is not strictly required but git is anyhow nice to have since it is a great free utility that opens an universe of possibilities and fosters collaborations even beyond TALight projects. However, if you really prefer not to have git at your side, then you can consider downoading this repo rather than cloning it (or you can even limit yurself at consulting its files at the GitHub site when/if needed).

3. **avoid any installation** and rather connect to a cloud service to operate a remote TALight client `rtal` which will access the services of TALight problems openly deployed in the cloud as above. In principle, this can be done even from a cell phone, but at that point the user experience will be largely compromised.

4. **use a JavaScript TALight client running in your browser** to access the services of some TALight problems deployed in the internet. You will anyhow need to clone/download this repo, do some set up, and possibly clone/download the repos for some of the specifica problems you want to solve since these might offer additional client side problem-specific tools or materials. We are working on it but have no estimate on when this further solution might be ready in beta. This solution might be suitable expecially for TALight problems not requiring computer programming competences. This means that on this line higher goals are on the table and it will be difficult to propose the right balance.  

**Note:** if you set up your machine for Option&nbsp;i then that will work also for Option&nbsp;(i+1). The first two options call for a **full-installation** and for a **partial-installation**, respectively. This Installation Area of the Wiki is meant to offer you step by step instructions to conduct the full-installation or a partial-installation. Through Option&nbsp;3 you may also use TALight or at least give it a try without installing anything on your machine. 

**To summarize:**
In deciding how to set up your machine, Option&nbsp;1 is virtually the best one. If you can conduct a full installation on your machine then we advise you to do it: this will unlock every possible use from the very start and give you more control. Note that a full installation is crucially needed when you operate as a problem maker but also offers more possibilities and freedom to the problem solvers. Free and wider exploration makes for more awareness and authonomy in problem solvers. If you follow every step of our installation instructions you will end up with a full installation.
Option&nbsp;2 is the one we should always take as reference for the problem solver when making up our problems. To yield this installation you just take some or all of the available shortcuts in the full installation (essentially, you can avoid the installation of `rtald` and `rtalc`, and, as long as you have a `bash` or `zsh` shell, then you can avoid to install `git`).
Option&nbsp;3 is explored in Section [TALight from Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-Browser). With Option&nbsp;3 no installation is needed and you can exit this Installation Area of the Wiki right now. 
Option&nbsp;4 is not an available choice at present but is has the potential to make Option&nbsp;2 obsolete in the future. (Not Option&nbsp;1 however.) 

## step by step instructions for installing TALight on your PC (Option&nbsp;1)

Though the general things and tools that are needed are the same for every Operating System, still the specific commands and tools, or the best way to perform a certain action unfortunately vary.
For the step by step tutorial on the Installation choose between: 

* [Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
* [Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)

On Unix based systems the installation is likely to go smoother and, if you have free choice regarding your operating systems, then our order of preference would be: Linux, Mac, Windows. 

### Why a full installation is the main option and always good to have

The reasons we push for a full installation relate also to a few basic assumptions behind the TALight design.
Playing with the problems in local will give you more freedom and control and enrich your opportunities for a wide and interconnected learning experience. Even more so if you launch the TALight server on your machine, which allows you to modify the problems cloned in local to adapt them to your needs, or make/explore your own problems and variants. Even if you do not modify the problems and leave them untouched, still the habit to launch an `rtald` daemon dispatching the problem services for the problems sitting in local on your machine and addressing it rather than an opaque `rtald` daemon serving the cloud will give you full control and understanding on the dialogue that occurs between the solutions of the problem solver and the service servers written by the problem maker.
All this, besides possibly springing you to become a proficient problem solver, will also make it natural for you to digievolve to the next level up and experiment yourself as a problem maker.


***

### Directions:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Home](https://github.com/romeorizzi/TALight/wiki/EN_Home)
* [What is TALight - General Introduction](https://github.com/romeorizzi/TALight/wiki/EN_TALight-General-Introduction)
* [TALight from Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-Browser)
* [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)
  * [Installation on Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
  * [Installation on Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)
* [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight)
  * [The Problem Solver Tutorial 1 - with web server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-with-web-server)
  * [The Problem Solver Tutorial 2 - with local server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-with-local-server)
  * [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)
