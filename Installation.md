# (1) Setup your Linux Environment

* If you dont already have installed it, install __svn__, __git__ and __ant__ on your machine. E.g. on Ubuntu with: {code}
sudo apt-get install ant
sudo apt-get install svn
sudo apt-get install git

{/code}
* on a production server open a suoder terminal (assuming that the name of the sudoer is 'exist'), e.g. with: {code}
sudo -u exist -i
{/code}

* Set the JAVA_HOME environment variable, e.g. on Ubuntu mostly with: {code}
export JAVA_HOME="/usr/lib/jvm/default-java"
{/code}

=(2) Checkout the XRX Source Code=

* Before you checkout the source code you should choose a short name for your project, e.g. __mom__ which stands for the MOnasteriuM project
* Then checkout the actual source code from the SVN repository into a directory containing the short name and the suffix 'eXist -A', e.g. mom.eXist-A, using the following command{code}svn co https://subversion.rrz.uni-koeln.de/svn/eXist-A/trunk/ mom.eXist-A{/code}

=(3) Configure the XRX Server=

* Move into the created directory __mom.eXist-A__. Here you can find a configuration file called __build.properties.xml__ for server and project configuration.{code lang="xml"}
<XRX>
	<!-- ################################ XRX Project Settings ######################## -->
	<project-name>mom</project-name>
	<!--  -->
	<deploy>core/**,mom/**</deploy>
	<password></password>


	<!-- ################################ Java Settings ################################ -->
	<java>
		<initmemory>256</initmemory>
		<maxmemory>2048</maxmemory>
	</java>


	<!-- ################################ eXist Settings ################################ -->
	<exist>
		<cache-size>256</cache-size>
		<!-- if there are very large collections in your database, more than 5000 
			documents per collection, you can try to increase this parameter slightly 
			for better performance -->
		<collection-cache>256</collection-cache>
		<lucene-buffer>256</lucene-buffer>
		<backup-cron-trigger>0 0 4 * * ?</backup-cron-trigger>
		<revision>17527</revision>
	</exist>

	<!-- ################################ Jetty Settings ################################ -->
	<jetty>
		<port>8181</port>
		<port-ssl>8444</port-ssl>
		<servername>localhost</servername>
	</jetty>
</XRX>

{/code}

=(4) Install the XRX Server=

* if a directory called 'localhost' already exists remove it {code}
rm -rf localhost
{/code}
* Install the XRX environment by calling the following ant task {code}ant install{/code}

=(5) Starting and Stopping the Server=

* You can start the server with {code}
ant start
{/code}
* restart it with {code}
ant restart
{/code}
* and stop it with {code}
ant stop
{/code}
* After starting the server your project's homepage is reachable under [http://localhost:8181]  (assuming that you configured port 8181 in __build.properties__)
* eXist's administration tools are available under [http://localhost:8181/apps/dashboard/]

=(6) Compile your custom Source Code=

===Compile your XRX project===

* to compile your XRX project use {code}
ant compile-xrx-project
{/code}
* to compile a specific app use {code}
ant compile-xrx-app -Dapp=charter
{/code}
assuming that the name of the app is 'charter'
* if you want to update eXist's index configuration files use {code}
ant deploy-exist-xconf 
{/code}
Don't forget to reindex the database collections for which you have changed the index configuration

===Compile your XQuery (eXist) extensions===

* if you made extensions for eXist's source code you can compile them with the following Ant target{code}
ant deploy-my-exist
{/code}
stop eXist before calling this ant target! 

===Compile your XForms (betterFORM) extensions===

* if you made some custom controls or functions for betterFORM's XForms processor use the following ant target (production environment){code}
ant deploy-my-betterform
{/code}
* or this target in a development environment to have all client side debug information available {code}
ant deploy-my-betterform-exploded
{/code}
