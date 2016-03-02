Scalismo Lab is a convenient choice when starting to develop in Scalismo for many reasons: 

1. Easy to setup: simply download, run and you're good to go
2. Focus on concepts: you can immediately start reading and manipulating your data, without having to worry about classes, main methods, imports, etc... 

However, if your scripts start to be of a certain size, then you should consider scaling up and write a proper Scala application making use of Scalismo as a library. 

This has many advantages: 

1. You can work in a proper IDE: this provides you with many editor functionalities that Scalismo Lab is not designed to provide

2. Your application can scale up in complexity and make use of the structure provided by the Scala programming language (classes, inheritance, name space etc...)

3. The developed applications can be launched as a standalone application and potentially be deployed as an executable jar, a web-service, etc...


To port your scripts, developed in Scalismo Lab to a Scalismo application you need to:

1. Setup a Scala project that makes use of Scalismo as library
2. Slightly adapt your Scalismo Lab scripts to integrate them in the newly created Scala project 

Both of these steps are detailed in the following sections.

## Setup a Scala project using Scalismo:

All the details for setting up a Scala project that uses Scalismo as a library are available on [this page](https://github.com/unibas-gravis/scalismo/wiki/Setup-a-project-using-Scalismo).


## Reusing code written in Scalismo Lab:

All the code that you wrote in Scalismo Lab can be reused in a standalone Scalismo application with a few simple modifications.

The first task is to **define a main method and a main object**.


```scala
package com.example

object ExampleApp {

  def main(args: Array[String]) {

      // Your application code goes here.
  
  }
}
```
and store it in a .scala file under *src/main/scala* in your newly created project (see for example the path to this [simple application](https://github.com/unibas-gravis/activator-scalismo-seed/blob/master/src/main/scala/com/example/ExampleApp.scala) in the minimal scalismo seed project).


Once the main methods created, you can simply plug Scalismo Lab script's code into the main method above.

For example, this simple Scalismo Lab script:  

```scala
// read a mesh from file
val mesh = MeshIO.readMesh(new File("data/facemesh.stl")).get

// display it
show(mesh, "face")
```
turns into:

```scala
package com.example

import scalismo.io.MeshIO
import scalismo.ui.api.SimpleAPI.ScalismoUI
import java.io.File

object ExampleApp {

  def main(args: Array[String]) {
    
    // required to initialize native libraries (VTK, HDF5 ..)
    scalismo.initialize()

    // create a visualization window
    val ui = ScalismoUI()

    // read a mesh from file
    val mesh = MeshIO.readMesh(new File("data/facemesh.stl")).get

    // display it
    ui.show(mesh, "face")
  }
}
```

A few important things are to notice regarding the code above: 

* **imports**: when using a class or method in Scala, the used element needs to be in the name scope. Therefore to use the methods of the MeshIO object, we
need first to import the object as we do above.
When loading Scalismo Lab, many imports are priorly done for you such that you can immediately call the most frequently used Scalismo objects and methods. Therefore, when writing your own object or class, make sure to import the elements you use. This said, most modern Scala IDEs offer the functionality of handling the imports for you.

* **scalismo.initialize()**: as mentioned in the comment above, Scalismo relies on a few native libraries (HDF5, VTK) that need to be initialized to work properly. In Scalismo Lab, this call is done for you at startup.
Therefore, when writing your own Scalismo application, make sure to include this call at the very beginning of your application.

* **show() and other interactions with the UI**: contrarily to Scalismo Lab, Scalismo applications are not necessarily graphical applications (a registration web service for example) and do not require a GUI by default. Therefore, to launch a 3D scene GUI similar to the one integrated in Scalismo lab, you need to create a variable of type *ScalismoUI* as we do above. Once that variable created, all the interaction with the GUI goes via that variable.In the example above, the simple Scalismo Lab call:
    ```scala
    show(mesh, "face")
    ```
    turns into:
    ```scala
    ui.show(mesh, "face")
    ```
    The same holds for other GUI interactions: *getLandmarksOf(..)* becomes *ui.getLandmarksOf(..)*, etc.

That's it! Apart from these few conversion details, all the rest of the code should work without any need for change.