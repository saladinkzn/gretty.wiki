This is task class you can instantiate and configure in your gradle scripts. Many standard Gretty tasks are actually instances of this class.

### Syntax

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
* `servicePort` - integer, optional, default is [project.gretty.servicePort](Configuration#servicePort).<br>
  Defines TCP-port to which a command is sent.

  