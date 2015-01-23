# From start to finish.

Work in progress. Bernhard is on it

We are using the eXist Native XML database. Under the hood it is Java based. By default, it comes together with a lightweight server, called Jetty. Jetty itself is a Java Servlet Container and Web Server. The Web Server part can communicate with the outside world and the Java Servlet Container part provides a habitat for Java Servlets ("Servlet" like "Applet", only living on the server). By default, and also in our case, eXist itself is deployed as a Java Servlet.

When an HTTP request comes in it is handled by the Jetty server. The Jetty server has a configuration file called web.xml, which in the case of mom-ca is located...