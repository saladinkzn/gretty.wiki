Starts jetty in the specified mode with the specified parameters.

**Syntax:**

```groovy
import org.akhikhl.gretty.GrettyStartTask
// ...
task('myJettyRun', type: GrettyStartTask) {
  dependsOn { tasks.prepareInplaceWebApp }
  inplace = true
  interactive = true
  debug = false
  integrationTest = false
  port = 8080
  servicePort = 9900
  statusPort = 9901
  contextPath = '/myWebApp'
  inplaceResourceBase = "${project.buildDir}/inplaceWebapp"
  warResourceBase = project.tasks.war.archivePath
  initParameters = [:]
  realmInfo = null // RealmInfo class
  jettyXml = 'jetty.xml'
  jettyEnvXml = 'jetty-env.xml'
  onStart {
    println 'Jetty start'
  }
  onStop {
    println 'Jetty stop'
  }
  scanInterval = 1 // in seconds
  scanDir 'dir1'
  scanDir 'dir2'
  onScan {
    println 'Scanning files for changes'
  }
  onScanFilesChanged { fileList ->
    println "Files were changed: $fileList"
  }
  fastReload true
  fastReload baseDir: 'xyz', pattern: /.*\.html/, excludesPattern: /abc\.html/
  logbackConfigFile = 'xyz/logback.groovy'
  loggingLevel = 'INFO'
  consoleLogEnabled = true
  fileLogEnabled = true
  logFileName = project.name
  logDir = "${System.getProperty('user.home')}/logs"
  jvmArgs = []
  classPath = null // URL list, defaults to project's runtime classpath
  ExecutorService executorService
}
```

Attention: all task properties are optional. 

The following properties specify "mode" of GrettyStartTask:
* `inplace` - boolean, default true.
  - when true, Gretty starts web-app without WAR-file, directly against compiled classes and resources in buildDir. 
  - when false, Gretty builds and starts web-app as WAR-file.
* `interactive` - boolean, default true.
  - when true, Gretty starts web-app and then waits for user keypress. When user presses a key, Gretty stops web-app and Gradle continues normal execution of tasks. 
  - when false, Gretty does not instruct Jetty to stop and simply waits for it to finish. It is assumed that Jetty is stopped from another process, presumably via `gradle jettyStop` or similar. Upon Jetty finish, Gretty stops waiting and Gradle continues normal execution of tasks.
  Attention: `interactive` has no effect, when `integrationTest` is true.
* `debug` - boolean, default false.
  - when true, Gretty starts web-app in suspended mode and listens on port 5005. It is expected that a debugger (IDE) sends debugging instructions over this port. 
  - when false, Gretty starts web-app normally, without debugging.
* `integrationTest` - boolean, default false.
  - when true, Gretty does not instruct Jetty to stop and does not wait for Jetty to finish. Instead, Jetty process is still running and Gradle proceeds with normal execution of tasks, which allows to implement integration tests. 
  - when false, Gretty always waits for Jetty process to finish.

Other properties have the same meaning as respective properties in [gretty configuration](Configuration). When they are not specified, they are copied from gretty configuration.

GrettyStartTask workflow is illustrated by the following state diagram:

![GrettyStartTask_StateDiagram.svg](http://akhikhl.github.io/gretty/media/GrettyStartTask_StateDiagram.svg "GrettyStartTask Diagram")
