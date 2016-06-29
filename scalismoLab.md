# Scalismo Lab and tutorial (for Scalismo version 0.10)

Welcome to Scalismo Lab! In this environment simple Scalismo programming can be done, with no IDE required.

This document will guide you through the installation procedure. 

### Where to get the latest version of the tool: 
Scalismo Lab is available as an executable Java jar (with a dataset), and is downloadable under: 
####[http://shapemodelling.cs.unibas.ch/tutorial.zip](http://shapemodelling.cs.unibas.ch/tutorial.zip).


### How to install and run Scalismo Lab: 
Once the zip is downloaded and unzipped, all that is required to run the tool is a [Java 8 Runtime Environment](https://java.com/en/download/help/download_options.xml).

To run the tool on Windows and Mac:

1. Unzip the downloaded package.
2. Double-click on the scalismoLab.jar file.

On Linux and as an alternative on Windows and Mac, you can also run it in a console (terminal or windows command window): 

    cd path_to_unzipped_directory
    java -jar scalismoLab.jar

That's it !

You should then have a setting with three windows similar to the screenshot below:


[![Scalismo Lab](https://ugc.futurelearn.com/uploads/assets/72/55/72551848-d19b-4a1e-a93d-752eb15f3d4c.png)](https://ugc.futurelearn.com/uploads/assets/c8/91/c89195e2-e9eb-42f4-9ba7-989b7f0e82d6.png)<sup>Figure 1: screenshot Scalismo Lab</sup>


Note that in case you are handling large data files, you might want to increase the amount of memory pre-allocated for the tool, as follows:

    java -Xmx3g -jar scalismoLab.jar

**That's it. You are now all set.** 
If you want to, you can now switch to Scalismo Lab and go through the **Readme** document that will give you more details on the usage of Scalismo Lab. This can be found in the Menu bar -> Documents -> Readme

### Where can I find the tutorial:
All the tutorial documents are directly accessible from within Scalismo Lab under: 
 
Menu bar-> Documents -> Fast track

### Moving from Scalismo Lab to a standalone Scalismo application:
In case you wrote a script in Scalismo Lab that you would like to turn into a standalone Scala application that uses Scalismo as a library, follow the instructions on [this page](From a Scalismo Lab script to a Scalismo application).

### Acknowledgement:
The Scalismo Lab code and result pane make use of the excellent [ScalaInterpreterPane](https://github.com/Sciss/ScalaInterpreterPane) project. Thanks to Hanns Holger Rutz for making it available.