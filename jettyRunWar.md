**Syntax:**

```shell
gradle jettyRunWar
```

**Effect:**

1. The web-application gets compiled and assembled into WAR-file (if it's not up-to-date).
2. Embedded jetty starts in separate java process against WAR-file and listens for HTTP-requests on [port](Configuration#port) (default 8080).
3. Gretty waits for the user keypress.
4. When user presses any key (in the same terminal), jetty process shuts down.
5. Gretty waits for jetty process to complete.
6. Gradle script continues normal execution of tasks.

jettyRunWar workflow is illustrated by the following state diagram:

![jettyRunWar_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyRunWar_StateDiagram.svg "jettyRun Diagram")