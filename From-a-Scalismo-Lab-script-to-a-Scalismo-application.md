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

To turn code written in Scalismo Lab into a standalone Scalismo application, two main aspects need to be taken into account:

1. The code needs to be adapted from a scripting environment to an IDE one (classes, methods, imports etc..)

2. As the Scalismo Lab tutorials are accompanied with video tutorials, the presented code is based on a fixed, and therefore **old**, version of Scalismo that is v0.10. The latest stable release of Scalismo, that is v0.15, comes of course with a few breaking changes that need to be taken care of.

We will see how to tackle both of these points in the rest of the document.

To do so, let us adapt the following script code, that is simply the entirety of the executed code when following the [tutorial in Scalismo Lab: shape completion using Gaussian Process regression (full track)](https://www.futurelearn.com/courses/statistical-shape-modelling/1/steps/55128) (for the details of what the different code parts mean/do, please refer to the tutorial):

```scala

val noseless = MeshIO.readMesh(new File("datasets/noseless.stl")).get
show(noseless,"noseless")

val littleModel = StatismoIO.readStatismoMeshModel(new File("datasets/model.h5")).get

show(littleModel, "littleModel")

val zeroMean = VectorField(RealSpace[_3D], (pt:Point[_3D]) => Vector(0,0,0))
val scalarValuedKernel = GaussianKernel[_3D](30) * 10 

case class XmirroredKernel(ker : PDKernel[_3D]) extends PDKernel[_3D] {
  override def domain = RealSpace[_3D]
  override def k(x: Point[_3D], y: Point[_3D]) = ker(Point(x(0) * -1f ,x(1), x(2)), y)
}

def SymmetrizeKernel(ker : PDKernel[_3D]) : MatrixValuedPDKernel[_3D,_3D] = {
   val xmirrored = XmirroredKernel(ker)
   val k1 = DiagonalKernel(ker) 
   val k2 = DiagonalKernel(xmirrored * -1f, xmirrored, xmirrored)  
   k1 + k2
}

val sim = SymmetrizeKernel(scalarValuedKernel)

val gp = GaussianProcess(zeroMean, sim)

val model = StatisticalMeshModel.augmentModel(littleModel, gp, 50)
show(model, "model")
remove("littleModel")

val lms = LandmarkIO.readLandmarksJson[_3D](new File("datasets/noseFittingLandmarks.json")).get
addLandmarksTo(lms, "noseless")

// execute this only if you were unable to click the landmarks
val lm = LandmarkIO.readLandmarksJson[_3D](new File("datasets/noseFittingModelLms.json")).get
addLandmarksTo(lm,"model")

val modelPts : Seq[Point[_3D]] = getLandmarksOf("model").get.map{lm => lm.point}
val noselessPts = getLandmarksOf("noseless").get.map{lm => lm.point}

val littleNoise = NDimensionalNormalDistribution(Vector(0,0,0), SquareMatrix((0.5f,0,0), (0,0.5f,0), (0,0,0.5f)))

val trainingData = (modelPts zip noselessPts).map{ case (mPt, nPt) => 
  (model.mean.findClosestPoint(mPt).id, nPt, littleNoise)
}

val posterior = model.posterior(trainingData.toIndexedSeq)
show(posterior, "posterior")

val modelLMs = LandmarkIO.readLandmarksJson[_3D](new File("datasets/modelLandmarks.json")).get
addLandmarksTo( modelLMs, "model")

val noselessLMs = LandmarkIO.readLandmarksJson[_3D](new File("datasets/noselessLandmarks.json")).get
addLandmarksTo( noselessLMs, "noseless")

val modelLandmarks = getLandmarksOf("model").get
val noselessLandmarks = getLandmarksOf("noseless").get

val trainingData = (modelLandmarks zip noselessLandmarks).map{ case (mLm, nLm) => 
  (model.mean.findClosestPoint(mLm.point).id, nLm.point, littleNoise)
}

val betterPosterior = model.posterior(trainingData.toIndexedSeq)
show(betterPosterior, "betterPosterior")

val nosePtIDs = model.referenceMesh.pointIds.filter { id => 
  (model.referenceMesh.point(id) - model.referenceMesh.point(PointId(8152))).norm <= 42
}

val posteriorNoseModel = betterPosterior.marginal(nosePtIDs.toIndexedSeq)
show(posteriorNoseModel, "posteriorNoseModel")
```

When turned into a standalone application, this code now  looks like this: 

#### [Standalone shape completion tutorial](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c)

For an overview of the necessary changes, you can have a look at this git diff view, showing the original script on the left and the updated standalone application on the right (removed code highlighted in red, added code in green):

#### [Necessary code updates](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c/revisions)

Let us now examine step by step the necessary changes:

* **package**:  code in a Scala project is stored it in a .scala file under *src/main/scala/* in your newly created project.
 If you declare it under a package [as in this example](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L1), then the directory structure should reflect this. (see for example the path to this [simple application](https://github.com/unibas-gravis/activator-scalismo-seed/blob/master/src/main/scala/com/example/ExampleApp.scala) in the minimal scalismo seed project). 


* **imports**:
 when using a class or method in Scala, the used element needs to be in the name scope. Therefore to use the methods of the MeshIO object, we
need to import it first.
When loading Scalismo Lab, many imports are priorly done for you such that you can immediately call the most frequently used Scalismo objects and methods. Therefore, when writing your own object or class, make sure to import the elements you use, [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L3-L14). This said, most modern Scala IDEs offer the functionality of handling the imports for you. 

* **object and main method**: standalone applications in Scala have a *main* method as part of a Scala object, [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L16-L18).


* **scalismo.initialize()**: Scalismo relies on a few native libraries (HDF5, VTK) that need to be initialized to work properly. In Scalismo Lab, this call is done for you at startup.
Therefore, when writing your own Scalismo application, make sure to include [this call](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L21) at the very beginning of your application.

*  **variable names can be used only once**: when Scala code is interpreted, it is allowed to redefine a variable with the same name repeatedly. This is however not allowed for compiled code. Therefore, please make sure to rename the re-declared variables [as we did here for the already declared *trainingData* variable](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L97)

* **show() and other interactions with the UI**: contrarily to Scalismo Lab, Scalismo applications are not necessarily graphical applications (a registration web service for example) and do not require a GUI by default. Therefore, to launch a 3D scene GUI similar to the one integrated in Scalismo lab, you need to create a variable of type *ScalismoUI* [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L22). Once that variable created, all the interaction with the GUI goes via that variable. In the example above, the simple Scalismo Lab call:
    ```scala
    show(mesh, "face")
    ```
    turns into:
    ```scala
    ui.show(mesh, "face")
    ```
    
   + **UI groups**: this newly introduced concept in Scalismo UI allows to group scalismo objects (Triangle meshes, landmarks, ..) together such that transformations, be they from a shape model or not, can be applied to all objects simultaneously. Once the group created, an object can be added to it by indicating the group as the first parameter of the *show* method [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L26-L27)
   
   + **UI object views**:  this newly introduced concept in Scalismo UI allows to control visual properties such as color, opacity etc.. of visualized items. Object views are obtained as a result of the *show* call. Visual properties can then be accessed and modified via methods of the object views [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L27-L28).

  + **removing elements from the scene**: the *remove* method in Scalismo Lab is replaced by a method call on the object view that you wish to be removed, [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L62). Not that if your goal is simply to make objects invisible, then instead of removing them, a new functionality allows you to programmatically change their visibility:
  
   ```scala
   littleModelView.meshView.visible = Viewport.none
    ```

  + **adding and getting landmarks**: the *addLandmarksTo()* and *getLandmarksOf()* methods no longer exist in new versions of Scalismo UI. To add landmarks to a group, we simply call the *show* method [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L66). In order to retrieve clicked landmarks from the scene, we simply use the *filter* method [as we do here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L73-L74). This allows us to request all the objects belonging to the model group, that are of type LandmarkView. Once we have retrieved all Landmark views (allowing to change visual properties), we can obtain the corresponding landmark by requesting the *landmark* property of the view.

* **Gaussian process classes have been generalized**: the Gaussian process concepts in newer versions of Scalismo have been modified to allow to model a more general class of functions defined over points than deformation fields (such as color or image features for example). This in turn implies changes on the kernel classes [as we can see here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L44-L46) where the output dimensionality of the Kernels is no longer required to be lower or equal to 3, but can be of any arbitrary size. In this example case, the *MatrixValuedKernel* class no longer requires to specify the output dimensionality, while the *DiagonalKernel* constructor requires us to do so.

* **NDimensionalNormalDistribution** class has been deprecated in favor of the **MultivariateNormalDistribution** [as you can see here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L78).

* **TriangleMesh classes have been refactored:**  TriangleMeshes used to be a descendant of the *StructuredPointsDomain* class and therefore exposed methods such as *findClosestPoint*. This is no longer the case in newer versions of Scalismo. Instead, TriangleMeshes now ship with a domain (called *pointSet*) that is the one exposing such methods [as can be seen here](https://gist.github.com/Ghazi-Bouabene/093df6661ead6d5948cee83113e71e3c#file-shapecompletiontutorial-scala-L81).


Note that this document does not cover all breaking API changes between v0.10 and v0.15, but rather focuses on the most important ones. To be able to resolve breaking changes not listed here, please make sure to:

* Check the API doc: 
  - [for the latest Scalismo version](http://unibas-gravis.github.io/scalismo/latest/api/index.html#scalismo.package)
  - [for Scalismo v0.10.0](http://unibas-gravis.github.io/scalismo/0.10/api/index.html#scalismo.package)

* Post your question on the [Scalismo Google Group](https://groups.google.com/forum/#!forum/scalismo)

 <iframe src="http://www.w3schools.com"></iframe> 
