If you don't want or can not download and install programs on your PC then you can access the TALight's services through a browser (go to [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser) to know more)

## INSTALLATION ON UNIX BASED OPERATING SYSTEMS (LINUX, MAC OS, ..)

Here are the steps to follow for a full installation of TALight on Mac OS or Linux (more in general, for machines running a Unix based operating system).

## Step 1: get and acquaint to a convenient terminal

Both problem makers and solvers need to use the terminal. If you launch both `rtald` and `rtal` on your local machine to see how they interact (a necessity for problem makers but also suggested for problem solvers), then having a terminal that you can split in resizable panals will significantly improve your user experience and avoid you to sillily loose your time when debugging. Be told that tabs are not a substitute for panels.
<details>
<summary>If you do not already make use of multi-panels in terminals then consider ... </summary>

On Mac, the default terminal currently is [iTerm2](https://iterm2.com/) which already has this feature and represents a very good option (but you can keep reading for more alternatives). In case you do not have iTerm2, go to [iTerm2](https://iterm2.com/) to get and install it or choose the alternative you prefer.

On Linux, the most user friendy terminal that does this is `Terminator`. To [install Terminator on Linux](https://dev.to/xeroxism/how-to-install-terminator-a-linux-terminal-emulator-on-steroids-1m3h) issue the following commands on the bash shell:

```bash
sudo add-apt-repository ppa:gnome-terminator
sudo apt-get update
sudo apt-get install terminator
```

It is easy to find good tutorials and videos on the use of Terminator in the web.

Whatever is your operating system, a more powerful and multi-platform solution is [Tmux](https://dev.to/srbruning/making-your-terminal-more-productive-with-tmux-2497). Not only this has the extra benefit to be platform independent (bringing Linux, Mac, and Windows on a common ground) but it also allows you to manage sessions.
Indeed, Tmux is a [terminal multiplexer](https://linuxhint.com/tmux_vs_screen/) like `screen`, that may sit on any other basic terminal of your preference. While `Tmux` does not allow session sharing with other users it is however more user-friendly than `screen` and, for this reason, among the two we recommend `Tmux`. TMux is highly configurable, also allowing for projects whose editing is simplified by a [tmux sessions manager](https://github.com/tmuxinator/tmuxinator).
</details>


## Step 2: access to a `bash` shell

In all our step by step instructions, both for TALight installation and use, we assume the `bash` shell. If you already have this shell, and conform to our choices for the few settings required (where to place the folders and a few environment variables), then you can simply cut and paste most of our commands.

<details>
<summary>Here are your best options in case your shell is not the `bash`</summary>

On Linux the default shell is `bash`, in which case you can simply collapse and ignore this expansible point. 

If you have a different shell like `zsh` or `tcsh`, then you could always adapt our commands (all shells are essentially equivalent and our few basic commands readily translate from one another) or, with most systems and terminal applications, you can simply ask the available shell to start the emulation of a `bash` shell for the time needed. This is done by entering the following command:

```t
bash
```

Now the `bash` interpreter is running on that terminal panel and you can simply copy and paste our commands in there to get them executed.
When you eventually press Ctrl-D on that panal it will close the `bash` interpreter and switch back to its standard shell (otherwise just close that panel and everything will be back to normal). 

Be told that the setup of a `bash` interpreter is set by the `~/.bashrc` file whereas that of a `zsh` interpreter is set by the `~/.zshrc` file. Therefore, when setting up the environment variables for TALight you might consider acting on both files if you are on Mac OS, where the default shell is usually `zsh`. On Mac OS you can launch the emulation of a `bash` shell as explained above, but also have the `bash` shell available in the system and the possibility to set it as the default shell for your terminals. To set the `bash` as the default shell for the *Terminal* application on **Mac OS** use the commands:
  * ```chsh -s /bin/bash``` change the default shell to `bash`
  * ```chsh -s /bin/zsh``` change the default shell back to `zsh`

Notice that it is quite handy to switch between the two.

</details>


## Step 3: install `git`

We strongly recommend the use of git, expecially to problem makers.
If you are already using `git` than you can skip this step.
<details>
<summary>otherwise, here is how you can install and/or set up git, where to find instructions for its use, and why git is highly recommended</summary>

It is most likely that git is already installed by default on your system. You might find this out by issuing the `git --version` and/or the `git --help` commands from a terminal.

Even if `git` is present that does not mean that it has been setup. You can check this out with the command `git config --list` and, in case it is not, then you can set it up following the instructions at [Getting Started - First-Time Git Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup). 

If `git` is not present, then the [Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) of the [Git Community](https://git-scm.com/community) will give you the best updated instructions on how to install this game changer on your machine, whatever is your platform (Linux, Mac, Windows, ...). 

After `git` is installed and set up we also advise you to get at least a rough idea of what git has to offer you. Again, the [Documentation page of the Git community](https://git-scm.com/doc) is an ideal place where to get directions.
We can also suggest this [introductory video](https://www.youtube.com/watch?v=uR6G2v_WsRA).

The main reasons for you to get into `git` are: not only `git` offers you important facilities (free and robust) like backups and working directories that you can in simplicity share among your devices, and powerful and robust time machines not to loose your work, but it offers you the means to share and collaborate on your projects and, in fact, it is the portal to the world of open source projects (git was designed by Linus Torvalds in order to scale up its projects concerning the development of the Linux operating system to a wide collaborative dimension).
Not only TALight is open source software, but we foresee and foster that problem makers from different countries/regions (but maybe of a same discipline) might collaborate on more or less open didactic projects.
</details>

If you want to do without git then you will proceed by downloading or inspecting the needed repos rather than by cloning them. This is not optimal but still viable (also depending on your porpuses).

## Step 4: clone this TALight repository

1. open a shell (that is, a terminal)
2. go to your home directory (`cd ~`) and enter:
```bash
git clone https://github.com/romeorizzi/TALight.git
```
to clone the content of this repo.

<details>
<summary>More details on this ...</summary>

You can also clone and/or place the TALight folder in any other directory of your preference as long as you interpret the following instructions accordingly. In the following we assume that `~/TALight` is the path to this TALight repo as cloned on your system, i.e., we assume that this repo has been cloned as a direct child of your home directory, which is the recommended choice. In case not then you should of course correspondingly adapt our explicit commands to your situation, both here and in the following.
Even in the future, you are free to rename or move your folder elsewhere as long as you adapt all our instructions accordingly (do not be afraid: moving/renaming the home folder of a repo on your local machine will not disconnect it from the original repo in the cloud, you can still update it with `git pull` even if you later change its name in local). For example, if you use programs like Github Desktop to manage your git repositories (we however suggest using the bash terminal), you are given to choose the location of the repo on your local machine. Please, feel free to place the repo folder according to your preferences or conventions. We will anyhow call it `~/TALight` in the following instructions. Just replace `~/TALight` with your path. E.g., `~/text` becomes `~/yourpath/text`.

**Note:** Cloning a repo is much better than just downloading it since in this way you get connected to the repo. Even if you do not intend to contribute to the project, still this gets handy to you since, in order to get updates you simply issue the `git pull` command from any folder of the repo. With this you will instantly get the new (versions of the) exercises and/or features currently under development. (In case you have modified some files of the repo then a conflict arises. This prevents the downloading of the new content (otherwise your modifications will go lost). If you are stucked in this situation and do not want to delete your modified files before pulling the official version of the repo, then you can simply move your modified files to some other folder or rename them with new names so that the conflict (the risk of loosing work you have done) will be resolved.)


**Note:** If you prefer to manage the repos from a graphical utiity like [gitkraken](https://www.GitKraken.com/) you are free to do so as long as you know what you do and correctly intrpret what above.

</details>
---


## Step 5: obtain the TALight binaries

TALight consists of a few programs:
a client, a server, and other utilities mainly meant for the problem maker. In principle, of all these programs the problem solver needs only the client (partial installation) but, for what it costs at that point, we suggest him to also get the server (full installation). In fact, the problem solver has two different ways to interact with a problem, which are illustrated in [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server) and in [The Problem Solver Tutorial 2 - local server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-local-server), respectively.

In the `rtal` folder of this `TALight` public repo you find **Rust Turing Arena Light**. This is a Rust implementation of the Turing Arena Light specification. It currently offers three programs:
1. `rtal` (the rust implementation of the TALight client)
2. `rtald` (the rust implementation of the TALight daemon)
3. `rtalc` (the rust implementation of a checker of the consistency of the `meta.yaml` file listing the services of a problem)

After downloading this repo, you can compile the Rust source files of these programs in order to build the binary files to be executed on your machine. The alternative is to download the binaries made available for your platform.

In this Step&nbsp;5 of the Installation we show you how to:

<details><summary><strong>Build the binaries for your platform</strong></summary>

**Build the binaries for your platform (it is simple)**

Here is how to build all these TALight programs for your architecture. Do not scare because the process is simple and you will not need to know anything about Rust: you will be followed step by step.

* **You will first need a working installation of the Rust compiler and Cargo.**\
If you don't already have these, the official service [rustup.rs](https://rustup.rs) from the rust community will guide you with updated instructions through the few simple steps needed to set these up. The service assumes you have a terminal at your disposal. If, on the other hand, Rust is already installed on your machine, but not in its latest version, we advise you to update it (even if no problems arise in compiling the TALight sources, it is good practice to keep Rust updated to include any improvements, given also that functional backward compatibility is guaranteed). If you have installed Rust via `rustup`, it is better to simply run it from the terminal:
```bash
rustup update
```
before using Rust to get new binaries.

* **Once Rust is set up, you have two options for the kinds of builds you intend to obtain.**
  * The **Release build** is by far more efficient in term of performances.
  * The **Debug build** provides you with more detailed information when you use it.

  For what it costs, we actually suggest you to make them both. However, using the debug version (binaries placed in the `~/TALight/rtal/target/debug` folder) rather than the release version (binaries placed in the `~/TALight/rtal/target/release` folder) is the best choice and practice, since it can provide you more information in case of problems. you can switch to the other in those few situations when in need for more performances.

**Debug build**\
To build this project in debug mode, first move to the directory `rtal` of this repo as downloaded on your local machine, and then issue the command:
```bash
cargo build
```
You'll then find the built binaries in `target/debug/`.

**Release build**\
To build this project in release mode, first move to the directory `rtal` of this repo as downloaded on your local machine, and then issue the command:
```bash
cargo build --release
```
You'll then find the built binaries in `target/release/`.

</details>
---

<details><summary><strong>How to download the binaries for your platform</strong></summary>

**How to download the binaries for your platform**

Here we show you how to download the archive which is right for your architecture, uncompress it, correctly place the binaries, and make sure that they receive the needed execution permissions. 

Go to [the binaries download page](https://github.com/romeorizzi/TALight/releases/) and choose the correct `rtal` binary for your platform and download the compressed file. For Mac you have one single option (64 bits) and the binary should work equally well on an Intel or an AMD processor. In the case of Linux we assume the 64 bits but you have to choose between the Intel-AMD architecture or the ARM architecture (usually meant for servers).

We assume you have already cloned or downloaded this repo placing it in your home folder. We suggest you to place the downloaded compressed archive in the folder named `~/TALight/rtal/target/debug`. This path falls within the copy of this repo on your local machine (to create subfolders you can use the `mkdir` command).
After having placed the file which is correct for your platform on your local machine, proceed as follows.

You downloaded a .xz file (the `.xz` extension stands for files compressed with LZMA/LZMA2 compression algorithm). To uncompress this file issue the following command from a terminal: 
```bash
tar xvf filename.tar.xz
```
If in your case the `tar` command does not recognize the file, be told that tar supports .xz from version 1.22 onwards. Update your version if older (check this with `tar --version`). Otherwise, try with a second download (after downloading with a different name or in a different folder, you can also check with the `diff` command whether the content of the two downloads are the same; if they are, you can then exclude a transmission problem). If you get to this stall point, contact us for help.

</details> 
---

<details><summary><strong>Check that the binaries you got do work</strong></summary>

**Here we check that the binaries you got do work**
We assume that you have built your binaries or downloaded and uncompressed the archive file as explained above.
In either case, if you open a terminal and issue

```bash
ls -l ~/TALight/rtal/target/debug/rtal
```

you should see something like

```bash
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
```

what matters here are the three 'x' characters is the permissions string `-rwxrwxr-x`. These mean that the file has all three execution permissions. In case you do not have these three 'x' characters then you should assign the execution permissions to this binary file.  

<details><summary>How do I assign permissions to a file?</summary>

To change the permissions of a file use the `chmod` bash command. For example, enter the following command to give execution permission (x), for the file rtal, to all users (a).

<code>
chmod a+x rtal
</code>
If you need to know more about a `bash` command like `chmod`, you can read the manual pages for the command by entering

```bash
man chmod
```
Nowadays it often comes even more convenient to search for help and instructions in the web, but it is also good that you know about these old-fashioned but official and embedded documentation systems specific to your platform and installation. These are part of what the terminal interaction has to offer you.
</details>
---

If you have built your binaries then you also have `rtald` and `rtalc` (which makes for a full installation) and you should do the same with them as well.

You can now check that the binaries you have got work correctly by asking them to display out their main help page. You do this by issuing them with the `--help` parameter, like

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

We refer to the Problem Solver Tutorials and the Problem Maker Tutorial to know more about the parameters and subcommands of these three `TALight` commands. In the next and final step of this Installation guide we explain how to set up your environment so that everything is conveniently accessible. If you set up everything according to our indications then all our commands can be taken verbatim also in the later tutorials. 

</details>
---

## Step 6: setup of the path environment variable

Having to remember and digit the whole path `~/TALight/rtal/target/debug/` in order to use the `TALight` commands will soon appear too lengthy.

There are many ways to solve this nuisance, we list them out from the fastest fixes to the best ones.

* **Add the path `$HOME/TALight/rtal/target/debug/` to your `PATH` environment variable and define the `TAL_HOME` environment variable**\
  To do this, enter the following two command lines in the terminal.

  ```bash
  PATH=$PATH:$HOME/TALight/rtal/target/debug/
  export TAL_HOME="$HOME/TALight"
  ```
  You will have to do this on every terminal from which you want to issue TALight commands.

  If you want this change to apply to all terminals you will light up in the future, them add the following two lines to your `~/.bashrc` file (and to your `~/.zshrc` file if you are on Mac where by default you will be using the `zsh` shell): 

  ```bash
  export PATH="$PATH:$HOME/TALight/rtal/target/debug"
  export TAL_HOME="$HOME/TALight"
  ```

  Notice that this will not take effect on the terminals already open at the time you added the line and saved the new version of your `~/.bashrc` file.
For example, it will not take effect on the terminal from which you edited the file or launched the editor. If you want to affect also one of these terminals just do:

  ```bash
  source ~/.bashrc
  ```

* **Collect the symlinks to all your useful binaries into a folder made accessible through your `PATH` environment variable**\
  This is a more convenient solution and once the folder has been created you can use it also in the future and will help you mantaining your binaries organized.\
  This approach can be applied on any platform that allows for simlinks (or hardlinks), like the Unix Based, and in particular Linux and Mac OS:
  
  From the terminal, lounch the following commands
  ```bash
  mkdir ~/.bin
  cd ~/.bin
  ln -s ~/TALight/rtal/target/debug/rtald ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtalc ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtal ~/.bin/
  ln -s ~/TALight/TAL_utils/problem_solver/TA_send_txt_file.py ~/.bin/ 
  ```
  
  Then add the following lines at the end of your `~/.bashrc` file (and of your `~/.zshrc` file if you are on Mac where by default you will be using the `zsh` shell).

  ```bash
  export PATH="$PATH:$HOME/.bin"
  export TAL_HOME="$HOME/TALight"
  ```

When defining the `TAL_HOME` environment variable we assumed that this repo has been cloned as a direct child of your home directory, which is the recommended choice. In case not then you should of course correspondingly adapt our explicit commands to your situation, both here and elsewhere.

  Again, remember that this update will be effective only for terminals you open after having modifyied the `~/.bashrc` file.
  If you want older terminals to get the update then you can issue from them the command
  ```bash
  source ~/.bashrc
  ```
\
Either way and again, you can check that the `TALight` commands are now directly accessible with

```bash
rtal --help
```
and

```bash
rtald --help
```

## Where to go next

The installation is complete. You can now move to the user guide of TALight containd in the [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight) Section of this Wiki, which comprises a sequence of three tutorials (see the Wiki index here below). Even if you aspire to become a problem maker, we suggest you to read them in their order. Going through these tutorials takes very little time and is less demanding since you have already installed evrything. Moreover, with the first tutorial () you already see how to access TALlight problems served from the cloud as a problem solvers. Since you have got here we stricty advise you the take this first step, and then you will see.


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
