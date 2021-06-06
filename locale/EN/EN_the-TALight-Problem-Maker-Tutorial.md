## HOW TO USE TALIGHT: PROBLEM MAKER

**A problem maker is whom aspires to transmit a competence. It might be either an employer, or a trainer, or a teacher, or a senior trainee or student. If you want to try yourself as a problem maker then you are at right place!**

The prerequisites are:

* you want to transmit or promote some competences or methodology that you understand something about.

* you have already made a full installation of TALlight on your local machine;

* you have already played with some TALight problems as a problem solver, so that you have a first idea on what these problems might be about and can potentially reach out and offer.


This section of the Wiki does not have a structure yet. We will take some time to sort out the few ideas we have begun collecting here. Right now we are conducting our first experimentations with the design and making of TALight problem.  

We recommend you to take close inspiration (and also sheer borrow shared code) from the examples before developing your own solutions that might isolate you. Similarly, we also recommend you to share what you develope. In this way, you might get extra motivations and even unexpected help. This is a general truth both in the world of open software but also in the education sector.

The problems in our `tutorial collection` prompt and stimulate the problem solver but are also meant to illustrate how making new interesting problems under TALight is in your reach. And actually, some making might also be at reach of your problem solvers, which is an important extra-point in our vision. TALight is meant to be simple to work with and highly democratic. When discovering and learning are placed in the center it is only natural and fully auspicable that these role distinctions dynamically evolve, and TALight might reveal a catalyst and a source of opportunities under this respect.

A well done problem pays care to a few sensible principles:

1. **no one left behind**: the feedback provided to the students should be rich and supportive. Yes, always stimulating, but also make sure no dead point or situation of stale might arise for a problem solver. Always explain with clarity what is the problem in a faulty interaction by the problem solver. Let the problem solver ask for the degree of feedback he might be in need of. But also, and of course, trust he will have a preference for non spoilering feedback and do your best to provide such.
2. **brake on through to the other side**: when solving problems and interacting with the system, problem solvers should grow autonomous and get the desire and competence to become problem makers on their own. In fact, this will be the true mark on how much they have learned and grown. And teaching is so much more rewarding when collaboration arises.
3. **didactic projects articulated into problems** might be better than single problems. Consider going for them when a problems begins to explode with too many services and variations.
5. **sharing and collaborating** on these didactic projects might be highly motivating and rewarding for teachers and an occasion to brake isolation.
6. **your students might actually learn more if you involve them as collaborators** and this might help to solve many problems and deviations of our school systems. 
7. **no installation should be required from problem solvers in the early grades of school**. Didactic toys running in browsers are more than enough to stimulate various competences and deliver a wide range of teachings. And kids also have a lot to play with their bodies and other dimensions. Outliers can always move to materials designed for older kids.    

![image](https://raw.githubusercontent.com/wiki/romeorizzi/TALight/figs/maria-montessory-sociality.jpeg)


We suggest you to consider sharing your repos with collaborators (and consider having your students among them). This might allow for better and new opportunities and energies to come to life. You can collaborate with teachers spread elsewhere in your country but committed to the same topic. This opens the possibility to really join the forces for the design of joint didactic projects and programs and the realization of didactic curricular material.
As for your students, collaborating to the realization of a problem will not only add learning opportunities in depth and in width, but also add meaning, involvement, and participation.

When you have a full installation and launch the `rtald` daemon on a problem collection placed on your local machine then your possibility to test everything will be enanched. Not only you can now test your bots in local before confronting them with the services in the cloud, but now you can also watch them more closely when both ends of this interaction sit on your local machine. Now you can modify also the service server programs by the problem maker and add prints to debug the communication protocol, or even adapt it as you prefer.
This extra freedom in experimenting is also a precious opportunity to get under the hood by doing and has the further benefit to facilitate the transition from problem solver to problem maker. Making is the best and ultimate way of learning and can also offer opportunities for real projects that turn the evaluation from an artificial and frustrating to a stimulating and really inclusive experience. In the next section we will see how the problems can be fully accessed in the backstage. The problem collection is a public git repo. To follow us there you will need to set up `git` on your machine. If you did not already have `git`, go to [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)

## How to create a problem

Clearly, problem making is an art. More than we can say is already in your hearth and passion. Our only intention here in this section is to smooth your way to acquire our tools.

To make a problem you have to:

1. start from a competence you want to transmit, think about it closely decompose it or characterize it as you can, see if you can pose challenges that ask for the various subcomptences, make them alive, and offer a path to go deep into them.

2. compose a document containing the statement of the problem, and think of services that could support, guide, stimulate the problem solver in the explorations activities that he should be facing in working on the problem. Facilitate him on some difficult passages but always avid spoilering.

3. allow the problem solver to set the feedback levels he needs: never give more feedback than strictly required not to spoiler the problem. Always give enough feedback options so that the problem solver is never left alone.


4. also allow the problem solver to set its own goals by offering a quit diverse set of goal options. Use some of the goals to force the problem solver to take certain routes or approaches that might be unnatural to him at first (interactive services offer you many opportunities to do so).

5. summarize these services into the meta.yaml file in the root of the folder of the problem.

If you lounch:

```t
tree ~/TALight/example_problems/tutorial/sum 
```
you will discover the main directories usually comprising the problem folder.
These are:

1. `statement`  is the folder were we keep the statement which can be in any format you might prefer (.txt, .tex, .pdf, .doc, .mp4, .mov, ...) and produced with your preferred tools. This folder can contain docs in various languages, and also multimedia.    

2. `services` is the folder were we organize and obtain the executable codes providing the services. It usually contains one subdirectory for every service.
    In the examples of the tutorial at the next level we have directories for various languages since we want to show to the problem maker that and how he can use the programming language he prefers. There is no need to write more than one code for a same language. One single code in a language of your choice will serve all students (irrespectively of the programming languages they use, if any).

3. `meta.yaml` contains a list of the services with information on the executable to call to satisfy a request and on the possible parameters for these calls.
It is a good idea to begin compiling this file while organizing the statement and taking decision on the problm you want to propose and its services.
The incormation here collected is what is returned by commands like

```t
rtal list morra -v
```

Please, compare the output of this command and what written in the file `meta.yaml`.
Also, try to modify some f its line, like for example substituting
the lines
```t
  sum_and_difference:
    evaluator: [services/sum_and_difference/python/advanced/sum_and_difference_server.py]
```
with the lines
```t
  sum_and_difference:
    evaluator: [services/sum_and_difference/python/simple/sum_and_difference_server.py]
```
in the `~/TALight/example_problems/tutorial/sum/meta.yaml` file 

This should allow you to test the simpler versions of codes that serve the intended service. See how simple serving a problem can be before entering in the (only superficial) obfuscations coming with colored outputting and multilingual support.
As you can see, both for problem `sum` and for problem `morra` all services are implemented both in a simple and in an advanced manner. Starting from the simple and then looking at the advanced should help your way through to all the little proficiency needed on the technical level, and ready to express yourself on the creative side of problem making.

There is also a service for checking whether a `meta.yaml` file is fit:

```t
rtalc ~/TALight/example_problems/tutorial/sum
```
it should out no line of error since/when this file is ok. The path it takes as argument is the path of the folder containing the `meta.yaml` file organizing the services of the problem.


# More stuff


You should consider offering the services for a problem from an internet server when your aim is to manage a competition, scouting selection, exam, or you want to offer a challenge through the internet with some control on the flow of information (for example when with your problems you want to instruct a client to the use of a product). Or possibly when you want to offer a very user friendly and attractive service.

When creating a problem and designing, implementing and experimenting its services within `TALight` you do not need to offer these services online through an internet server. You can experiment them in local and share them by other means with other problem solvers or makers and collaborators to that project. Each of these recipients will have the possibility to make them alive in local with the open source `TALight` platform.
In good conclusion, you need to deploy on the internet only to offer a service on the web for problems where some services to the problem solver require pieces that for some reason you do not want to make public. Though the example problems are fully public (you download them as a whole with this repo), still their directory structure is organized as they were not. In the public directory of a problem it is customary to place links to all the materials of the problem that can be made public without spoilering in any way the problem (as for its intended use). 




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
