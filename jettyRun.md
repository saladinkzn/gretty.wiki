**Syntax:**

```shell
gradle jettyRun
```

**Effect:**

1. The web-application gets compiled (if it's not up-to-date).
2. Embedded jetty starts in separate java process against compiled classes and their dependencies and listens for HTTP-requests on [port](Configuration#port) (default 8080).
3. Gretty waits for the user keypress.
4. When user presses any key (in the same terminal), jetty process shuts down.
5. Gretty waits for jetty process to complete.
6. Gradle script continues normal execution of tasks.

Note that this task does not depend on "war" task, nor does it use "war"-file.

jettyRun workflow is illustrated by the following state diagram:

![jettyRun_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyRun_StateDiagram.svg "jettyRun Diagram")