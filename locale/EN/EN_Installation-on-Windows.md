If you don't want or can not download and install programs on your PC then you can access the TALight's services through a browser (go to [TALight from Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-Browser) to know more)

## INSTALLATION ON WINDOWS

In order to ask for the services of a TALight server you need the four phases listed here below.

## Phase 1: verify to have or install the useful resources (GitBash terminal emulator and git)

#### GitBash terminal emulator with a shell like bash or zsh
You need to have a terminal emulator because Windows don't have a own terminal with a shell like bash or zsh.

Be warned that neither cmd nor Powershell do for it. Also for the rest of this tutorial, be told that when we say "terminal" we do actually mean **terminal** (or **terminal emulator**) and not just a surrogate of it. It should offer you a shell like `bash` or `zsh`. However, if you have installed git on your machine, and have been wise enough to opt for the installation that also includes a bash terminal than you already have it. Otherwise, you can get it as follows.

Install git (and be wise enough to opt for the installation that also includes the **Git Bash** and the support for the symlinks).

#### Git and GitBash
To follow us here in this more advanced section, you first need to set up `git` on your machine. If you did not already have `git`, then we consider this as a first clear example on how TALight prompts towards self-empowerment since `git` is the portal towards open source projects and communities.      

The [Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) of the [Git Community](https://git-scm.com/community) will give you the best updated instructions on how to install this game changer on your machine.

For you, Windows user, here are two important pieces of advice to follow in the installation process:

1. **Follow their suggestion (and default option) to get the Git Bash**\
(as they say: "We’ll learn more about those things a little later, but suffice it to say they’re things you want.").

2. **Ask to activate the support for the symlinks.**\
**Notice:** though this is a very good thing to do it is not the default option since the versions of Windows before the Creators Update could not manage symlinks natively (make sure you already have that update before installing git. For this follow [these instructions](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/)).

**Where to activate the symlinks for Git Bash:** here is a screenshot of the installation dialogue window where to activate the symlinks for Git Bash.

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/Git_Bash_install_enable_symbolic_links_601x500.png)

Even if you do not make any other more advanced use of git, having it installed will simplify other steps in the installation process to follow and, more importantly, will allow you to better connect to this repo or other reports (possibly of TALight problems). Even if you do not intend to contribute to their ongoing development, this means that it will be easy for you to maintain updated your local version of their contents and get the new exercises and/or features currently under development. To get the updates just launch the command
```
git pull
```
from any directory of the repo. (In case you have overwritten some files of the repo then a conflict arises. This prevents the downloading of the new content (otherwise your modifications will go lost). If you are stucked in this situation and do not want to delete your modified files before pulling the official version of the repo, then you can simply move your modified files to some other folder or rename them with new names so that the conflict (the risk of loosing work you have done) will be resolved.) 

However, we also advise you to get at least a rough idea of what git has to offer you. Again, the [Documentation page of the Git community](https://git-scm.com/doc) is an ideal place where to get directions.


## Phase 2: clone TALight repository (assuming you have git)

Assuming you have `git` installed on your machine:
1. open a shell (that is, a terminal, or cmd, or power shell)
2. go to your home directory, and enter:
```bash
git clone https://github.com/romeorizzi/TALight.git
```
to clone the content of this repo.
Of course, you can achieve the same result by any other means if you prefer.

You can also clone and/or place the TALight folder in any other directory of your preference as long as you interpret the following instructions accordingly.\
**Note:** cloning is better than downloading since in this way you get connected to the repo. Even if you do not intend to contribute to the project, still this is handy since, in order to update to the current version, you can simply go (from a terminal) to any folder of the repo and enter:
```bash
git pull
```

In the following we assume that `~/TALight` is the path to this TALight repo as cloned on your system, i.e., we assumed that this repo has been cloned as a direct child of your home directory, which is the recommended choice. In case not then you should of course correspondingly adapt our explicit commands to your situation, both here and in the following.
Of course, you are free to rename it at your will or place it elsewhere as long as you interpret all our instructions (also the following ones) accordingly (do not be afraid: moving/renaming the home folder of a repo on your local machine will not disconnect it from the original repo in the cloud, you can still update it with `git clone` even if you later change its name in local). For example, if you use programs like Github Desktop to manage your git repositories (we however suggest using the bash terminal), you are given to choose the location of the repo on your local machine. Please, feel free to place the repo folder according to your preferences or conventions. We will anyhow call it `~/TALight` in the following instructions. Just replace `~/TALight` with your path. E.g., `~/text` becomes `~/yourpath/text`.

#### Two notes of strict attention for Windows users
This TAL repo makes use of symlinks since they help avoding unnecessary and undesirable duplications of files and help keeping things well organized and readily accessible.

1. **This means that for cloning it propery on Windows, after having opened the git bash as Administrator, you must launch the clone command with the correct parameter.** More precisely:

   ```bash
   git clone -c core.symlinks=true https://github.com/romeorizzi/TALight.git
   ```
   
   Still, if you also intend to contribute to a git repo (act also pushes and not only pulls and clones), then be told that until recent versions of Windows 10, Windows could not manage symlinks in a fully satisfactory way.
However, since a relatively recent version of Windows it is now possible (and we recommend you to do so) to activate the management of the true symlinks by activating the "developer mode" ("modalità sviluppatore"):

   [https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development)

   In order to have this possibility your Windows 10 should have been updated to the 2017 release (Creators Update, a free of charge and important update). How to check if you already have upgraded to include the Creators Update and how to do it now in case not is [explained here in clear details](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/):

   [https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/](https://www.cnet.com/how-to/how-to-tell-if-your-pc-is-running-windows-10-creators-update/)

   If you did not know about this update you can get hints on new functionalities even just as a consumer user [here](https://www.computerhope.com/jargon/c/creators-update.htm) and [here](https://www.howtogeek.com/278132/whats-new-in-windows-10s-creators-update/). Notice however that we are not pressing you to update your drivers, which might always be a different story (if you are happy with your drivers there might be no reason to do that).

   Also, when you install Git Bash you are given you chance to activate the symlinks. If you missed that chance, unistall and reinstall git with the Git Bash as explained in the previous section.

2. **Windows uses '\\' instead of '/'** (like Unix Based or also like in the URLs you access from your browser) **in order to separate the names of the folders and subfolders encountered when walking along a path to a resource (file or folder) located in your filesystem**. Therefore, if you are on Windows, you should write `~\TALight` instead of `~/TALight` and interpret writings like `~/yourpath/text` as if we had written `~\yourpath\text` in this tutorial. In other words, you should adapt our instructions accordingly to this notice (and also further adapt these paths in case you have placed the `TALight` cloned repo in a place other than the one we assume.
Your home is where you get if you ask for it with

   ```bash
   cd $HOME
   ```
   
   or, more shortly, with
   
   ```bash
   cd ~
   ```

## Phase 3: obtain the rtal binaries

TALight consists of two programs, the `rtal` client, and the `rtald` server. Both are needed both by the problem solver and by the problem maker. The problem maker will also use the `rtalc` checker.
After downloading this TALight project public repo, you can either choose to use the binaries made available for your platform (not yet made available at present) or compile them from the source code.\
How to make these two binaries and the basic on how to use them is explained in the following.

***

#### Rust Turing Arena Light
This is a Rust implementation of the Turing Arena Light specification. It offers two main programs plus other utilities mainly meant for the problem maker:
1. `rtal` (the rust implementation of the TA-light client)
2. `rtald` (the rust implementation of the TA-light daemon)
3. `rtalc` (the rust implementation of a checker of the consistency of the `meta.yaml` file listing the services of a problem)

Now we explain how to build up all these TALight commands for your architecture. Do not scare because the process is simple and you will not need to use nor know anything about Rust: you will be followed step by step.

**Building the needed binaries**
* **You will first need a working installation of the Rust compiler and Cargo.**\
If you don't already have these, the official service [rustup.rs](https://rustup.rs) from the rust community will guide you with updated instructions through the few simple steps needed to set these up. The service assumes you have a terminal at your disposal.
* **Once Rust is set up, you have two options for the kinds of builds you intend to obtain.**
  * The **Relase build** is by far more efficient in term of performances.
  * The **Debug build** provides you with more detailed information when you use it.

  For what it costs, we actually suggest you to make them both. However, using the debug version (binaries placed in the `~/TALight/rtal/target/debug` folder) rather than the release version (binaries placed in the `~/TALight/rtal/relase/debug` folder) is the best choice and practice, you can switch to the other in those few situations when in need for more performances.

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

***

#### Verify rtal works
In the following we assume that the files `~/TALight/rtal/target/debug/rtal` and `~/TALight/rtal/target/debug/rtald` exist (possibly with a different placement, as explained above) on your machine and have execution permission.

<details><summary>How do I give executable permissions?</summary>

To change object access properties you can right-click the object, go into properties, and then security. If you're signed in as an administrator, you'll be able to modify access properties such as the read, write, and execute permissions.

</details>

You can check this by asking them to display out their main help page.

```bash
~/TALight/rtal/target/debug/rtal --help
~/TALight/rtal/target/debug/rtald --help
~/TALight/rtal/target/debug/rtalc --help
```

These pages will list out the parameters and subcommands of these three `TALight` commands.


## Phase 4: setup of the path environment variable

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

Either way, when defining the `TAL_HOME` environment variable we assumed that this repo has been cloned as a direct child of your home directory, which is the recommended choice. In case not then you should of course correspondingly adapt our explicit commands to your situation, both here and in the following.

***

### Directions:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Home](https://github.com/romeorizzi/TALight/wiki/EN_Home)
* [What is TALight - General Introduction](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Introduction)
* [TALight from Browser](https://github.com/romeorizzi/TALight/wiki/EN_TALight-from-Browser)
* [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)
  * [Installation on Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
  * [Installation on Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)
* [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight)
  * [The Problem Solver Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Solver-Tutorial)
  * [The Problem Maker Tutorial](https://github.com/romeorizzi/TALight/wiki/EN_the-TALight-Problem-Maker-Tutorial)
