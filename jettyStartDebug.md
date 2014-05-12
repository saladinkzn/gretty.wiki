**Syntax:**

```shell
gradle jettyStartDebug
```

**Effect:**

1. The web-application gets compiled (if it's not up-to-date).
2. Embedded jetty starts in separate java process against compiled classes and their dependencies.
   **important**: Upon start, the process is in suspended-mode and listens for debugger commands on port 5005.
3. Upon resume, jetty process starts listening for HTTP-requests on [port](Configuration#port) (default 8080).
4. Gretty waits for jetty process to complete.
5. Gradle script continues normal execution of tasks.

Note that this task does not depend on "war" task, nor does it use "war"-file.

Note that this task does not stop Jetty. It is assumed that another gradle process stops it, supposedly `gradle jettyStop`.

jettyStartDebug workflow is illustrated by the following state diagram:

![jettyStartDebug_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyStartDebug_StateDiagram.svg "jettyStartDebug Diagram")


See also: tasks [jettyStop](jettystop) and [jettyRestart](jettyRestart).

See also: [Debugger support](Debugger-support).
