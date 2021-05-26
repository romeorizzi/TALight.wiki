If you don't want or can not download and install programs on your PC then you can access the TALight's services through a browser (go to [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser) to know more)

## INSTALLATION ON WINDOWS

Here are the steps to follow for a full installation of TALight on Mac OS or Linux (more in general, for machines running a Unix based operating system).

Steps&nbsp;1 and&nbsp;2 are recommended but required only if you want to collaborate on git repos. Notice that we are going to install `git` also as a convenient way to get you a `bash` interpreter. A functioning `bash` interpreter and terminal emulator (neither `cmd` nor `PowerShell` will do) is stricty required. 


## Step 1: updated your Windows with the 2017 release **Creators Update**

**Creators Update** is a free of charge and very important update. How to check if you already have upgraded to include the Creators Update and how to do it now in case not is [explained here in clear details](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/):

[https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/)

If you did not know about this update you can get hints on the general empowerment and the new functionalities it brings about and that should be of interest even just for a consumer user [here](https://www.computerhope.com/jargon/c/creators-update.htm) and [here](https://www.howtogeek.com/278132/whats-new-in-windows-10s-creators-update/). Notice however that we are not pressing you to update your drivers, which might always be a different story (if you are happy with your drivers there might be no reason to update them).

## Step 2: activate the "developer mode" ("modalità sviluppatore")

This is not strictly necessary for problem solvers that have no interest neither in becoming problem makers nor in sharing open source projects, but will make your Windows environment a more adequate operating system. In particular, the feature we are interested into is the management of the true symlinks which avoids troubles when collaborating on repos.

You can find the instructions here:
[https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development)

**Note:** when you install Git Bash you are now given your chance to activate the symlinks. If you missed that chance, or had already installed the Git Bash before installing this upgrade, then you should now unistall and reinstall git with the Git Bash as explained in the next section.

## Step 3: verify to have or install git + GitBash terminal emulator

You need two useful resources:
1. For sure you need a terminal emulator offering a shell like bash or zsh. Be warned that neither cmd nor Powershell do for it. Also for the rest of this tutorial, when we say "terminal" we do actually mean **terminal** (or **terminal emulator**) and not just a surrogate of it. It should offer a shell like `bash` or `zsh`.
2. Also, having git is highly desirable (and essentially required if you want to be a problem maker or collaborate on open source projects).

Here is how to get them both. If you have installed git on your machine, and have been wise enough to opt for the installation that also includes a bash terminal than you already have it (but you should repeat that installation if done before the Creators Update and the upgrade to Developer Mode). Otherwise, you can get git + GitBash now as follows.

The [Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) of the [Git Community](https://git-scm.com/community) will give you the best updated instructions on how to install this game changer on your machine.

Here are two important pieces of advice to follow in the installation process:

1. **Follow their suggestion (and default option) to get the Git Bash**\
(as they say: "We’ll learn more about those things a little later, but suffice it to say they’re things you want.").

2. **Ask to activate the support for the symlinks.**\
**Notice:** though this is a very good thing to do it is not the default option since the versions of Windows before the Creators Update could not manage symlinks natively (make sure you already have that update before installing git. For this follow [these instructions](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/)).

**Where to activate the symlinks for Git Bash:** here is a screenshot of the installation dialogue window where to activate the symlinks for Git Bash.

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/Git_Bash_install_enable_symbolic_links_601x500.png)

Even if you do not make any other more advanced use of git, having it installed will simplify other steps in the installation process to follow and, more importantly, will allow you to better connect to this repo or other reports (possibly of TALight problems). Even if you do not intend to contribute to their ongoing development, this means that it will be easy for you to maintain updated your local version of their contents and get the new exercises and/or features currently under development.

After `git` is installed and set up we also advise you to get at least a rough idea of what git has to offer you. Again, the [Documentation page of the Git community](https://git-scm.com/doc) is an ideal place where to get directions.
We can also suggest this [introductory video](https://www.youtube.com/watch?v=uR6G2v_WsRA).

The main reasons for you to get into `git` are: not only `git` offers you important facilities (free and robust) like backups and working directories that you can in simplicity share among your devices, and powerful and robust time machines not to loose your work, but it offers you the means to share and collaborate on your projects and, in fact, it is the portal to the world of open source projects (git was designed by Linus Torvalds in order to scale up its projects concerning the development of the Linux operating system to a wide collaborative dimension).
Not only TALight is open source software, but we foresee and foster that problem makers from different countries/regions (but maybe of a same discipline) might collaborate on more or less open didactic projects.

You are actually required to get `git` as described above unless you do not find out another convenient way to get a `bash` shell. A functioning `bash` interpreter and terminal emulator (neither `cmd` nor `PowerShell` will do) is stricty required. Since you are anyhow about it, install your `git` for the best so to be prepared to use it when the occasion will arrive.   


## Step 4: clone this TALight repository

1. open a shell (that is, a terminal)
2. go to your home directory (`cd ~`) and enter:
```bash
git clone -c core.symlinks=true https://github.com/romeorizzi/TALight.git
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

#### Two notes of strict attention for Windows users
This TAL repo makes use of symlinks since they help avoding unnecessary and undesirable duplications of files and help keeping things well organized and readily accessible. Be aware that until recent versions of Windows 10, Windows could not manage symlinks in a fully satisfactory way.
However, since a relatively recent version of Windows it is now possible (and we recommend you to do so) to activate the management of the true symlinks by activating the "developer mode" ("modalità sviluppatore"). All these things are explained in a previous step. If you did not know about this update when you install git then you should now unistall it and reinstall as explained more above.

2. **Windows uses '\\' instead of '/'** (like Unix Based or also like in the URLs you access from your browser) **in order to separate the names of the folders and subfolders encountered when walking along a path to a resource (file or folder) located in your filesystem**. Therefore, if you are on Windows, you should write `~\TALight` instead of `~/TALight` and interpret writings like `~/yourpath/text` as if we had written `~\yourpath\text` in this tutorial. In other words, you should adapt our instructions accordingly to this notice (and also further adapt these paths in case you have placed the `TALight` cloned repo in a place other than the one we assume.
Your home is where you get if you ask for it with

   ```bash
   cd $HOME
   ```
   
   or, more shortly, with
   
   ```bash
   cd ~
   ```

## Step 5: obtain the TALight binaries

TALight consists of a few programs:
a client, a server, and other utilities mainly meant for the problem maker. In principle, of all these programs the problem solver needs only the client (partial installation) but, for what it costs at that point, we suggest him to also get the server (full installation). In fact, the problem solver has two different ways to interact with a problem, which are illustrated in [The Problem Solver Tutorial 1 - with web server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-with-web-server) and in [The Problem Solver Tutorial 2 - with local server](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-with-local-server), respectively.

In the `rtal` folder of this `TALight` public repo you find **Rust Turing Arena Light**. This is a Rust implementation of the Turing Arena Light specification. It currently offers three programs:
1. `rtal` (the rust implementation of the TALight client)
2. `rtald` (the rust implementation of the TALight daemon)
3. `rtalc` (the rust implementation of a checker of the consistency of the `meta.yaml` file listing the services of a problem)

After downloading this repo, you can compile the Rust source files of these programs in order to build the binary files to be executed on your machine. The alternative is to download the binaries made available for your platform.

In this Step&nbsp;5 of the Installation we show you how:

<details><summary><strong>Build the binaries for your platform</strong></summary>

**Build the binaries for your platform (it is simple)**

Here is how to build all these TALight programs for your architecture. Do not scare because the process is simple and you will not need to know anything about Rust: you will be followed step by step.

* **You will first need a working installation of the Rust compiler and Cargo.**\
If you don't already have these, the official service [rustup.rs](https://rustup.rs) from the rust community will guide you with updated instructions through the few simple steps needed to set these up. The service assumes you have a terminal at your disposal.
* **Once Rust is set up, you have two options for the kinds of builds you intend to obtain.**
  * The **Relase build** is by far more efficient in term of performances.
  * The **Debug build** provides you with more detailed information when you use it.

  For what it costs, we actually suggest you to make them both. However, using the debug version (binaries placed in the `~/TALight/rtal/target/debug` folder) rather than the release version (binaries placed in the `~/TALight/rtal/relase/debug` folder) is the best choice and practice, since it can provide you more information in case of problems. you can switch to the other in those few situations when in need for more performances.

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

Yet to be written.
The binaries are available from the repo but I am not sure on how they get updated.
</details>
---

<details><summary><strong>Check that the binaries you got work properly</strong></summary>

**Verify that your binaries work**
In the following we assume that the files `~/TALight/rtal/target/debug/rtal` and `~/TALight/rtal/target/debug/rtald` exist (possibly with a different placement, as explained above) on your machine and have execution permission.

<details><summary>How do I give executable permissions?</summary>

To change the permissions of a file use the `chmod` bash command. Enter the following command to give execution permission (x) to all users (a).

<code>
chmod a+x rtal
</code>
Use `man chmod` to get the help page for the command, where to find out about other options and possibilitis).

</details>
---

You can now check that they work correctly by asking them to display out their main help page.

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

These pages will list out the parameters and subcommands of these three `TALight` commands.

</details>
---


## Step 6: setup of the path environment variable

Having to remember and digit the whole path `~/TALight/rtal/target/debug/` in order to use the `TALight` commands will soon appear too lengthy.

There are many ways to solve this nuisance, we list them out from the fastest fixes to the best ones.

* **Add the path `$HOME/TALight/rtal/target/debug/` to your `PATH` environment variable and define the `TAL_HOME` environment variable**\
  To do this, enter the following two command lines in the Git Bash:

  ```bash
  PATH=$PATH:$HOME/TALight/rtal/target/debug/
  export TAL_HOME="$HOME/TALight"
  ```
  You will have to do this on every terminal from which you want to issue TALight commands.

  If you want this change to apply to all terminals you will light up in the future, them add the following two lines to your `~/.bashrc` file: 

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
  This approach can be applied on any platform that allows for simlinks (or hardlinks), like the Windws, and in particular with Git Bash:
  
  From the Git Bash, lounch the following commands
  ```bash
  mkdir ~/.bin
  cd ~/.bin
  ln -s ~/TALight/rtal/target/debug/rtald ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtalc ~/.bin/
  ln -s ~/TALight/rtal/target/debug/rtal ~/.bin/
  ln -s ~/TALight/TAL_utils/problem_solver/TA_send_txt_file.py ~/.bin/ 
  ```
  
  Then (assuming you have the shell, if you correctly installed git with the Git Bash) add the following lines at the end of your `~/.bashrc` file.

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
For those with Windows and without the shell, add the path `~/.bin` to your `PATH` environment variable. And also introduce a new environment variable `TAL_HOME` defined in analogy to what explicitly shown above.

\
Either way and again, you can check that the `TALight` commands are now directly accessible with

```bash
rtal --help
```
and

```bash
rtald --help
```

## Step 7: install ConEmu and get acquainted using it as your terminal

Both problem makers and solvers need to use the terminal. If you launch both `rtald` and `rtal` on your local machine to see how they interact (a necessity for problem makers but also suggested for problem solvers), then having a terminal that you can split in resizable panals will significantly improve your user experience and avoid you to loose a lot of time when debugging. Be told that tabs are not a substitute for panels.

On Windows, an excellent solution is [ConEmu](https://conemu.github.io/).

<details><summary>Avvio all'uso di ConEmu</summary>

Dopo aver pigiato il tasto "Download" offerto sulla [pagina ufficiale di ConEmu)](https://conemu.github.io/), seleziona "ConEmu Preview+Alpha, Installer (32-bit, 64-bit)" come raffigurato di seguito:
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/ConEmu_download.png)
e procedi con l'installazione.

Al momento dell'utilizzo di ConEmu (in particolar modo a partire dal paragrafo della repo denominato "STARTING THE TALight DAEMON") assicurarsi di aprire bash di Git (non la shell cmd che ha i suoi ben noti limiti) nel seguente modo:

+ digita sulla tastiera "Win+Shift+W" (o scegliere l'opzione "Finestra nuova console")
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console1.png)

+ assicurati di avere nella selezione per la nuova console la bash di GIT e spuntare l'opzione per dividere lo schermo
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console2.png)
In questo modo si avrà una finestra divisa in due terminali. Mi è stato riferito che il combo bash di GIT + ConEmu migliora di molto l'esperienza d'uso del terminale per utenti Windows.

</details>

Whatever is your operating system, a more powerful and multi-platform solution is [Tmux](https://dev.to/srbruning/making-your-terminal-more-productive-with-tmux-2497). Not only this has the extra benefit to be platform independent (bringing Linux, Mac, and Windows on a common ground) but it also allows you to manage sessions.
Indeed, Tmux is a [terminal multiplexer](https://linuxhint.com/tmux_vs_screen/) like `screen`, that may sit on any other basic terminal of your preference. While `Tmux` does not allow session sharing with other users it is however more user-friendly than `screen` and, for this reason, among the two we recommend `Tmux`. TMux is highly configurable, also allowing for projects whose editing is simplified by a [tmux sessions manager](https://github.com/tmuxinator/tmuxinator).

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
