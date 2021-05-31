XRX++ is an additional code abstraction layer sitting in front of XRX offering a variety of extra concepts and features for XRX development such as conventions for better code modularity, an [inheritance concept](./XRX-plus-plus--Inheritance) to optimize code reusage, a common [internationalization concept](i18n) working accross XML technologies, a compression service for JavaScript and CSS files ...

# XRX++ objects
XRX++ uses a schema of objects extending the general XRX concepts. It is described in a [XSD-Schema](https://github.com/icaruseu/mom-ca/blob/master/my/XRX/src/core/app/xrx/xsd/xrx.xsd) which is part of the XRX++-core. It defines the following XRX++ objects:

* [app](XRX-plus-plus-app)
* [css](XRX-plus-plus-css)
* [portal](XRX-plus-plus-portal)
* [service](xrx-plus-plus-service)
* [widget](xrx-plus-plus-widget)
* xsd
* jss
* [template](xrx-plus-plus-template)
* ... to be continued ...

Additionally XRX++ contains elements for
* [internationalisation/localisation](i18n) (i18n): `xrx:key`, `xrx:text` (the text displayed), `xrx:default` (the text displayed if there is no language specific `xrx:text`).
* [authentication](./MOM-CA:-Authentication)
* ... to be continued ...

All main XRX++ objects can have the following properties:

* `xrx:id` (following the rules of the [atom:id](atom-id))
* `xrx:inherits` or `xrx:implements` (see [XRX ++ Inheritance](XRX-plus-plus--Inheritance))
* `xrx:title`
* `xrx:subtitle`
* `xrx:description` (it is strongly recommended to document the taks your code should fulfill, the properties, and methods of the current obejct in this section)
* `xrx:author` (obligatory)
* `xrx:licence` (obligatory) (see [licence](licence))
* `xrx:constructor`
* `xrx:variables`

# XRX ++ inheritance
XRX++ objects can inherit properties. For more details see [XRX ++ Inheritance](XRX-plus-plus--Inheritance)

# XRX ++ compilation
... creates the `MOM-CA.live` collection in which the extended code from the definitions in `src` is written. You can find the source code for the compilation process in [build/compiler.xql](https://github.com/icaruseu/mom-ca/blob/master/build/compiler.xql). 

[How to use the compiler](./Compiling-and-Deploying-Source-Code) ...