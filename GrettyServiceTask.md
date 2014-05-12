Sends a service command to the specified port.

**Syntax:**

```groovy
import org.akhikhl.gretty.GrettyStartTask
// ...
task('myJettyStop', type: GrettyServiceTask) {
  command = 'stop'
  servicePort = 9900
}
```

* `command` - string, required.<br>
  Defines a string to send to `servicePort` when task is executed.
* `servicePort` - number, optional, default is [project.gretty.servicePort](Configuration#servicePort).<br>
  Defines to which port a command is to be sent.

  