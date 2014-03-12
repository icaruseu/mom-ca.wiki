# Setup Your Linux Environment

If you dont already have installed it, install _git_ and _ant_ on your machine. E.g. on Ubuntu with:

`sudo apt-get install ant`

`sudo apt-get install git`

On a production server, open a suoder terminal (assuming that the name of the sudoer is 'exist'), e.g. with:

`sudo -u exist -i`

Set the JAVA_HOME environment variable, e.g. on Ubuntu mostly with:

`export JAVA_HOME="/usr/lib/jvm/default-java"`


# Checkout the XRX Source Code

Before you checkout the source code you should choose a short name for your project, e.g. _mom_ which stands for the MOnasteriuM project.

Then checkout the actual source code from the git repository into a directory containing the short name and the suffix _XRX_, e.g. _mom.XRX_, using the following command:

`git clone https://github.com/icaruseu/mom-ca.git mom.XRX`

# Configure the XRX Server

* Move into the created directory _mom.eXist-A_. Here you can find a configuration file called _build.properties.xml_ for server and project configuration.
```xml
<XRX>
  <!-- ################################ XRX Project Settings ################################ -->
  <project-name>mom</project-name>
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
    <collection-cache>256</collection-cache>
    <lucene-buffer>256</lucene-buffer>
    <backup-cron-trigger>0 0 4 * * ?</backup-cron-trigger>
    <revision></revision>
  </exist>

  <!-- ################################ Jetty Settings ################################ -->
  <jetty>
    <port>8181</port>
    <port-ssl>8444</port-ssl>
    <servername>localhost</servername>
  </jetty>
</XRX>
```

# Install the XRX Server
Install the XRX environment by calling the following ant task:

`ant install`

# Starting and Stopping the Server

Start the server with:

`ant start`

Restart the server with:

`ant restart`

Stop the server with:

`ant stop`

After starting the server, your project's homepage is reachable under <http://localhost:8181>  (assuming that you configured port _8181_ in _build.properties.xml_ and installed it on a localhost)

eXist's administration tools are available under <http://localhost:8181/apps/dashboard/>
