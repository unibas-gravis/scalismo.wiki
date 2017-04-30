We assume that you have ```sbt``` already installed. If not, please follow the instructions given [here](http://www.scala-sbt.org/release/tutorial/Setup.html).

### Using the [seed project](https://github.com/unibas-gravis/activator-scalismo-seed)
The easiest way to create a project making use of Scalismo is then to clone this [seed project](https://github.com/unibas-gravis/activator-scalismo-seed).

This provides you with a minimal skeleton project containing all the necessary configuration such that you can start coding your application on top of Scalismo.

### Creating an sbt project from scratch
Follow these instructions if you wish to start your sbt project from scratch instead of using the seed project.

Create a file ```build.sbt``` and paste the following build definition:
```sbt
organization  := "ch.unibas.cs.gravis"

version       := "0.1"

name := "scalismo-quickstart"

scalaVersion  := "2.11.7"

resolvers += Resolver.bintrayRepo("unibas-gravis", "maven")

libraryDependencies ++=
  Seq( 
            "ch.unibas.cs.gravis" %% "scalismo" % "0.15.0",
            "ch.unibas.cs.gravis" % "scalismo-native-all" % "4.0.0",
            "ch.unibas.cs.gravis" %% "scalismo-ui" % "0.11.0"
  )
```

Note that Scalismo works best together with a GUI toolkit, [Scalismo-ui](https://github.com/unibas-gravis/scalismo-ui), which allows you to quickly visualize shapes and shape models. 

Running ```sbt``` in this folder will setup the scalismo project as well as the graphical environment (called scalismo-ui).

## Quick tour of Scalismo

For a quick tour of Scalismo's capabilities, follow this [quickstart](https://github.com/unibas-gravis/scalismo/wiki/quickstart) guide that will guide you through the task of creating shape models using Gaussian processes, and fitting this model to a mesh using Scalismo's registration framework. 