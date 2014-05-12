**Syntax:**

```shell
gradle jettyStop
```

**Effect:**

Does not build source code whatsoever, only sends "stop" signal to localhost:[servicePort](Configuration#servicePort).
Usually "jettyStop" is used to stop Gretty/Jetty process started by "jettyStart[War][Debug]".

