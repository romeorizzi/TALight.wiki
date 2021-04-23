### TALight on Browser or with installing on PC?

TALight is available both using a simple browser and installing some tools that it allow you to use it on your pc. Make one or other choice doesn't imply escluding the opposite one: if you choice using TALight through browser, but after you note that you like it you want install on your pc there are no problem. You can switch your mode of using like you prefer.

All this only if you choose to be a **[Problem Solver](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight-Problem-Solver)**, in opposite if you want be a **[Problem Maker](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight-Problem-Maker)** or you don't want use the TALight's services through a browser you should/can download and install the programs on your PC.
To know how to do it check [this guide](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation).

## USING TALIGHT ON BROWSER: replit

Well, to a certain extent a functioning browser is all what you need.
Seriosly: if you only have a smartphone, or no permission to install anything on the available PC, or even if you only want to give a look but are also certain you are not going to write any code, then reaching some TALight services from the browser migh actually be the best option for you to start with. In practice, throught the browser you will access a client in the cloud that will connect to our web service server `wss://talight.tk/tutorial`.

## How to access a repl TALight client in the cloud supporting your preferred programming language
Choose your preferred programming language from the following list. If it is missing, ask us to add it if you are willing to interact also by writing some code, or choose any item in the list if a direct interaction with no coding is all what you or your students might be interested into.

1. [python](https://repl.it/@RomeoRizziUniVR/rtalpython#README.txt)
2. [cpp](https://repl.it/@RomeoRizziUniVR/rtalcpp#README.txt)
3. [c](https://repl.it/@RomeoRizziUniVR/rtalc#README.txt)


## Fork the TALight repl for your preferred programming language and work from there
This is also a very convenient option to work, within your preferred programming language, on the problems of a TALight collection of problems or didactical path or syllabus for a course made available to you. 

1. **Open an account** (a free one will suffice) on the amazing service [https://repl.it](https://repl.it).

2. **Experiment what this amazing environment can offer** you and customize it, visiting the [replit](https://replit.com) site.

3. **Go on our TALlight repl for those programming languages you like, and fork them** to make them your own. In this way you will end up with a rather personalized environment offering you in one single place both your preferred programming language, the binaries comprising the TALight platform, the problems for that collection/syllabus.

Of course, you will need to update the binaries and the problem collection when they move ahead (which happens rather fast in this first year of actual experimentation in our own courses). One simple way to do this is to return to the original repl and fork it again (you need to manage the recovery of the bots and solutions you have developed from the previous fork. The best way is to download them in local (one click) and then to update this version in local update after update). Then you will updload (or even just copy and paste) an old solution in the currently last and active fork of yours when you need it (mainly when you want to use it as a template to minimize your editing or when you want to come back to it to improve it or complete it to the most difficult tasks and goals, maybe incorporating into it a new technique you have just learned).


## What to do once you are on the rtal repl for your preferred programming language?

Click on Code tab to view the README.txt in which you can find all the information that you need to use TALight on replit.
In particular, open the shell and from command line request TALight's services through the command `rtal` as shown in these examples:

```bash
./rtal -s wss://talight.tk/tutorial help
./rtal -s wss://talight.tk/tutorial list
./rtal -s wss://talight.tk/tutorial list sum -v
./rtal -s wss://talight.tk/tutorial connect --help
./rtal -s wss://talight.tk/tutorial connect sum -a page=sum_and_difference help
./rtal -s wss://talight.tk/tutorial connect sum free_sum
```

***

### Continue your reading:

* If you want continue your using TALight through browser, then go to [how to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight)
* If you want try to install TALight because you like it or because you want to be a Problem Maker, then go to [TALight on your PC: Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)