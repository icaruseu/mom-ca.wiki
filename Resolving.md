XRX++ identifies the code to be executed when calling an URL by a resolving meachism.

The basic entry point to resolving is "Request Context" Section of `core/app/xrx/xrx.xqm`. 
During resolving a global variable `$xrx:tokenized-uri` is created which includes the sections of the URL after the server url and the project identification (e.g. `http://www.monasterium.net/mom/`) split by `/`. In MOM-CA the initial tokens (`last()-1`) contain information on archives, archival fonds, collections and signatures which are used in the [`atom:id`](./atom-id).

The last token defines the application to be executed by matching it to the `xrx:resolver/xrx:map/xrx:uripattern` defined in the applications. This evaluation step is executed by the `resolver` function defined in `core/apps/xrx/resolver.xqm`.

Related:
* Section "Main.xql" in [From http request to MOM-CA](What-happens-when-an-http-request-comes-in%3F)