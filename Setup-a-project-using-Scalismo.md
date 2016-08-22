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

resolvers ++= Seq(
          "shapemodelling unibas" at "http://shapemodelling.cs.unibas.ch/repository/public"
          )

libraryDependencies ++=
  Seq( 
            "ch.unibas.cs.gravis" %% "scalismo" % "0.12.+",
            "ch.unibas.cs.gravis" % "scalismo-native-all" % "3.0.+",
            "ch.unibas.cs.gravis" %% "scalismo-ui" % "0.8.+",
            "ch.unibas.cs.gravis" %% "scalismo-ui" % "0.8.+",
            "ch.unibas.cs.gravis" %% "scalismo-sampling" % "0.3.+"
  )
```

Note that Scalismo works best together with a GUI toolkit, scalismo-ui (which is currently not open source), which allows you to quickly visualize shapes and shape models. 

Also, if you want to use the Scalismo-sampling package that implements Markov Chain Monte Carlo abstractions and the Metropolis Hastings algorithm, please make sure to include the scalismo-sampling dependency as above.


Running ```sbt``` in this folder will setup the scalismo project as well as the graphical environment (called scalismo-ui).

## Quick tour of Scalismo

For a quick tour of Scalismo's capabilities, follow this [quickstart](https://github.com/unibas-gravis/scalismo/wiki/quickstart) guide that will guide you through the task of creating shape models using Gaussian processes, and fitting this model to a mesh using Scalismo's registration framework. 