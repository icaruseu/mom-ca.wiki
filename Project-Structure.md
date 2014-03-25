On this page, the most important parts of the MOM-CA source code project are described.

![Java Perspective](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-java-perspective.gif)

### my/betterFORM

[betterFORM](http://betterform.de/) is an XForms processor bundled with the [eXist Native XML database](http://exist-db.org/). Normally, the betterFORM XForms processor is just _used_ in MOM-CA for user interface development. The cooperation project [Virtuelles deutsches Urkundennetzwerk](http://www.vdu.uni-koeln.de), above that, implemented a betterFORM _extension_ for MOM-CA, namely a control for XML Mixed Content edition. The code is located in [my/betterFORM](../tree/master/my/betterFORM). See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to compile and integrate a custom betterFORM version into MOM-CA.

### my/eXist/extensions/module/src<br/>my/eXist/src

MOM-CA uses and in some parts extends and patches the [eXist application server](http://exist-db.org/). The source code extending or patching eXist is located under [my/eXist](../tree/master/my/eXist). eXist provides an [interface to write custom XQuery modules](http://exist-db.org/exist/apps/doc/xquery.xml#modules) with which one can extend the standard XQuery function-set and the eXist XQuery function extensions. Following this interface, MOM-CA implements two new XQuery modules:

* an [XQuery Excel module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/excel) for the conversion of Excel sheets into XML
* an [XQuery minify module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/minify) to minify JavaScript and CSS resources

Besides these two new modules, there are patches and extensions implemented for some existing eXist XQuery modules, also located under [my/eXist/extensions/module/src](../tree/master/my/eXist/extensions/module/src):

* the [eXist SQL module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/sql) is extended with the possibility to dynamically load an SQL driver
* the [eXist XSL-FO module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/xslfo) is extended with a server-side font cache machanism
* the [eXist image module](../tree/master/my/eXist/extensions/modules/src/org/exist/xquery/modules/image) needs some fixes related to the image cropping feature

Two eXist core XQuery modules are patched as well:
* the [eXist text XQuery module](../tree/master/my/eXist/src/org/exist/xquery/functions/text) is extended with a function to compute text differences. The function forms the basis for the XML version difference tool.
* the [eXist validation XQuery module](../tree/master/my/eXist/src/org/exist/xquery/functions/validation) is extended with a custom XRX XML validation error handler for user-friendly validation reports.

See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to compile a custom eXist XQuery module into an eXist instance.

### my/XRX/src/core<br/>my/XRX/src/mom

[my/XRX/src/core](../tree/master/my/XRX/src/core) and [my/XRX/src/mom](../tree/master/my/XRX/src/mom) are the most important directories for XRX development. They contain the source code of the MOM-CA platform.

See the section [XRX++ development](./Home) on how to develop new XRX widgets, XRX services and other XRX components for the MOM-CA platform.

See the [MOM-CA compiling and deployment guide](./Compiling-and-Deploying-Source-Code) on how to compile and deplay XRX source code into an eXist instance.

### my/XRX/res/jssaxparser<br/>my/XRX/res/jquery<br/>my/XRX/res/codemirror<br/>my/XRX/res/xml

### my/XRX/system

### build

### localhost<br/>my<br/>test<br/>wiki