On this page, the overall project structure of the MOM-CA source code project is described. The figure shows how the MOM-CA source project looks like after you have installed MOM-CA successfully.

![Java Perspective](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-java-perspective.gif)

### my/betterFORM

[betterFORM](http://betterform.de/) is an XForms processor bundled with the [eXist Native XML database](http://exist-db.org/). Normally, the betterFORM XForms processor is just _used_ in MOM-CA for user interface development. The cooperation project [Virtuelles deutsches Urkundennetzwerk](http://www.vdu.uni-koeln.de), above that, implemented a betterFORM _extension_ for MOM-CA, namely an XForms control for XML Mixed Content edition. The code is located in [my/betterFORM](../tree/master/my/betterFORM). See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to compile and integrate a custom betterFORM version into MOM-CA.

### my/eXist/extensions/module/src<br/>my/eXist/src

MOM-CA uses and in some parts extends and patches the [eXist application server](http://exist-db.org/). The source code extending or patching eXist is located under [my/eXist](../tree/master/my/eXist). eXist provides an [interface to write custom XQuery modules](http://exist-db.org/exist/apps/doc/xquery.xml#modules) with which one can extend the standard XQuery function-set and the [eXist-specific XQuery function-set](http://exist-db.org/exist/apps/fundocs/browse.html?extensions=true). Following this interface, MOM-CA implements two new XQuery modules:

* an [XQuery Excel module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/excel) for the conversion of Excel sheets into XML
* an [XQuery minify module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/minify) to minify JavaScript and CSS resources

Besides these two new modules, there are patches and extensions implemented for some existing eXist XQuery modules:

* the [eXist SQL module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/sql) is extended with the possibility to dynamically load an SQL driver
* the [eXist XSL-FO module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/xslfo) is extended with a server-side font cache machanism
* the [eXist image module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/image) has some fixes related to the image cropping feature

Two eXist core XQuery modules are patched as well:
* the [eXist text XQuery module](../tree/master/my/eXist/src/org/exist/xquery/functions/text) is extended with a function to compute text differences. The function forms the basis for the XML version difference tool.
* the [eXist validation XQuery module](../tree/master/my/eXist/src/org/exist/xquery/functions/validation) is extended with a custom XRX XML validation error handler for user-friendly validation reports.

See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to compile custom eXist code into a MOM-CA instance.

### my/XRX/src/core<br/>my/XRX/src/mom

The [my/XRX/src/core](../tree/master/my/XRX/src/core) and [my/XRX/src/mom](../tree/master/my/XRX/src/mom) directories contain the XRX source code of the MOM-CA platform, the most important part of the MOM-CA code project.

See the section [XRX++ Development](./Home) for detailed information about the XRX project structure.

See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to compile and deploy XRX source code into a MOM-CA instance.

### my/XRX/res/jssaxparser<br/>my/XRX/res/jquery<br/>my/XRX/res/codemirror<br/>my/XRX/res/xml

The [my/XRX/res directory](../tree/master/my/XRX/res) contains external JavaScript libraries such as [jssaxparser](https://code.google.com/p/jssaxparser/), [jQuery UI](https://jqueryui.com/) or [codemirror](http://codemirror.net/). The external JavaScript libraries are patched with the code below the [my/XRX/res](../tree/master/my/XRX/res) directory during installation and afterwards they are deployed into the eXist database. JavaScript is mainly used for client-side features that cannot be implemented with the XForms language.

### my/XRX/system

The [my/XRX/system](../tree/master/my/XRX/system) directory contains database index configuration files important for the eXist database to perform well with MOM-CA's large XML data collections. See the [eXist index configuration guide](http://exist-db.org/exist/apps/doc/indexing.xml) for detailed information.

See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to deploy the index files into a MOM-CA instance.

### build

The [build](../tree/master/build) directory contains the build system for the MOM-CA platform, which is based on [Apache Ant](http://ant.apache.org/).
