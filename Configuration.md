MOM-CA is an XRX application based on the [eXist Native XML Database](http://exist-db.org/). _eXist_ itself is a Java application, which integrates a [Jetty](http://www.eclipse.org/jetty/) server for HTTP handling. All XRX project settings, Java settings, eXist settings and Jetty settings relevant for the MOM-CA platform can be centrally configured in [build.properties.xml](../blob/master/build.properties.xml) to be found in the [topmost directory](../).

```xml
<XRX>
  <!-- ################################ XRX Project Settings ################################ -->
  <project-name>mom</project-name>
  <deploy>core/**,mom/**</deploy>
  <password></password>


  <!-- ################################ Java Settings ################################ -->
  <java>
    <initmemory>256</initmemory>
    <maxmemory>4096</maxmemory>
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
### 1. **&lt;project-name&gt;mom&lt;/project-name&gt;**
_mom_ is the short name for the MOM-CA platform. For MOM-CA, do not change this configuration option. MOM-CA can be and was (re)used by other XRX platforms as a XRX application framework for collaborative archives in general. The Virtual German Charter Network ()
### 1. **&lt;deploy/&gt;**:
### 1. **&lt;password/&gt;**:
### 1. **&lt;initmemory/&gt;**:
### 1. **&lt;maxmemory/&gt;**:
### 1. **&lt;cache-size/&gt;**:
### 1. **&lt;collection-cache/&gt;**:
### 1. **&lt;lucene-buffer/&gt;**:
### 1. **&lt;backup-cron-trigger/&gt;**:
### 1. **&lt;revision/&gt;**:
### 1. **&lt;port/&gt;**:
### 1. **&lt;port-ssl/&gt;**:
### 1. **&lt;servername/&gt;**: