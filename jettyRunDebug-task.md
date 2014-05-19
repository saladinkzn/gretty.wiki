### Syntax

```shell
gradle jettyRunDebug
```

### Effects

1. The web-application gets compiled (if it's not up-to-date).
2. Embedded jetty starts in separate java process against compiled classes and their dependencies.
   **important**: Upon start, the process is in suspended-mode and listens for debugger commands on port 5005.
3. Upon resume, jetty process starts listening for HTTP-requests on [port](Gretty-configuration#port) (default 8080).
4. Gretty waits for the user keypress.
5. When user presses any key (in the same terminal), jetty process shuts down.
6. Gretty waits for jetty process to complete.
7. Gradle script continues normal execution of tasks.

Note that this task does not depend on "war" task, nor does it use "war"-file.

### Workflow

![jettyRunDebug_StateDiagram.svg](http://akhikhl.github.io/gretty/media/jettyRunDebug_StateDiagram.svg "jettyRun Diagram")

See also: [Debugger support](Debugger-support).
