The MOM-CA developer community uses github for collaborative development. In the following, only some minimum information is provided for the handling of a Git repository. It is assumed that your Linux terminal points to the directory where MOM-CA is installed, e.g. to _/home/jochen/XRX/mom.XRX_. It is also assumed that all changes are commited into the master branch. The general practice in MOM-CA is to fork the repository before working on the code and to create a pull request after submitting your changes to your fork in the github repository.

# Update Your Local Codebase

Before committing any changes, update your local codebase with the changes done by other MOM-CA developers using the following command:

`git pull origin master`

# Get Your Local Status

![Compile Git Status](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/compile-gitstatus.gif)

The `git status` command informs about the files, which you have modified, added or removed locally since your last commit.

Please note the following two particularities:

1. Below the heading **_Changes not staged for commit_**, there always appears the modified file **_build.properties.xml_**, which you have filled in during installation with individual parameters optimized for your local MOM-CA installation. **Please do never commit the _build.properties.xml_ file to the public Git repository since the file contains your private database admin password!**

1. Below the heading **_Untracked files_** there always appear two directories (**_localhost_**, **_test_**) and two files (**_.XRX.compiler.tmp_**, **_xrx.conf.xml_**). In the **_localhost_** directory, the eXist application server was installed during the installation process. The **_test_** directory is automatically crated by the Eclipse environment. **_.XRX.compiler.tmp_** and **_xrx.conf.xml_** are also automatically created utility files relevant for the XRX system. **Please do never commit these files and directories as well since they are only relevant for your local MOM-CA installation!**

# Locally Add New Files

If there are new local directories or files, add them with a command such as:

`git add my/XRX/src/mom/app/collection/widget`

`git add my/XRX/src/mom/app/collection/widget/remove-collection.widget.xml`

If there aren't any new files, continue with locally commiting your changes.

# Locally Commit and Label Your Changes
Whenever you have finished a single working task, e.g. the creation of a new widget or a bugfix for an existing widget, commit your changes locally with a command such as:

`git commit my/XRX/src/mom/app/collection/widget/remove-collection.widget.xml -m 'new widget remove-collection'`

`git commit my/XRX/src/mom/app/collection/widget/remove-collection.widget.xml -m 'bugfix for widget remove-collection'`

`git commit my/XRX/src/mom/app/collection -m 'minor changes in app collection'`

The quoted text after the **_-m_** parameter informs other MOM-CA developers about your changes. Try to formulate the commit messages as accurate as possible so that other MOM-CA developers get a good idea about what you have changed.

# Commit Your Changes to the Public Git Repository

After you have tested your local changes carefully, commit your changes into your fork on the public Git repository with the following command:

`git push origin master`

**It is important to commit all changes in a well formatted way, i.e. to use 2 spaces (no tabs) for code indentaion! Otherwise, other MOM-CA developers have no chance to follow your changes conveniently with the github version difference tool. See the [MOM-CA Development Environment guide](./Development-Environment) for more information.**