### Syntax

```shell
gradle jettyRestart
```

### Effects

Does not build source code whatsoever, only sends "restart" signal to localhost:[servicePort](Gretty-configuration#servicePort).
Usually "jettyRestart" is used to restart Gretty/Jetty process started by "jettyStart[War][Debug]".