The MOM-CA software offers a central [ant build file](../blob/master/build.xml) to compile and deploy all kinds of source code into a MOM-CA installation with the help of a Linux console. For XRX application development with XQuery, XForms and other XML technologies, the _Compiling and Deploying XRX++ Code_ section and the _Deploying eXist Index Configuration Files_ section are relevant. The sections _Compiling betterFORM Extensions_ and _Compiling eXist Extensions_ are only relevant for developers that contribute Java code for the eXist application server. In the following it is assumed that your Linux terminal points to a MOM-CA installation, e.g. to _/home/jochen/XRX/mom.XRX_.

# Common Ant Tasks

Get an overview of all possible ant tasks with:

`ant -projecthelp`

Install a fresh MOM-CA server (**the MOM-CA server must be stopped before running this task!**):

`ant install`

Start the server with:

`ant start`

Restart the server with:

`ant restart`

Stop the server with:

`ant stop`

# Compiling betterFORM Extensions

The betterFORM XForms processor is a [separate code project](https://github.com/betterFORM/betterFORM) that is bundled as a single *.jar file to run inside the eXist application server. Normally, the betterFORM bundle is just used. It is possible to integrate betterFORM extensions into the MOM-CA server, however. For betterFORM development in MOM-CA, the following ant tasks are available:

Download the betterFORM source code into your local MOM-CA installation:

`ant download-betterform`

Compile an exploded version of betterFORM with all debug information available, which is useful during development:

`ant compile-betterform-exploded`

Compile a betterFORM bundle, i.e. a single betterFORM *.jar file, which is ready for production:

`ant compile-betterform`

**The betterform.jar is compiled into your _local_ eXist installation at first, namely to _localhost/extensions/betterform/main/lib/_. If you want to provide your betterform.jar for the public Git repository as a default for all MOM-CA installations, you have to manually copy the betterform.jar file into the [my/eXist/extensions/betterform/main/lib](../tree/master/my/eXist/extensions/betterform/main/lib) directory.**

# Compiling eXist Extensions
The eXist application server is a modular software system offering a variety of extension possibilities. The MOM-CA software implements [some new XQuery modules and some extensions for existing eXist XQuery modules](./Project-Structure) for the eXist application server. To compile custom eXist extensions into a MOM-CA installtion, the following ant task can be used:

`ant compile-exist`

**The MOM-CA server must be manually stopped before running the `ant compile-exist` task and must be started again after the ant task has finished!**

# Compiling and Deploying XRX++ Code
The development of XRX source code, like Java or JavaScript, takes place on the Linux file system in a usual way to benefit from the advantages of a Git repository for collaborative development, for example. Although the XRX source code is _developed_ on the file system, it _runs_ from inside the eXist application server, i.e. from inside the eXist Native XML Database. Thus, all modified XRX source code files have to be deployed into the eXist database at first to see the modifications in action.

The XRX architecture is a relatively new web architecture and is at the moment not used for larger collaborative platforms normally but only for smaller and simple web applications consisting of not more than five to ten HTML pages and server-side XQuery services or so. Since MOM-CA became a more and more large XRX platform within the last years, the XRX architecture needed extensions in some respects. Also, there was the need to use MOM-CA not only as a standalone collaborative archival platform but also as a framework for collaborative archival platforms in general that can be reused by other projects.

The extensions making the XRX architecture useful for larger web platforms like MOM-CA and the extensions making MOM-CA an XRX framework for collaborative archival platforms in general are called XRX++. XRX++ is an additional code abstraction layer sitting in front of XRX offering a variety of extra concepts and features for XRX development such as conventions for better code modularity, an inheritance concept to optimize code reusage, a common internationalization concept working accross XML technologies, a compression service for JavaScript and CSS files, and so on. The creation of XRX++ is the work of Jochen Graf (Univ. Cologne). The documentation on XRX++ is continously growing [here](XRX-plus-plus-Concepts).

To deploy XRX code and to compile XRX++ code into standard XRX code in one step, the following ant tasks are available:

The most important task in daily development is to deploy and compile one single XRX application into the application server. If you are working on the XRX application named 'collection', for example, you would use the following command:

`ant compile-xrx-app -Dapp=collection`

Sometimes it is useful to work on more than one application at the same time. A list of applications, e.g. 'collection' and 'fond', can be deployed with the following command:

`ant compile-xrx-app -Dapp=collection,fond`

Deploy and compile the whole XRX++ platform with:<br/>
Warning: Does not include Changes on every File in the /res/-Folder!<br/>
`ant compile-xrx-project`

Remove the whole XRX++ platform from the eXist application server with:

`ant clean-xrx`

**It is to note that the XRX++ deployment and compilation mechanism does not automatically keep track on deleted source files! If you have deleted a source file on the file system, the file still remains inside the application server after deployment. In order to completely delete files from the application server, execute the following two ant tasks one after the other:**

`ant clean-xrx`

`ant compile-xrx-project`

# Deploying eXist Index Configuration Files

The [my/XRX/system](../tree/master/my/XRX/system) directory contains index configuration files for the eXist database that make a MOM-CA server installation run with good performance in consideration of the large XML data collections. Deploy the configuration files with the following command:

`ant deploy-exist-xconf`

**To make the new index configuration effective, the MOM-CA database must be reindexed! See the [eXist index configuration guide](http://exist-db.org/exist/apps/doc/indexing.xml) for more information.**
