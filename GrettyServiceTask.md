Sends a service command to the specified port.

**Syntax:**

```groovy
```groovy
import org.akhikhl.gretty.GrettyStartTask
// ...
task('myJettyStop', type: GrettyServiceTask) {
  command = 'stop'
  servicePort = 9900
}
```

* `command` - string, required.
  Specifies a string being sent to `servicePort` when task is executed.
* `servicePort` - number, optional, default is project.gretty.servicePort.
  Specifies to which port a command is to be sent.

  