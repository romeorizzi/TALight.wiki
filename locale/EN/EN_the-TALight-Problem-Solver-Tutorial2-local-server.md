#### User Guide Area
### Problem Solver TUTORIAL 2
# HOW TO USE TALIGHT WITH BOTH THE CLIENT AND THE SERVER RUNNING IN LOCAL

Whether you are a **Problem Solver (usually a student)** or a **Problem Maker (usually a teacher, or a senior student)**, a general truth and assumption in `TALight` is that [working first in local](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation), whenever possible, is the best way to experiment, learn and develop. You go out in the wide when ready. Active learning is better organized as a multistage process.


This second tutorial on how to use TALight assumes that you have a full installation of TALight on your machine. If you only have the partial installation then you can already use TALight as a problem solver as shown in [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server). This second tutorial gives you the possibility to play with a problem that is not deployed by a web server to which you have access, or to work on it even when you are disconnected, but it also allows you to get a more direct interaction with the problem services, which allows for more freedom and control. This more advanced modality can be helpful for problem makers and it is necessary for problem makers though they should strive to design and implement their problems so that they are accessible even with only the `rtal` client.

Actually, also the `rtal` component is not stricty necessary to problem solvers. If for any reason you do not want or cannot install anything on your machine then the [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser) Section of this Wiki shows how you can make use of TALight problems as a problem solver, as long as they are openly hosted in the web and properly made.

In this second tutorial you learn how to activate the `rtald` server on your local machine so that it will serve your requests for TALight problems sitting on your local machine. It will also show how to send these requests from your local `rtal` client. Since this will differ only in a small detail from what shown in the first tutorial, this will be covered quite shortly. We will rather concentrate on exploring the new possibilities and provide you general advice.

**Note: in order to use this more advanced modality of access to the problem services, you need to have the problem sitting in local in its entirety. Problem makers are of course free not to expose their problems in their entirety, which they can prefer for various reasons.
In any case, all the problems of this tutorial are fully public and, actually, you already have them downloaded in their entirety on your machine with this repo.**

Working in local prompts you to action, makes for a more concrete understanding, and fosters your experimental attitudes and skills which is one of the goals of `TALight`. The best time to connect to the internet comes only when you want to work on problems that (in full or in part) are not openly published (competitions, exams, didactic reasons, privacy reasons, copyright reasons, ...), or, if you are a problem maker, at the time of deployment.

#### Make sure your default `python` is `python3`

TALight is language agnostic. In particular, the problem solver can code his solutions and bots in the language he prefers.
Also the problem maker can freely choose the language he prefers to work with and implement his problems into, but, whenever he will use `python`, that will actually be `python3` since this is the current standard for `python`, with `python2` that is gradually becoming obsolete and getting abandoned.  


, at least at present, python is the most convenient language for coding the service servers for the following reasons:

1. python is an high level language very suitable for fast prototyping. As such, it gives high proficiency while its main drawbacks do not seem to have any serious impact at least as for now;

2. all problems we have developed for this tutorial had their first implementation in python, and this is also true for the libraries we have developed and organized, which might be of use from other problems. When developing a new problem one tends to borrow code and structure from those already available. 

When through the `rtal` client you ask the `rtal` server to run a problem service, all three sitting on your machine, and this service is a program that whas written in `python3`, then it is essential that `python3` is the current version of `python` also on your machine.

To verify that `python3` is the default python on yout local machine issue:
```bash
python --version
```
In case it is not, then it is time (and needed by the TALight problems written in python, if you want to have local access to them) that you make `python3` the default. 

If you are on Ubuntu, this can be achieved with:

```bash
sudo apt install python-is-python3 
```

## Starting the TALight daemon

To operate with problems you have on your local machine, you first activate the TALight daemon `rtald` on your machine so that it will later serve the `rtal` client requests coming from your machine. When starting the daemon, it is a good idea to first turn on logging, by setting the environment variable RUST_LOG=info.

#### How to correctly set the environment variable `RUST_LOG=info`

Insert the following command in the terminal from where you intend to launch the daemon `rtald` and monitor its interactions and working: 
```bash
export RUST_LOG=info
```

The sorted list of possible options here is: info, debug, trace. 

You can check that the environment variable is set with:  
```bash
echo $RUST_LOG
```
If it is correctly set then you get the string "info" in the following line, otherwise you get an empty line if the variable is not set. 

The simplest and most effective way to unset all environment variables set up for the current terminal after its instantiation? Just close the terminal and open another one. But usually there will be no need for a refresh.

The above commands work on any standard shell like `bash`, `zsh`, `sh` or `tcsh`). They work also on Windows since we assume you operate from the Git Bash terminal you have installed together with `git` (see the installation section of this Wiki).

#### The directory containing the TALight problems

When you activate the `rtald` daemon you must specify the directory containing the `TALight` problems it should serve to the client's calls. It is assumed that this directory is located on your local file system and each problem is a direct subdirectory of it.
In the case of the problems comprising this tutorial they are placed in the `~/TALight/example_problems/tutorial` directory. Therefore, if you want to experiment with these (which is the plan of this tutorial) you activate the `TALight` daemon with the following command from a terminal where the `RUST_LOG` environment variable has been set as above:

```bash
rtald -d ~/TALight/example_problems/tutorial
```

If the variable `RUST_LOG` was unset, you can still set it now, and specifically for this execution of `rtald`:

```bash
RUST_LOG=info rtald -d ~/TALight/example_problems/tutorial
```
This second variant works only for the `bash` but has the advantage that when you stop the daemon (to stop the running daemon you should press `Ctrl-d` in the terminal panel where you launched it. This is also the panel it sends its feedback messages when you require services with the `rtal` client, issuing commands from another panel) then the environment variables for that shell are precisely as before you launched the daemond. This variant will not work for the `zsh` you are given by default if you are on Mac. (You can however launch another shell, like the `bash`, from the `zsh`. Just enter the command `bash` and, after this, the `bash` is operating on that terminal. At this point the second option is available also for you, on that terminal.)

The `rtald` daemon is now active and ready to serve requests concerning the problems present in the directory `~/TALight/example_problems/tutorial`.
The terminal where you issued its activation will now be the place where the server `rtald` updates you about the requests of service it receives and what is going on with them. If `RUST_LOG` was not set, then you will only get the error messages of the problem service server (the one called when you issued a request through the `rtal` client), if it crashes or malfunctions, but if the environment variable was set you will receive further useful feedback that can help you out in debugging, expecially if you are a problem maker. 

The help page of the `rtald` command lists its optional parameters that allow you to expose the service in the wide rather than just in local.
Still, when creating and experimenting, you will launch `rtald` as above and operate with no need for an internet connection. Only at deploy time (and if the intended use asks for it) you will expose services for your problems to requests coming from the outside.
One way to stop the daemon is to `Ctrl-C` when the focus is on this terminal.

#### How to move with terminal
Anyhow, now that the `rtald` daemon is active and ready to serve our requests for a collection of problems, we are going to access the services available for these problems through the `rtal` client.  
 
Since the previous terminal is now the downstream channel of the daemon you have activated, in order to enjoy and explore the services it gives you access to, you need to open another terminal. Better yet, rather than opening another terminal, I actually suggest you to vertically split the terminal into two, let the left panel to the visualization of this logging, and issue the `rtal` client commands in the right panel so that you will keep constantly aware of the interactions between the two (expecially useful for the problem maker).

If you do not know how to split a terminal in resizable panels then we redirect you back to the installation instructions where a whole step of that tutorial was dedicated to this issue (the last step with ConEmu in the case of Windows, and the very first step if you are on a Unix-based system).


## Use

First, to list the problems available, and thus check that both the client and the server are working, try the following command:
```bash
rtal list
```
In the list of available problems at least the example problem `sum` should appear.

If you want to know more about the `list` subcommand of `rtal` you can, as for any other subcommand, try

```bash
rtal list --help
```

<details><summary><b>How to customize your prompt</b></summary>
The point is and should remain: we want to customize the prompt with the aim to make it more useful, not to make it fancier (and impress our girlfriends, right boys?).   

Currently, the best way to get a great prompt is to install the [starship prompt util](https://starship.rs/). It is highly robust and lightspeed (written in Rust) which is surprising considered the high amount of information it manages to convey to you.  

The starship prompt is [highly costumizable](https://starship.rs/config/#prompt). When you do this, it is convenient to also install some Nerd fonts like the Fira Code Nerd Fonts. On Ubuntu this can be done with:

<code>
sudo apt-get install -y fonts-firacode
</code>

The configuration of `starship` is writtn in a `.toml` file usually named `starship.toml`) and placed in the ~/.config folder. 
In the `starship` folder of this repo we offer two possible versions for this file that could be convenient to assume when collaborating on TALight problems (uniform environments facilitate cross assistance).
Use the file `starship-no-nerd-fonts.toml` if you have installed some Nerd Fonts, or `starship-no-nerd-fonts.toml` otherwise.

The old way to customize the prompt appearence was to work on the `PROMPT` environment variable (some instructions are given below but we suggest using `starship` instead). 

A minimal useful prompt should show the path and time (and do not forget the environment you are operating into when you activate environments). We suggest you to perform this customization now. Follow [these instructions](https://starship.rs/config/#prompt) on how to do it via starship.

<details><summary><b>The old way (before starship)</b></summary>

 We need to open and modify the file `./bashrc` hence we use the command:   
 <code>
 vi ./baschrc
 </code>
 
 Will appear a file like this:  
 
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/bashrc.png)  
 
 so we press i and add the line:   
 ```export PS1=" your_customization $"``` 
 where your_customization is a combination, as you prefer, of :   

*   `\ d` date
*   `\ t` time
*   `\ h` host name
*   `\ #` number of commad
*   `\ u` username
*   `\ W `current directory
*   `\ w` directory and complete path
 
after your choice and the addition of the line press and digit:  

 1. `esc`  
 2. `:w` and enter: this allows us to save what we wrote   
 3. `:q` and enter: that allows us to exit  
 to show the new prompt we use source `~/.bashrc`
   
 
 Some examples:
 
 * <code>export PS1="\d \h \u@\W $"</code>the prompt dispalys date, host ,username and the current directory in this way:   
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/example1.png)
 *   <code>export PS1="\t\u@\w $"</code> the prompt dispalys time, username and complete path in this way:  
   ![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/example2.png)

</details>
</details>

## Exploring the services available for a problem

To explore the services available for the example problem `sum` try issuing
```bash
rtal list sum -v
```
For this first `rtal` problem-set specific request, and for all the others that will follow, be told that if you want to address them to another server made available online (and serving the same problems) you simply need to use the `-s` option that is mentioned when you run `rtal --help`.

Either way, you should get something like
```bash
- sum
  * sum
    # lang [it] ^(en|it)$
    # num_questions [10] ^([1-9]|[1-2][0-9]|30)$
    # numbers [twodigits] ^(onedigit|twodigits|big)$
    # obj [any] ^(any|max_product)$
  * sum_and_difference
    # lang [it] ^(en|it)$
    # num_questions [10] ^([1-9]|[1-2][0-9]|30)$
    # numbers [onedigit] ^(onedigit|twodigits|big)$
  * sum_and_product
    # lang [it] ^(en|it)$
    # num_questions [10] ^([1-9]|[1-2][0-9]|30)$
    # numbers [onedigit] ^(onedigit|twodigits|big)$
```

From this you understand that three services (`sum`, `sum_and_difference`, and `sum_and_product`) are up for this problem on your local machine. All three services will conduct a dialogue where you (or a bot you designed to act in your place) will be asked 10 questions (all instances of a problem defined by the service). Indeed, 10 is the default value for the parameter `num_questions`. You can specify a different value for this parameter (in the next example it is set to 13) but it can take only integers in the interval $[1,30]$ as specified by the regexp `^([1-9]|[1-2][0-9]|30)$` reported above.
To know how to interpret (if a problem solver) or write (if a problem maker) these regexps, we refer you to [regexp syntax](https://docs.rs/regex/1.4.3/regex/#syntax).
You can also change the default values of the parameters by editing the `meta.yaml` file in the directory of the problem. For example, try changing the default value for the `lang` parameter as specifyied in the `meta.yaml` file.
Not all parameters that `rtal` sends to the daemon to adapt the behavior of the services are specified in the `meta.yaml`.
For example, for all problems you can ask that the feedback is sent to you in black and white even when `rtal` detects that your `tty` supports the use of the colors. You can enforce the suppressing of the colors in any case with the `-no-color` flag (`-n` is its short form). You get to know about these service-agnostic flags and parameters by issuing `rtal connect --help`.

Combining the problem specific information you got above by issuing `rtal list sum -v` with the TALight core instructions you get with `rtal connect --help` you could decide to try one of the following services:

```bash
rtal connect sum free_sum
```

```bash
rtal connect -a num_questions=13 -a numbers=big sum sum_and_product
```

Connecting to the services in this direct way you will enjoy a direct interaction with the server through the terminal. This can help you to find out about the service and the protocol of the interaction.
Actively experiment also with the arguments of the service, they are thought to help you and sometimes they are also meant to offer an excalation on a problem that starts simple to better approach your curiosity and open mindness. For example:

```bash
rtal connect -a numbers=big sum free_sum
```

or

```bash
rtal connect -a obj=max_product sum free_sum
```

After you have got what competence the problem is trying to address, and the protocol for your interaction with it, you can then go for making a bot exhibiting that competence on your behalf.

The plug in of the bot follows this simple template/mechanism:

```bash
rtal connect <problem> <service> -- <my_executable_bot>
```

where the bot containing your solution is assumed to ultimately be an executable command on your machine. It is also assumed that your bot exchanges with the outside world through the stdin and stdout (and stderr if you want to debug it) streams.
(The standard but not required assumption is that it is also located on your machine and that you have forged it yourself.)

For example, if you have written your bot in python (or pick up one already done bots from this repo, under the `bots` folder for the problem of your interest), then a working plug in could be the following:


```bash
rtal connect -e sum free_sum -- python free_sum_mysimplebot.py
```

Actually, if you are on Linux/Max and the python script `free_sum_mysimplebot.py` is given excution permission, as it is the case in the repo you have cloned (again, better cloning than downloading, but you can also assign these permissions with the `chmod` command of the shell), then you could more simply write:

```bash
rtal connect -e sum free_sum -- free_sum_mysimplebot.py
```

The `-e` flag at the beginning is there because right now you want to assist to the interaction occurring between your bot and the service server. Try omitting it for the service call to proceed silent.

And try out a few other interactions, like the ones triggered by one of the following problem service invocations: 

```bash
rtal connect -e -a numbers=big sum free_sum -- python free_sum_mysimplebot.py
```

```bash
rtal connect -a obj=max_product sum free_sum -- python free_sum_mymaxproductbot.py
```

```bash
rtal connect -a numbers=big -a obj=max_product sum free_sum -- python free_sum_mymaxproductbot.py
```

In all these examples the bot had been written in python, but it could be just a binary with permission to be executed on your local system. For example:

```bash
rtal connect -e sum free_sum -- free_sum_mysimplebot
```

Where the excutable binary `free_sum_mysimplebot` could have been obtained by compilation of a source code written in any programming language of your choice like for example C, c++, Rust, or Java.

## Other commands to prove the available functionalities
If you would like discover other commands go to [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight).


## OLD STUFF (forse contine ancora cose da integrare)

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
  