### Syntax

```shell
gradle jettyStop
```

### Effects

Does not build source code whatsoever, only sends "stop" signal to localhost:[servicePort](Gretty-configuration#servicePort).
Usually "jettyStop" is used to stop Gretty/Jetty process started by "jettyStart[War][Debug]".

