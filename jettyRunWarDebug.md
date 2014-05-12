**Syntax:**

```shell
gradle jettyRunWarDebug
```

**Effect:**

1. The web-application gets compiled and assembled into WAR-file (if it's not up-to-date).
2. Embedded jetty starts in separate java process against WAR-file.
   **important**: Upon start, the process is in suspended-mode and listens for debugger commands on port 5005.
3. Upon resume, jetty process starts listening for HTTP-requests on [port](Configuration#port) (default 8080).
4. Gretty waits for the user keypress.
5. When user presses any key (in the same terminal), jetty process shuts down.
6. Gretty waits for jetty process to complete.
7. Gradle script continues normal execution of tasks.

jettyRunWarDebug workflow is illustrated by the following state diagram:

![jettyRunWarDebug_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyRunWarDebug_StateDiagram.svg "jettyRunDebug Diagram")

See also: [Debugger support](#debugger-support).
