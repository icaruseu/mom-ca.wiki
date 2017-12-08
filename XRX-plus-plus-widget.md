A "widget" defines a part of the application visible to the user.

The XRX++-widget returns a HTML fragment. The HTML fragment to be returned is defined in `xrx:view`. `xrx:view` can 
* contain explicit HTML, 
* refer to 
  * definitions of html-divisions (`xrx:divs`), 
  * XRX++-embedded widgets (`xrx:subwidget`), or 
  * a XRX++-template.
The necessary CSS and JavaScript can be coded explicitely or imported via a reference to XRX++ CSS and XRX++ JavaScript objects (`xrx:csss` resp. `xrx:jss`).

`xrx:variables` defines the locally defined variables. `xrx:constructor` defines parameters to be passed to the widget.

It can have to modes:
* main widget: The returned HTML will be inserted into the [XRX++-portal](xrx-plus-plus-portal) referenced in the XRX++-widget.
* embedded widget: The returned HTML will be inserted into another XRX++-widget.

The widget builds its HTML page via the [widget module](https://github.com/icaruseu/mom-ca/blob/master/my/XRX/src/core/app/xrx/widget.xqm#138) which evaluates the references to CSS and JavaScripts defined in the widget and integrates it into the [portal](./XRX-plus-plus-Concepts)

* `xrx:model` defines XForms models which binds input elements to data. The references to the model in the `xrx:view` are handled by BetterForm.


# **TODO**: To be added:

* `xrx:init`
* widgets only with `xrx:div` but no `xrx:view`?
* extend on `xrx:model` in particular how BetterForm is part of the processing.

For further development see 
* [issue #186](/icaruseu/mom-ca/issues/186)

The XRX++-widget is a [XRX++ object](XRX-plus-plus-Concepts)