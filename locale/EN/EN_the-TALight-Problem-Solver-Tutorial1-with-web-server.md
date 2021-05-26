## HOW TO USE TALIGHT: PROBLEM SOLVER

**A problem solver is a person who wants to get into a problem or subject, to carry an active investigation, and to acquire competence and insight, usually is a student, a trainee, an emplyee or a researcher. Whether you are a problem solver, or aspire to become a problem maker, then you are at right place!**

In this tutorial we start with examples concerning modality in which `rtald` is activated to serve requests concerning problems sitting on your local machine and coming from the local client, since all main features appear there.

In particular, this is certainly true with the problems of this tutorial that are entirely public and already downloaded with this repo.\
Moreover, working in local prompts you to action, makes for a more concrete understanding, and fosters your experimental attitudes and skills which is one of the goals of `TALight`.

As a **Problem Solver**, the time to connect to the internet comes only when you want to work on problems that (in full or in part) are not openly published (competitions, exams, didactic reasons, privacy reasons, copyright reasons, ...) or to multiplayer problems or games.

## Make sure your default python is python3

TALight is language agnostic. For sure, the problem solver can code his solutions and bots in the language he prefers.
Also the problem maker can freely choose the language he prefers to work on but, at least at present, python is the most convenient one for the following reasons:

1. python is an high level language very suitable for fast prototyping. As such, it gives high proficiency while its limitaions do not seem to introduce serious drawbacks nor bottlenecks as for now;

2. all problems we have developed had their first implementation in python, and also the libraries we have organized, which might be of use from other problems. When developing a new problem one tends to borrow code and structure from those already available. 

Now, the problem solver may find it convenient to launch his own server and execute the problem maker python3 code in local rather than asking for those services from a servr in the web.
This is the reason why it is rquired that the local python is at the right version. 

First of all, verify that on yout local machine you use python3 as the default python.

Use
```bash
python --version
```
to make sure that python3 is the defaut python on your machine. 
If not, then it is time (and needed) that you make python3 the default. 

If you are on Ubuntu, this can be achieved with:

```bash
sudo apt install python-is-python3 
```

## Starting the TALight daemon

To operate with problems you have on your local machine, you first activate the TALight daemon rtald on your machine to serve requests coming from your machine itself. When starting the daemon, it is a good idea to first turn on logging, by setting the environment variable RUST_LOG=info.

#### How to correctly set the environment variable `RUST_LOG=info`
We first show you a way to do it that works on the standard shells of Linux or Mac (`bash`, `sh` or `zsh`). It therefore works also on Windows since we assume you operate from the terminal you have installed together with `git`. It can also work on every terminal that allows you to switch to a bash shell by means of a `bash` command invocation.\
If you have read the [installation guide](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation) then you know what we are saying.

Insert the following command in the terminal from where you intend to launch the daemon `rtald` and monitor its interactions and working: 
```bash
export RUST_LOG=info
```

The sorted list of possible options here is: info, debug, trace. 

You can check that the environment variable is set with:  
```bash
echo $RUST_LOG
```
If it is correctly set than you get the string "info" in the following line, otherwise you get an empty line if the variable is not set. 

The simplest and most effective way to unset all environment variables set up for the current terminal after its instantiation? Just close the terminal and open another one. But usually there is no need for a refresh.

#### The directory containing the TALight problems
You must always specify to the daemon the directory containing the `TALight` problems it should take care of. It is assumed that this directory is located on your local file system and each problem is a direct subdirectory of it.
In the case of the problems comprising this tutorial they are placed in the `~/TALight/example_problems/tutorial` directory. Therefore, you activate the `TALight` daemon with the following command from a terminal where the `RUST_LOG` environment variable has been set:

```bash
rtald -d ~/TALight/example_problems/tutorial
```

If the variable `RUST_LOG` was unset you can still set it now, and specifically for this execution of `rtald` with:

```bash
RUST_LOG=info rtald -d ~/TALight/example_problems/tutorial
```
This second possibility holds only for the `bash` shell and will not work for the `zsh` you are given by default if you are on Mac. (You can however launch another shell, like the `bash`, from other shells. On the `zsh` of Mac just enter th command `bash` and, after this, the `bash` is operating on that terminal. At this point the second option is available also for you, on that terminal.)

The `rtald` daemon is now active and ready to serve requests concerning the problems present in the directory `~/TALight/example_problems/tutorial`.
The terminal where you issued its activation will now be the place where the server `rtald` updates you about the requests of service it receives and what is going on with them. If `RUST_LOG` was not set, then you will only get the error messages of the problem service server (the one called when you issued a request through the `rtal` client), if it crashes or malfunctions, but if the environment variable was set you will have access to further feedback that can help you out. 

The help page of the `rtald` command lists its optional parameters that allow you to expose the service in the wide rather than just in local.
Still, when creating and experimenting, you will launch `rtald` as above and operate with no need for an internet connection. Only at deploy time (and if the intended use asks for it) you will expose services for your problems to requests coming from the outside.
One way to stop the daemon is to `Ctrl-C` when the focus is on this terminal.

#### How to move with terminal
Anyhow, now that the `rtald` daemon is active and ready to serve our requests for a collection of problems, we are going to access the services available for these problems through the `rtal` client.  
 
Since the previous terminal is now the downstream channel of the daemon you have activated, in order to enjoy and explore the services it gives you access to, you need to open another terminal. Better yet, rather than opening another terminal, I actually suggest you to vertically split the terminal into two, let the left panel to the visualization of this logging, and issue the `rtal` client commands in the right panel so that you will keep constantly aware of the interactions between the two (expecially useful for the problem maker).

**How to split a terminal into two or more**
<details><summary>On Linux</summary>
On Linux, the easiest way to do this is to use `Terminator` as your terminal. It also manages with high simplicity the possibility to multicast your typings on preselected subsets of the variuous panels you have open (though not needed here, this is a feature missing in all other tools here mentioned). In the web it is easy to find good tutorials and videos presenting the functionalities of Terminator and how to access them.

To [install Terminator on Linux](https://dev.to/xeroxism/how-to-install-terminator-a-linux-terminal-emulator-on-steroids-1m3h):
<code>
sudo add-apt-repository ppa:gnome-terminator
sudo apt-get update
sudo apt-get install terminator
</code>
</details>

<details><summary>On Mac OS</summary>

On Mac, <b>the best solution is [iTerm2](https://iterm2.com/)</b>.

After clicking the "download" button on the [iTerm2 official page](https://iterm2.com/), unzipping your file with compression utility available on right click (or writing `unzip filename.zip` on terminal).

Click on iTerm to open and install, and "Move to Applications Folder". Now, we suggest you to check updates available when asking you or, in alternative, clicking on iTerm tab and "Check For Updates...".
</details>

<details><summary>On Windows</summary>

On Windows, <b>the best solution is [ConEmu](https://conemu.github.io/)</b>.

After clicking the "download" button on the [ConEmu official page](https://conemu.github.io/), select "ConEmu Preview+Alpha, Installer (32-bit, 64-bit)" as follows:\
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/ConEmu_download.png)\
and proceed with the installation.

At the time of using ConEmu (and in particular from the beginning of this chapter) you make sure to open GitBash (not cmd, it has its limits) in this mode:

* Type on the keyboard "Win+Shift+W", or select the "New console dialog.." option:\
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console1.png)

* You make sure have, in the selection to new console, the GitBash and check to split the screen option:\
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console2.png)\
In this way you will have a window split in two terminals.\
The GitBash + ConEmu combo gets better the terminal use experience for Windows users.
</details>

Actually, if you want to invest more on this, a more powerful solution is [Tmux](https://dev.to/srbruning/making-your-terminal-more-productive-with-tmux-2497) on all three platforms. Not only this has the extra benefit to be platform independent (bringing Linux, Mac, and Windows on a common ground) but it also allows you to manage sessions.
Indeed, Tmux is a [terminal multiplexer](https://linuxhint.com/tmux_vs_screen/) like `screen`, that may sit on any other basic terminal of your preference. While `Tmux` does not allow session sharing with other users it is however more user-friendly than `screen` and, for this reason, among the two we recommend `Tmux`. TMux is highly configurable, also allowing for projects whose editing is simplified by a [tmux sessions manager](https://github.com/tmuxinator/tmuxinator).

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
  * [The Problem Solver Tutorial 1 - with web server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-with-web-server)
  * [The Problem Solver Tutorial 2 - with local server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-with-local-server)
  * [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)
  