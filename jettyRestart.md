**Syntax:**

```shell
gradle jettyRestart
```

**Effect:**

Does not build source code whatsoever, only sends "restart" signal to localhost:[servicePort](Configuration#servicePort).
Usually "jettyRestart" is used to restart Gretty/Jetty process started by "jettyStart[War][Debug]".