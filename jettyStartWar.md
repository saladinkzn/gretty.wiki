**Syntax:**

```shell
gradle jettyStartWar
```

**Effect:**

1. The web-application gets compiled and assembled into WAR-file (if it's not up-to-date).
2. Embedded jetty starts in separate java process against WAR-file and listens for HTTP-requests on [port](Configuration#port) (default 8080).
3. Gretty waits for jetty process to complete.
4. Gradle script continues normal execution of tasks.

Note that this task does not stop Jetty. It is assumed that another gradle process stops it, supposedly `gradle jettyStop`.

jettyStartWar workflow is illustrated by the following state diagram:

![jettyStartWar_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyStartWar_StateDiagram.svg "jettyStartWar Diagram")

See also: tasks [jettyStop](jettystop) and [jettyRestart](jettyRestart).
