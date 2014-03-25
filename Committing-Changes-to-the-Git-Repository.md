The MOM-CA community uses github for collaborative development. In the following it is assumed that the Linux terminal is placed in the directory where MOM-CA is installed, e.g. in _/home/jochen/XRX/mom.XRX_. All changes are commited into the master branch.

# Update your Local Codebase

Before committing any changes, update your local codebase with the changes done by other MOM-CA developers using the following command:

`git pull origin master`

# Get your Local Status

![Compile Git Status](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/compile-gitstatus.gif)

The `git status` command informs about the files modified and the files added or removed since the last commit.

Please note the following two particularities:

1. Below the heading _Changes not staged for commit:_ there always appears the modified file _build.properties.xml_ which you have filled in during installation with individual parameters optimized for your local MOM-CA installation. **Please do never commit the _build.properties.xml_ file to the public Git repository since the file contains your private database admin password!**

1. Below the heading _Untracked files:_ there always appear two directories (_localhost_, _test_) and two files (_.XRX.compiler.tmp_, _xrx.conf.xml_). In the _localhost_ directory, the eXist application server was installed during the installation process. The _test_ directory is a.

