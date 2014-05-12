**Syntax:**

```shell
gradle jettyStart
```

**Effect:**

1. The web-application gets compiled (if it's not up-to-date).
2. Embedded jetty starts in separate java process against compiled classes and their dependencies and listens for HTTP-requests on [port](Configuration#port) (default 8080).
3. Gretty waits for jetty process to complete.
4. Gradle script continues normal execution of tasks.

Note that this task does not depend on "war" task, nor does it use "war"-file.

Note that this task does not stop Jetty. It is assumed that another gradle process stops it, supposedly `gradle jettyStop`.

jettyStart workflow is illustrated by the following state diagram:

![jettyStart_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyStart_StateDiagram.svg "jettyStart Diagram")

See also: tasks [jettyStop](jettystop) and [jettyRestart](jettyRestart).
