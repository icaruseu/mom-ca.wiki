_Jochen Graf (ENArC)_

MOM-CA is an XRX application running in an [eXist Native XML Database](http://exist-db.org/) instance. _eXist_ itself is a Java application, which integrates a [Jetty](http://www.eclipse.org/jetty/) server for HTTP handling. All XRX project settings, Java settings, eXist settings and Jetty settings relevant for the MOM-CA platform can be centrally configured in the [build.properties.xml](../blob/master/build.properties.xml) configuration file to be found in the [topmost directory](../).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- @author: Jochen Graf -->
<XRX>
  <!-- ########## XRX Project Settings ########## -->
  <project-name>mom</project-name>
  <deploy>core/**,mom/**</deploy>
  <password>admin</password>

  <!-- ########## OS Settings ########## -->
  <os>
    <windows>
      <bitness>64</bitness>
      <serviceName>mom.XRX-1</serviceName>
    </windows>
  </os>

  <!-- ########## Java Settings ########## -->
  <java>
    <initmemory>256</initmemory>
    <maxmemory>512</maxmemory>
  </java>

  <!-- ########## eXist Settings ########## -->
  <exist>
    <cache-size>64</cache-size>
    <collection-cache>64</collection-cache>
    <lucene-buffer>64</lucene-buffer>
    <backup-cron-trigger>0 0 4 * * ?</backup-cron-trigger>
    <revision></revision>
  </exist>

  <!-- ########## Jetty Settings ########## -->
  <jetty>
    <port>8181</port>
    <port-ssl>8444</port-ssl>
    <servername>localhost</servername>
  </jetty>
</XRX>
```
### &lt;project-name&gt;mom&lt;/project-name&gt;

_mom_ is the short name for the MOM-CA platform. For MOM-CA, this configuration option should not be changed! MOM-CA can be and was (re)used by [other XRX platforms](https://subversion.rrz.uni-koeln.de/trac/eXist-A/browser/trunk/my/XRX/src) as an XRX application framework for collaborative archival platforms in general. The platform [Virtuelles deutsches Urkundennetzwerk](http://www.vdu.uni-koeln.de) and [Itinera Nova](http://itineranova.be) configure their own short names such as _vdu_ or _in_ here.

### **&lt;deploy&gt;core/\*\*,mom/\*\*&lt;/deploy&gt;**:

The `core/**,mom/**` setting is relevant for XRX application deployment. MOM-CA depends on the so called XRX _core_ project and thus, besides [its own source files](../tree/master/my/XRX/src/mom), includes all directories and files below the [XRX _core_ directory](../tree/master/my/XRX/src/core). XRX platforms such as _Itinera Nova_ reusing the MOM-CA platform configure, for example, `core/**,mom/**,in/**` here to include the XRX _core_ source code as well as the MOM-CA source code. 

### **&lt;password/&gt;**

An XRX platform needs a project password to perform security-critical tasks such as the registration of new users. <b>A password is required, not optional!</b> The password is at the same time the database password for the [eXist _admin_ user](http://exist-db.org/exist/apps/doc/security.xml#changing-admin-password), which is allowed to use all database administration tools, for example the [Java Admin Client](http://exist-db.org/exist/apps/doc/java-admin-client.xml). It is recommended to always use the same password on the development server and on the production server to avoid security conflicts when deploying files directly from development to production or vice versa.

### **&lt;bitness&gt;64&lt;/bitness&gt;**<br/>**&lt;serviceName&gt;mom.XRX-1&lt;/serviceName&gt;**
Specify whether you have a 32-bit or 64-bit operating system. Note that the bitness of your _operating system_ is relevant here, not the bitness of your Java Virtual Machine. If you want to run more than one XRX server instance on one Windows computer, you have to choose a different _serviceName_ for each instance, e.g., _mom.XRX-1_ or mom.XRX-2. The name of the service may not contain any spaces and no special characters. **These two settings are relevant for installation on Windows only. Linux installations need no special settings.**

### **&lt;initmemory&gt;256&lt;/initmemory&gt;**<br/>**&lt;maxmemory&gt;6144&lt;/maxmemory&gt;**

These settings are highly important, since they configure the initial heap size of the Java Virtual Machine (JVM) running the MOM-CA platform. The size of the parameters depends on the number of documents stored in the eXist database. For the currently about 400.000 XML documents, _6144_ megabytes maximum heap size and _256_ megabytes initial heap size may be a good choice. It is required to configure the heap size as a power of two and in megabytes, e.g. _512_, _1024_, _2048_ and so on. <b>Make sure that the maximum heap size parameter is under no circumstances greater than the size of free memory available on your Linux machine!</b> For more information about Java performance tuning see, for example, the [eXist tuning guide](http://exist-db.org/exist/apps/doc/tuning.xml#memory).

### **&lt;cache-size&gt;256&lt;/cache-size&gt;**<br/>**&lt;collection-cache&gt;256&lt;/collection-cache&gt;**<br/>**&lt;lucene-buffer&gt;256&lt;/lucene-buffer&gt;**

These cache and buffer settings are internally used by eXist for indexing, updating and querying (large) XML document collections. Together, these parameters should not be larger than one third of the maximum heap size configured above. Assuming _6144_ megabytes of maximum heap size, _256_ megabytes for each cache setting parameter may be a good choice. For detailed information, see the [eXist configuration guide](http://exist-db.org/exist/apps/doc/configuration.xml#conf.xml).

### **&lt;backup-cron-trigger&gt;0 0 4 \* \* ?&lt;/backup-cron-trigger&gt;**

It is recommended to configure a daily database backup for the MOM-CA data. The point in time is configured by means of a so called [cron expression](http://exist-db.org/exist/apps/doc/scheduler.xml?q=cron&field=all&id=D2.2.5#D2.2.5). Since the eXist database is completely blocked for about 10 to 15 minutes while the backup is running, and that for all incoming HTTP requests, be it read operations or write operations, it is recommended to trigger the backup at a time when less users are working with MOM-CA, e.g. daily at _4:00 AM (0 0 4 * * ?)_.

### **&lt;revision/&gt;**

When upgrading the MOM-CA platform from one eXist version to another there sometimes appeared critical bugs in the past. In such situations, it was necessary to not use the new eXist release version for production but a specific later revision that contained the necessary bug fixes. For the current eXist 2.0 release, however, this parameter is not needed and not in use.

### **&lt;port&gt;8181&lt;/port&gt;**<br/>**&lt;port-ssl&gt;8484&lt;/port-ssl&gt;**<br/>**&lt;servername&gt;localhost&lt;/servername&gt;**

These parameters configure the Jetty server. All parameters are required. _Port_ specifies the server port where MOM-CA shall run. The eXist-Jetty-bundle in addition expects a port number for SSL connections different from the main port number. Although SSL conncections are currently not used by MOM-CA, this parameter is also required. _Servername_ specifies the name of the Linux machine where MOM-CA is running. In the case of a local development machine, _localhost_ is expected; in the case of a public server, the public host name is expected here. **It is to remark that the host name must be the name of the host server and not the name of the proxy server! See the [eXist documentation](http://exist-db.org/exist/apps/doc/production_web_proxying.xml) for more information about proxying eXist behind a web server.**