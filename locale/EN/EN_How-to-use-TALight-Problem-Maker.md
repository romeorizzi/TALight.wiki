## HOW TO USE TALIGHT: PROBLEM MAKER

**A problem maker is whom aspires to transmit a competence. It might be either an employer, or a trainer, or a teacher, or a senior trainee or student. If you want to try yourself as a problem maker then you are at right place!**

The prerequisites are:
* you have already made a full installation of TALlight on your local machine;

* you have already played with some TALight problems as a problem slver, so that you have a first idea on what these problems might be about.



We suggest you to consider sharing your repos with collaborators (and consider having your students among them). This might allow for better and new opportunities and energies to come to life. You can collaborate with teachers spread elsewhere in your country but committed to the same topic. This opens the possibility to really join the forces for the design of joint didactic projects and programs and the realization of didactic curricular material.

Publishing a problem collection on a repo might empower the learning experience and enrich the learning opportunity. In particular, your possibility to test everything in local will be enanched. Not only you can now test your bots in local before sending them to the services in the cloud, but now you can also watch them more closely when both ends of this interaction sit on your local machine. Now you can also modify them and add prints to debug the communication protocol that the problem has defined for them to act within.
All this added possibility to experiment is a precious opportunity to get under the hood by doing and has the further benefit to facilitate the transition from problem solver to problem maker. Making is the best and ultimate way of learning and can also offer opportunities for real projects that turn the evaluation from an artificial and frustrating to a stimulating and really inclusive experience. In the next section we will see how the problems can be fully accessed in the backstage. The problem collection is a public git repo. To follow us there you will need to set up `git` on your machine. If you did not already have `git`, go to [TALight Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)

Clearly, problem making is an art. More than we can say is already in your hearth and passion. Our only intention here in this section is to smooth your way to acquire our tools.

Take a problem you have to:

1. think about the competence you want to transmit and see if you can pose challenges that make it alive and try to go deep on it.

2. compose a document containing the statement of the problem, and think of services that could support, guide, stimulate the problem solver.

3. summarize these services into the meta.yaml file in the root of the folder of the problem.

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

### Directions:

* [TALight - GitHub repo](https://github.com/romeorizzi/TALight)
* [TALight - Wiki Home](https://github.com/romeorizzi/TALight/wiki/EN_Home)
* [What is TALight - general introduction](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Introduction)
* [TALight on Browser: replit](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Browser-replit)
* [TALight on your PC: Installation](https://github.com/romeorizzi/TALight/wiki/EN_TALight-Installation)
  * [Installation on Unix Based (Linux, Mac OS, ..)](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Unix-Based)
  * [Installation on Windows](https://github.com/romeorizzi/TALight/wiki/EN_Installation-on-Windows)
* [How to use TALight](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight)
  * [Problem Solver](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight-Problem-Solver)
  * [Problem Maker](https://github.com/romeorizzi/TALight/wiki/EN_How-to-use-TALight-Problem-Maker)
