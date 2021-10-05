If you don't want or can not download and install programs on your PC then you can access the TALight's services through a browser (go to [TALight from the Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-the-Browser) to know more)

## INSTALLATION ON WINDOWS

Here are the steps to follow for a full installation of TALight on Mac OS or Linux (more in general, for machines running a Unix based operating system).

Steps&nbsp;1 and&nbsp;2 are recommended but required only if you want to collaborate on git repos. Notice that we are going to install `git` also as a convenient way to get you a `bash` interpreter. A functioning `bash` interpreter and terminal emulator (neither `CMD` nor `PowerShell` will do) is stricty required. 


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

You are actually required to get `git` as described above unless you do not find out another convenient way to get a `bash` shell. A functioning `bash` interpreter and terminal emulator (neither `CMD` nor `PowerShell` will do) is stricty required. Since you are anyhow about it, install your `git` for the best so to be prepared to use it when the occasion will arrive.   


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
a client, a server, and other utilities mainly meant for the problem maker. In principle, of all these programs the problem solver needs only the client (partial installation) but, for what it costs at that point, we suggest him to also get the server (full installation). In fact, the problem solver has two different ways to interact with a problem, which are illustrated in [The Problem Solver Tutorial 1 - internet server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial1-internet-server) and in [The Problem Solver Tutorial 2 - local server access from the CLI](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial2-local-server), respectively.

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
If you don't already have these, the official service [rustup.rs](https://rustup.rs) from the rust community will guide you with updated instructions through the few simple steps needed to set these up. The service assumes you have a terminal at your disposal. If, on the other hand, Rust is already installed on your machine, but not in its latest version, we advise you to update it (even if no problems arise in compiling the TALight sources, it is good practice to keep Rust updated to include any improvements, given also that functional backward compatibility is guaranteed). If you have installed Rust via `rustup`, it is better to simply run it from the terminal:
```bash
rustup update
```
before using Rust to get new binaries.

* **Once Rust is set up, you have two options for the kinds of builds you intend to obtain.**
  * The **Release build** is by far more efficient in term of performances.
  * The **Debug build** provides you with more detailed information when you use it.

  For what it costs, we actually suggest you to make them both. However, using the debug version (binaries placed in the `~/TALight/rtal/target/debug` folder) rather than the release version (binaries placed in the `~/TALight/rtal/target/release` folder) is the best choice and practice, since it can provide you more information in case of problems. You can switch to the other in those few situations when in need for more performances.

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

Go to [the binaries download page](https://github.com/romeorizzi/TALight/releases/) and choose the correct `rtal` binary for your platform and download the compressed file. For Windows the binaries should work equally well on an Intel or an AMD processor, yet you have two different options (32 bits versus 64 bits) and you can [see here](https://support.microsoft.com/en-us/windows/32-bit-and-64-bit-windows-frequently-asked-questions-c6ca9541-8dce-4d48-0415-94a3faa2e13d) for instructions on how to find out which one of the two is the right one for your machine (nowadays 64 bits almost always).

We assume you have already cloned or downloaded this repo placing it in your home folder. We suggest you to place the downloaded compressed archive in the folder named `~/TALight/rtal/target/debug`. This path falls within the copy of this repo on your local machine (to create subfolders you can use the `mkdir` command).
After having placed the file which is correct for your platform on your local machine, proceed as follows.

You downloaded a .zip file. To uncompress this file use any utility like 7-Zip or WinZip, or issue a command like `unzip` from a terminal: 
```bash
unzip filename.zip
```
If all your attempts to unzip the file fail, try with a second download (after downloading with a different name or in a different folder, you can also check with the `diff` command whether the two downloads of the file are identical; if they are, you can then exclude a transmission problem). If you get here, contact us for help.

</details> 
---

<details><summary><strong>Check that the binaries you got do work</strong></summary>

**Check that the binaries you got do work**
We assume that you have either built your binaries or downloaded and uncompressed the archive file as explained above.
In the first case you are going for a full installation and, if you open a terminal and issue

```bash
ls -l ~/TALight/rtal/target/debug/rtal*
```

then, among others, you should get three lines that look something like

```bash
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
-rwxrwxr-x 2 romeo romeo 28010032 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtalc
-rwxrwxr-x 2 romeo romeo 49678472 Mar 13 15:50 /home/romeo/TALight/rtal/target/debug/rtal
```

**Note:** if you download the archive rather then building them, then you have got only the TALight client program (partial installation). Moreover, the name of this binary will be `rtal.exe` rather than `rtal`. Consider that the first option is that you build your binaries. Therefore, if you have preferred the downloading root, then you are likely to be either an unexperienced user or an user with no rights on his machine and end up in a "protected user" category. We will spot out the main implications of this difference in the sequel of the tutorial, which is otherwise written taking as reference the full installation.

Besides the name of the file and their number, what matters in the output lines here above are the three 'x' characters is the permissions string `-rwxrwxr-x`. These mean that the file has all three execution permissions. In case you do not have these three 'x' characters then you should assign the execution permissions to these binary files.  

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

You can now check that the binaries you have got work correctly by asking them to display out their main help page. You do this by issuing them with the `--help` parameter, like

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

Of course, if you have downloaded the binaries rather then building them then you cannot act the second and third actions and for the first you should type

```bash
~/TALight/rtal/target/debug/rtal.exe --help
```

We refer to the Problem Solver Tutorials and the Problem Maker Tutorial to know more about the parameters and subcommands of these three `TALight` commands. In the next and final step of this Installation guide we explain how to set up your environment so that everything is conveniently accessible. If you set up everything according to our indications then all our commands can be taken verbatim also in the later tutorials. 

</details>
---

## Step 6: setup of the path environment variable

Having to remember and digit the whole path `~/TALight/rtal/target/debug/` in order to use the `TALight` commands will soon appear too lengthy.

There are many ways to solve this nuisance, we list them out from the fastest fixes to the best ones.

First, we describe what needs to be done and how to do it assuming you have a `bash` shell. Then we will cover the ways around and the nuisances to go through in order to get things going when you do not have the shell.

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
  
  Then add the following lines at the end of your `~/.bashrc` file.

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

Again, if you have downloaded the binaries rather then building them then you cannot act the second action and for the first you should type

```bash
rtal.exe --help
```

**What if you do not have the `bash` shell**

We now assume that yu are on Windows AND could not install a `bash` shell, like e.g. the Git Bash that cames with git.

When the binaries and the problem files are at their place with the correct permissions, then you can already call the TALight client from the `CMD`. But rather than using the examples in our tutorials verbatim, you should then adapt their syntax accordingly.

Like in URLs (the uniform resurce locators used e.g. in browsers), any shell uses '/' in order to separate the names of the directories when walking along a path in your filesystem. On the contrary, `PowerShell` and the `CMD` use '\' as in the Windows anti-standard. Therefore, if you are on the `CMD` or setting things like environment variables through the Windows internal systems, then you should write `~\TALight` instead of `~/TALight` and interpret writings like `~/yourpath/text` as if we had written `~\yourpath\text` in this tutorial.

If you want to call `rtal` or any other utility without having to specify each time the whole path, then you can update your PATH environment variable from a GUI of Windows. You can easily find instructions on how this goes in internet, the GUI interface depends on the version of Windows but the syntax remains the same from version to version of Windows.
To get the syntax that works you can try it first from the `CMD`. Be told that the syntax you are using is different from that you will be using from a shell like bash. In particular:  

1. the separator of the the various paths listed within the `PATH` variable is `;` rather than `:`

2. you use spaces without escaping them with `\`)

3. to refer to the current value of `PATH` (or any other environment variable) you write `%PATH%` rather than `$PATH`
   So, for example, you could end up writing something like:
```
    SET "PATH=%PATH%;C:\Program Files\TALight"
```

However, we suggest you to create the `TALight` folder (where to place the `rtal` binary) in your home folder (you can find it with `cd %HOME%` or just `cd ~`).


<details><summary>DESCRIPTION IN LONG for how to set environment variables on Windows</summary>

Windows 10, 8.1, 8

Open start menu,

```
Type Edit environment variables
Open the option Edit the system environment variables
Click Environment variables... button
There you see two boxes, in System Variables box find path variable
Click Edit
a window pops up, click New
Type the Directory path of your .exe or batch file (Directory means exclude the file name from path)
Click Ok on all open windows and start a new terminal (the previously open one will not be affected by the change).
```
</details>

DESCRIPTION IN SHORT:
You have to put your .exe file's path into enviroment variable path. To do this go to:
   "My computer -> properties -> advanced -> environment variables -> Path"
and edit path to adding .exe's directory into path.


In case you get error messages complaining about the fact that `rtal` has non been found then check your path.
In case you get error messages complaining you do not have the proper permissions to execute it then you are likely on Windows and should instruct it (or learn how) to launch the terminal as administrator.
In case you get error messages complaining the fact that the rtal file you just downloaded is not executable then you should tell your system that it should regard it as an executable. If on Linux/Mac this is once again an issue of permissions. In any case, here are the instructions to fix things in this last case.



## Step 7: install ConEmu and get acquainted using it as your terminal

This step is not strictly required but let us explain why it is worth doing.
Both problem makers and solvers are required to use the terminal for running `rtald` on their machines and also for a direct access to the TALight services. If you launch both `rtald` and `rtal` on your local machine to see how they interact (a necessity for problem makers but also a modality that can often be convenient to the problem solvers), then having a terminal that you can split in resizable panals will significantly improve your user experience and avoid you to loose a lot of time when debugging. Be told that tabs are not a substitute for panels.

On Windows, an excellent solution is [ConEmu](https://conemu.github.io/).

<details><summary><strong>ConEmu: installation and first instructions</strong></summary>

<!-- ITALIAN:

<details><summary>ConEmu: installazione ed avvio all'uso</summary>

Dopo aver pigiato il tasto "Download" offerto sulla [pagina ufficiale di ConEmu)](https://conemu.github.io/), seleziona "ConEmu Preview+Alpha, Installer (32-bit, 64-bit)" come raffigurato in figura:
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/ConEmu_download.png)
quindi procedi con l'installazione.

Per utilizzare `ConEmu` apri la `GitBash` (non il `cmd` che ha i suoi ben noti limiti) nel seguente modo:

+ digita sulla tastiera "Win+Shift+W" (o scegliere l'opzione "Finestra nuova console")
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console1.png)

+ assicurati di avere settata la GitBash come selezione per la nuova console, e spunta l'opzione per dividere lo schermo
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console2.png)
In questo modo si avrà una finestra divisa in due pannelli terminale. Mi è stato riferito che il combo bash di GIT + ConEmu migliora di molto l'esperienza d'uso del terminale per utenti Windows.

</details>

-->

Click the "download" button on the [ConEmu official page](https://conemu.github.io/) and select "ConEmu Preview+Alpha, Installer (32-bit, 64-bit)" as in the picture:\
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/ConEmu_download.png)\
then proceed with the installation.

To use ConEmu you must open `GitBash` (`cmd` cannot do) in this precise way:

* Type on the keyboard "Win+Shift+W", or select the "New console dialog.." option:\
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console1.png)

* Make sure that GitBash is set in the selection for the new console, and check the split screen option:\
![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/new_console2.png)\
In this way you will have a window split in two terminal panels.\
The GitBash + ConEmu combo gets better the terminal use experience for Windows users.


</details>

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
