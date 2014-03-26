The MOM-CA software offers a central [Ant build file](../blob/master/build.xml) to compile and deploy all kinds of source code into a MOM-CA installation. For XRX application development with XQuery, XForms and other XML technologies, the _Compiling and Deploying XRX++ Code_ section and the _Deploying eXist Index Configuration Files_ section are relevant. The section _Compiling betterFORM Extensions_ and _Compiling eXist Extensions_ is only relevant for developers that contribute Java code for the XRX application server. In the following it is assumed that your Linux terminal points to a MOM-CA installation, e.g. /home/jochen/XRX/mom.XRX.

# Common Ant tasks

1. Get an overview of all possible Ant tasks with:

`ant -projecthelp`

Install a fresh MOM-CA server:

`ant install`

**Make sure to stop the server before running a fresh install!**

1. Start the server with:

`ant start`

1. Restart the server with:

`ant restart`

1. Stop the server with:

`ant stop`

# Compiling betterFORM Extensions

# Compiling eXist Extensions

# Compiling and Deploying XRX++ Code

# Deploying eXist Index Configuration Files