The XRX system uses inheritance for a certain amount of widgets.
One of the most important widgets is the [charter.widget.xml](https://github.com/icaruseu/mom-ca/blob/master/my/XRX/src/mom/app/charter/widget/charter.widget.xml). This widget uses betterforms and has the parameter `xformsflag = true`. Unfortunately, this parameter is essential for using and loading betterforms. 
Thats the point for the css and error issues.
For now, after compiling, you have to edit the compiled widget e.g. `/db/XRX.live/mom/app/collection/widget/collection.widget.xml` and change the parm `<xrx:xformsflag>true</xrx:xformsflag>` to false.

In the future, the compiler has to ignore the `xrx:processor`-instruction from the inherited widget.