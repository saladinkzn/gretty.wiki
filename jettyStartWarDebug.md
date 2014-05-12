**Syntax:**

```shell
gradle jettyStartWarDebug
```

**Effect:**

1. The web-application gets compiled and assembled into WAR-file (if it's not up-to-date).
2. Embedded jetty starts in separate java process against WAR-file.
   **important**: Upon start, the process is in suspended-mode and listens for debugger commands on port 5005.
3. Upon resume, jetty process starts listening for HTTP-requests on [port](Configuration#port) (default 8080).
4. Gretty waits for jetty process to complete.
5. Gradle script continues normal execution of tasks.

jettyStartWarDebug workflow is illustrated by the following state diagram:

![jettyStartWarDebug_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyStartWarDebug_StateDiagram.svg "jettyStartWarDebug Diagram")

See also: tasks [jettyStop](jettystop) and [jettyRestart](jettyRestart).

See also: [Debugger support](Debugger-support).
