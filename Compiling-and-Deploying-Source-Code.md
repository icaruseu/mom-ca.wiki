The MOM-CA software offers a central [Ant build file](../blob/master/build.xml) to compile and deploy all kinds of source code into a MOM-CA installation. For XRX application development with XQuery, XForms and other XML technologies, the _Compiling and Deploying XRX++ Code_ section and the _Deploying eXist Index Configuration Files_ section are relevant. The section _Compiling betterFORM Extensions_ and _Compiling eXist Extensions_ is only relevant for developers that contribute Java code for the XRX application server level. In the following it is assumed that your Linux terminal points to a MOM-CA installation, e.g. /home/jochen/XRX/mom.XRX.

# Common Ant Tasks

Get an overview of all possible Ant tasks with:

`ant -projecthelp`

Install a fresh MOM-CA server (**the MOM-CA server must be stopped before running a fresh install!**):

`ant install`

Start the server with:

`ant start`

Restart the server with:

`ant restart`

Stop the server with:

`ant stop`

# Compiling betterFORM Extensions

The betterFORM XForms processor is a [separate code project](https://github.com/betterFORM/betterFORM) that is bundled as a single *.jar file to run inside the eXist application server. Normally, just used. It is possible to integrate extensions . To , the following Ant tasks are available:

, download the betterFORM source code:

`download-betterform`



`compile-betterform-exploded`

# Compiling eXist Extensions

# Compiling and Deploying XRX++ Code

# Deploying eXist Index Configuration Files