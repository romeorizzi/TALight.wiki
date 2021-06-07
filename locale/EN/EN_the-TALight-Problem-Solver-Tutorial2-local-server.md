#### User Guide Area - Problem Solver TUTORIAL 2:
# HOW TO USE TALIGHT WITH BOTH THE CLIENT AND THE SERVER RUNNING IN LOCAL

This second tutorial on how to use TALight assumes that you have a full installation of TALight on your machine. If you only have the partial installation then you can already access as a problem solver the services for those TALight problems that are openly deployed in the internet. This can be done as shown in [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server) or, if for any reason you do not want or cannot install anything on your machine, then you can adopt the solutions proposed in the [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser) Section of this Wiki.

This second tutorial gives you the possibility to play with a problem that is not deployed by a web server to which you have access, or to work on it even when you are disconnected, but it also allows you to get a more direct interaction with the problem services, which allows for more freedom and control. This more advanced modality is necessary and the standard one for the problem maker, but it can also be helpful to the problem solver and, depending on various factors, it can actually be the most advisable to him as well.

<details><summary>from the problem solver perspective</summary>

First thing to say, the choice between launching a local `rtal` server or resorting to one available in the internet might not always be with you, either way:

 - you can not serve yourself the problems from your local machine when you cannot get a full installation of TALight on your device or when you do not have access to the source codes of the services comprising one specific problem or problem collection. In fact, the problem maker can decide to make available his problems only through their services as deployed from an internet server. The reasons and general advice on these choices are discussed in [the Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial). Competitions, exams, didactic organization or style, intended audience, privacy, copyrights, ... all these considerations might factor in and offer good reasons not to openly publish (in full or in part) a set of problems.

 - you can not access the services for a problem from the internet when you have no internet connection but also when no server has been set up for their deployment from the internet, or when its services are restricted and you do not have the credentials, or when this server is down or falls behind a firewall.

All problems in the tutorial collection are available in full in the `TALight/example_problems/tutorial/` directory of this repo. As such, you already have them in your local file system. Each problem is located in a different subdirectory which not only contains all the sources for the services but also tries to offer all the auxiliary material that might be convenient. Therefore, you will always have the possibility to experiment with these problems as served from your `rtald` daemond running in local, as explained in this second tutorial. This guarantees that you can follow this tutorial step by step meanwhile experimenting yourself with variations. We suggest you to embrace this free exploration appraoch.

We also offer access to the services of the problems in the tutorial collection from a public and unrestricted internet server exposed at the URL `wss://talight.tk/tutorial`. This will allow you to experiment and interact with TALight problems even when you cannot install anything on your device, as long as it offers you a browser and an internet connection. Unfortunately, we can not guarantee that our server will always be up and running.

Assuming you have the choice, what is best for you is for you to find out. We suggest you to make use of the problems in the tutorial collection also to realize the differences. As a general rule, you should embrace the approach discussed in this second tutorial whenever it is an available option for you. This availability might also be tampered for the less experienced users of computers, which might feel intimidated by the CLI. Whether you are a problem solver or a problem maker, a general truth and assumption in `TALight` is that working first in local is the best way to experiment, learn and develop. For problem solvers, active learning is better organized as a multistage process. Moreover, working in local prompts you to action, makes for a more concrete understanding, and fosters your experimental attitudes and skills which is one of the goals of `TALight`.

</details>

<details><summary>from the problem maker perspective</summary>

First, you are supposed to read also the expansible boxes specifically addressed to the problem solver, like the one above.

A problem maker will try accessing services deployed from the internet only for final or occasional testing, and also to better get the perspective of the problem solvers.
In fact, developing and experimenting is more convenient in local where any behaviour can be more directly observed and addressed.

Still you should keep a double perspective in your mind.

On one side there is no doubt that you will rest on your `rtald` server running in local to assist you in the development and testing phase. 
You will activate `rtald` for a service to the cloud from a server of yours only at the time and for the sake of deployment in the wide AND only if you have the availability of such a server. Indeed, whether you opt for such a deployment of your problems from the internet or not, you will always have the main option to make the sources of your problems available (in full or in part) to a restricted audience or to anyone. The suggested way is to use a `git` repo. This will give more value to your problems and open possibilities for fruitful collaborations. Using both modalities could easily be the best option. 

On the other side, while it might be good and didactically rewarding to allow and promote students for a more mature and independent use of TALight problems, still you should pay attention to design things in such a way that your problems might be used also by students that for some reason or another can only access them as deployed from an internet service. This can enlarge significantly the potential audience for your problems and allow for a far more appealing and inclusive access to them through graphical interfaces. Depending also on the intended audience, there is much space for you to move in this direction while anyhow remaining in charge not to exchange cool comfort for change. And while we advise you to look at your intended audience first, there is also a value in designing problems which might gather a wider interest.   

</details>


In this second tutorial you learn how to activate the `rtald` server on your local machine so that it will serve your requests for TALight problems sitting on your local machine. How to send these requests from your local `rtal` client to get them served by the server will differ only in a small detail from what seen in the first tutorial, hence this will be covered quite shortly to avoid undue redundancies. Rather, we will later concentrate on exploring the new possibilities and provide you general advice.

## Three prerequisites

1. a `bash` CLI and both `rtal` and `rtald` installed on your machine

2. the problems you intend to experiment with should be present in your local file system. These problem folders should include the source codes of the service servers prepared by the problem maker that implemented these problems. All the problems of this tutorial are fully public and, actually, you already have them cloned in their entirety on your machine with this repo.

3. make sure your default `python` is `python3`

#### Why this last requirement concerning `python`

TALight is language agnostic. In particular, the problem solver can code his solutions and bots in the language he prefers.
Also the problem maker can freely choose the language he prefers to work with and implement his problems into, but, whenever he will use `python`, that will actually be `python3` since this is the current standard for `python`, with `python2` that is gradually becoming obsolete and getting abandoned.  


At present, python might be the most convenient language for coding the service servers. The reasons for this are the following:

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

#### How to move within the terminal

Anyhow, now that the `rtald` daemon is active and ready to serve our requests for a collection of problems, we are going to access the services available for these problems through the `rtal` client.  
 
Since the previous terminal is now the downstream channel of the daemon you have activated, in order to enjoy and explore the services it gives you access to, you need to open another terminal. Better yet, rather than opening another terminal, I actually suggest you to vertically split the terminal into two, let the left panel to the visualization of this logging, and issue the `rtal` client commands in the right panel so that you will keep constantly aware of the interactions between the two (expecially useful for the problem maker).

If you do not know how to split a terminal in resizable panels then we redirect you back to the installation instructions where a whole step of that tutorial was dedicated to this issue (the last step with ConEmu in the case of Windows, and the very first step if you are on a Unix-based system).


## Use - requesting the services with the `rtal` client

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
  