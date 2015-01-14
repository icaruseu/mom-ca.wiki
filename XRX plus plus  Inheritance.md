xrx++ objects can inherit properties. The `xrx:inherit` element contains the atom:id of the base object. Every property defined in the inheriting object overwrites properties with the same name in the base object.

`xrx:inherit` is evaluated during the compilation (build/compiler.xql) in the `function xrx:inherit` and `xrx:inherited-objects`.

TODO:
* check if valid for every object type.
* check what kind of properties are inherited