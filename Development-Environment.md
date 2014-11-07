MOM-CA is a so called XRX platform. XRX is an acronym for _XForms_, _REST_ and _XQuery_ and is the name for a web application architecture using languages from the XML technology stack from front to back. As an XRX application, MOM-CA is mainly written in XQuery and XForms and makes also use of other XML technologies such as XSLT and XML Schema. Some less parts of the software lie beyond the expressiveness of XML languages and are thus written in JavaScript and Java.

One development environment dealing with all these markup, scripting and programming languages is the [Eclipse IDE](http://www.eclipse.org/ide/), which is used for MOM-CA development as yet. MOM-CA development is currently only possible on a Linux computer.

# Install Eclipse

Install the Eclipse IDE on your Linux computer. Eclipse is available as a standard package on most Linux distributions. On Ubuntu, for example, install Eclipse via the _Ubuntu Software Center_ or via a terminal using the following command:

`sudo apt-get install eclipse`

# Create a New Workspace

![Create Workspace](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-workspace.gif)

Open Eclipse. A dialog appears where you are asked to open a so called _workspace_. Choose a new workspace, e.g. _/home/jochen/XRX_, and press the OK button.

# Install MOM-CA

Open a terminal and move into the new created workspace _/home/jochen/XRX_. Install MOM-CA into the workspace as described in the [MOM-CA installation guide](./Installation).

# Import MOM-CA into the Workspace

![Import MOM-CA Menu](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-import-project-menu.gif)

![Import MOM-CA Dialog 1](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-import-project-dialog1.gif)

![Import MOM-CA Dialog 2](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-import-project-dialog2.gif)

Select **File > Import... > General > Existing Projects into Workspace > Next > Browse... > Finish >** to import the MOM-CA source code into the workspace.

# Install XQDT

The [XQuery Development Toolkit (XQDT)](https://wiki.eclipse.org/XQDT/Installation) Eclipse plugin has to be manually installed to support XQuery syntax highlighting.

![Import Software Menu](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-menu.gif)

![Install Software Dialog 1](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-dialog1.gif)

![Install Software Dialog 2](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-dialog2.gif)

Select **Help > Install New Software... > Add... >** and specify the plugin name _XQDT_ and the URL of the plugin repository: [http://download.eclipse.org/webtools/incubator/repository/xquery/milestones/](http://download.eclipse.org/webtools/incubator/repository/xquery/milestones/).

![Install Software Dialog 3](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-dialog3.gif)

Select the **XQDT Core >** package only and follow the further instructions provided by the installation wizard.

Please be aware, that when you are using Eclipse Kepler you might have to install the DLTK version 3 from the indigo repository at http://download.eclipse.org/releases/indigo.

# Install the Web Development Plugins

Also the web development tools for XML, XML Schema, XSLT and JavaScript development have to be installed manually.

![Import Software Menu](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-menu.gif)

![Import Software Selectbox](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-selectbox.gif)

Select **Help > Install new Software... >** and choose the [Indigo Update Site - http://download.eclipse.org/releases/indigo/](Indigo Update Site - http://download.eclipse.org/releases/indigo/) repository directly from the select-box.

![Install Software Dialog 4](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-dialog4.gif)

![Install Software Dialog 5](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-install-software-dialog5.gif)

Select **Web, XML, Java EE and OSGi Enterprise Development > (Eclipse XML Editors and Tools, Eclipse XSL Developer Tools, JavaScript Development Tools) >** and follow the further instructions provided by the installation wizard.

# Configure the XQuery Editor 1

![Eclipse XQuery Editor Menu](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-menu.gif)

![Eclipse XQuery Editor Dialog 3](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-dialog3.gif)

* Select **Window > Preferences > General > Editors > File Associations >**.
* Select the upper **Add... >** button and add a new file type _*.xqm_.
* Select the lower **Add... >** button and associate the _XQuery Editor_ with the _*.xqm_ file type. 

![Eclipse XQuery Editor Dialog 2](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-dialog2.gif)

Since the MOM-CA software often uses XQuery snippets inside XML files it may be useful to also set the _XQuery Editor_ as the default editor for XML documents to have the XQuery code parts highlighted in the right way. Highlighting an XML document with an XQuery editor works correctly since an XML document is also a valid XQuery document according to the XQuery specification.

![Eclipse XQuery Editor Context Menu 1](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-contextmenu1.gif)

![Eclipse XQuery Editor Context Menu 2](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-contextmenu2.gif)

One can later switch between the _XQuery Editor_ and the _XML Editor_ with a right click (context menu) on an XML file if desired.

# Configure the XQuery Editor 2

![Eclipse XQuery Editor Menu](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-menu.gif)

![Eclipse XQuery Editor Dialog 4](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-dialog4.gif)

Select **Window > Preferences > XQuery > Editor >** and choose a value of 2 for the _Indentation size_ as well as for the _Displayed tab size_. **It is important that all MOM-CA developers use the same tab size (spaces only and size 2). Otherwise the github code diff view is not working in the right way.**

# Configure the Text Editors

![Eclipse XQuery Editor Menu](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-xquery-editor-menu.gif)

![Eclipse Text Editors Dialog 1](https://raw.githubusercontent.com/icaruseu/mom-ca/master/wiki/eclipse-text-editors-dialog1.gif)

Select **Window > Preferences > General > Editors > Text Editors >** and choose a value of 2 for _Displayed tab width_ and select the _Insert spaces for tabs_ option. **It is important that all MOM-CA developers use the same tab size (spaces only and size 2). Otherwise the github code diff view is not working in the right way.**

# Install Git plugin

"The EGit plug-in can be installed into every Eclipse IDE installation. Usually EGit supports the last two Eclipse releases.

Most Eclipse 4.2 and Eclipse 4.3 downloads from Eclipse.org contain EGit in their default configuration. In this case no additional installation is required.

If the EGit plug-in is missing in your Eclipse installation, you can install it via the Eclipse installation manager. Start this manager via the Help → Install new Software menu entry.

EGit can be installed from the following URL: http://download.eclipse.org/egit/updates" Lars VOGEL: Git version control with Eclipse (Egit)Tutorial. on: http://www.vogella.com/tutorials/EclipseGit/article.html [2014-11-07]. Follow the tutorial to learn more about configuration and use.