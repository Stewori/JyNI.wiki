This page is largely based on [Issue 10](https://github.com/Stewori/JyNI/issues/10). This guide is most helpful for setting up an eclipse environment on linux but if you have built a working development environment in any other IDE or OS, please add relevant information to this page.

# Obtaining the relevant projects
Before doing anything else it is worth making a specific folder which will contain all the git repo's connected to this project; in a terminal navigate to where you want this folder to be located and run the command `mkdir JyNI-Project`, then `cd JyNI-Project`.

At this point you need to find the url's for all the relevant git repos. At a minimum you will need the JyNI repo, a jython jar and a pyconfig.h but it is recommended that you have the full jython project and full CPython project(v2.7.15) so that you can debug more effectively and make changes to jython where needed. If you wish to improve numpy support you should also have the numpy repo. To clone all these git repositories, type the following commands:
```
git clone https://github.com/Stewori/JyNI.git
git clone https://github.com/jythontools/jython.git
git clone https://github.com/python/cpython.git --branch v2.7.15
git clone https://github.com/numpy/numpy.git
```

# Build the projects
// TODO make this section better
Jython - ant build
JyNI - edit makefile then make
numpy - unknown
Python - N/A

# Import projects into IDE
// TODO explain importing Python project (This is dependant on building I think)
Open eclipse and set up a workspace, it can be helpful to put this inside JyNI-Project to keep everything together, then from the menu, click: Window->ShowView->Other->Git->Git Repositories->Open. In the Git Repositories, click Add an existing local Git Repository to this view. Then select the JyNI-Project directory and tick the "Look for nested Repositories" box, now select all the repositories and click finish.

You should install the C/C++ and PyDev plugins before importing any of the projects, if the plugins are not installed already, do this now.

Now you should see all the repositories in the Git Repositories section of eclipse. Using the drop down arrows look into the repositories, then right click on each of the folders listed below and click import projects... Each of these projects will need to be configured with the correct nature for their language(given after the -).

* JyNI/Working Tree/DemoExtension - C
* JyNI/Working Tree/JyNI-C - C
* JyNI/Working Tree/JyNI-Demo - Python
* JyNI/Working Tree/JyNI-Java - Java
* JyNI/Working Tree/JyNI-Lib - Python
* JyNI/Working Tree/JyNI-Loader - C
* jython/Working Tree - Java
* numpy/Working Tree/numpy - Python

If you don't add the correct natures to the Python and C projects as you import them, the natures can be added after the fact by right clicking on the project and selecting the following:
C: New->Other->C/C++->Convert to a C/C++ Project (Adds C/C++ Nature)
Python: PyDev->Set as PyDev Project
 
# Set up debug and run configurations
// TODO write

# Notes
It is worth noting that in debug mode there are additional errors that will occur due to timing being thrown off. There is an issue (2517) in jython which explains some of this.
