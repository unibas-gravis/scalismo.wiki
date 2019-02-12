Scalismo Lab is a convenient choice when starting to develop in Scalismo for many reasons: 

1. Easy to setup: simply download, run and you're good to go
2. Focus on concepts: you can immediately start reading and manipulating your data, without having to worry about classes, main methods, imports, etc... 

However, if your scripts start to be of a certain size, then you should consider scaling up and write a proper Scala application, which uses Scalismo as a library.

This has many advantages: 

1. You can work in a proper IDE: this provides you with many editor functionalities that Scalismo Lab is not designed to provide
2. Your application can scale up in complexity and make use of the structure provided by the Scala programming language (classes, inheritance, namespaces etc...)
3. The developed applications can be launched as a standalone application and be deployed as an executable jar, a web-service, etc...

To port the scripts that you developed in Scalismo Lab to a Scalismo application, you need to:

1. Setup a Scala project that makes use of Scalismo as library. Details of this process are described on [this page](https://github.com/unibas-gravis/scalismo/wiki/Setup-a-project-using-Scalismo).
2. Adapt your Scalismo Lab scripts to fit the newest version of Scalismo.

To help you with the transition, we have ported all the tutorials from ScalismoLab to the latest Scalismo version. You can find them on this [page](https://unibas-gravis.github.io/scalismo-tutorial). Together with the [API doc](http://unibas-gravis.github.io/scalismo/latest/api/index.html#scalismo.package), this should make it easy to port your existing script and to get you started writing real applications. 

In case you have any questions regarding Scalismo, don't hesitate to post them to our [Mailing List](https://groups.google.com/forum/#!forum/scalismo).
