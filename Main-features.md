* NEW :star: [Multiple web-apps support](Multiple-web-apps-support). Gretty can start arbitrary number of web-apps: either projects or compiled WARs. This feature also works nicely with integration tests.

* [Easy switch between jetty and servlet-API versions](Switching-between-jetty-and-servlet-API-versions). 
  Gretty supports jetty 7, 8 and 9 and servlet API 2.5, 3.0.1 and 3.1.0.
  
* [WAR Overlays](War-overlays). Gretty can generate WAR overlays automatically, each time you build your project.

* [Security Realms](Security-realms). Gretty supports jetty security realms.

* [Hot deployment](Hot-deployment). Gretty accurately reloads your web-application, as soon as assets or compiled classes have changed.

* [Fast reload](Fast-reload). You can specify that certain folders or files, when changed, should not cause webapp restart, but should be simply copied into running webapp.

* [Debugger support](Debugger-support). Gretty integrates nicely with Java IDE debuggers.

* [Logging](Logging). Gretty incorporates logback logging, although it does not force it on your web-application.

* [jetty.xml support](jetty.xml-support). Gretty automatically uses jetty.xml, if it's present.

* [jetty-env.xml support](jetty-env.xml-support). Gretty automatically uses jetty-env.xml, if it's present.

* [JEE annotations support](JEE-annotations-support). Gretty supports JEE annotations out-of-the-box, no effort needed.

* [Web fragments support](Web-fragments-support). Gretty supports META-INF/web-fragment.xml and META-INF/resources in dependency libraries - both in inplace and WAR tasks.

* [Integration tests support](Integration-tests-support). Gretty can start jetty before integration tests and stop it after.
