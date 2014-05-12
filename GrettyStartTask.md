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

* `inplace` - boolean, optional, default true.
  - when true, Gretty starts web-app without WAR-file, directly against compiled classes and resources in buildDir. 
  - when false, Gretty builds and starts web-app as WAR-file.
* `interactive` - boolean, optional, default true.
  - when true, Gretty starts web-app and then waits for user keypress. When user presses a key, Gretty stops web-app and Gradle continues normal execution of tasks. 
  - when false, Gretty does not instruct Jetty to stop and simply waits for it to finish. It is assumed that Jetty is stopped from another process, presumably via `gradle jettyStop` or similar. Upon Jetty finish, Gretty stops waiting and Gradle continues normal execution of tasks.
  Attention: `interactive` has no effect, when `integrationTest` is true.
* `debug` - boolean, optional, default false.
  - when true, Gretty starts web-app in suspended mode and listens on port 5005. It is expected that a debugger (IDE) sends debugging instructions over this port. 
  - when false, Gretty starts web-app normally, without debugging.
* `integrationTest` - boolean, optional, default false.
  - when true, Gretty does not instruct Jetty to stop and does not wait for Jetty to finish. Instead, Jetty process is still running and Gradle proceeds with normal execution of tasks, which allows to implement integration tests. 
  - when false, Gretty always waits for Jetty process to finish.
<a name="port"></a>
* `port` defines TCP-port used by Jetty for incoming HTTP-requests.
<a name="servicePort"></a>
* `servicePort` defines TCP-port used by Gretty to send commands to Jetty process.
<a name="statusPort"></a>
* `statusPort` defines TCP-port used by Jetty process to send status to Gretty.
<a name="contextPath"></a>
* `contextPath` defines context path for the web-application (defaults to project name). "contextPath" affects only jettyRun[War][Debug], jettyStart[War][Debug] tasks. If you assemble WAR file and deploy it
to some other servlet container, you'll have to define context path by means of that container.
* `inplaceResourceBase` defines folder to be used for inplace web-application (defaults to "${project.buildDir}/inplaceWebapp").
* `warResourceBase` defines folder to be used for WAR web-application (defaults to project.tasks.war.archivePath).
<a name="initParameter"></a>
* `initParameter` defines web-application initialization parameter. It has the same meaning/effect, 
as /web-app/servlet/init-param element in "web.xml". You can specify more than one initParameter.

<a name="jettyXmlFile"></a>
* `jettyXmlFile` defines name and/or location of "jetty.xml" file. See more information in chapter [jetty.xml support](jetty.xml-support).

<a name="jettyEnvXmlFile"></a>
* `jettyEnvXmlFile` defines name and/or location of "jetty-env.xml" file. See more information in chapter [jetty-env.xml support](jetty-env.xml-support).

* `realm` defines security realm for the given web-application. See more information in chapter [Security Realms](Security-realms).

* `realmConfigFile` defines properties file, containing security realm properties. See more information in chapter [Security Realms](Security-realms).

* `onStart` defines closure to be called just before jetty server is started.

* `onStop` defines closure to be called just after jetty server is stopped.

* `overlay` defines another project as WAR overlay source. See more information in chapter [WAR Overlays](War-overlays).

* `scanInterval` defines hot-deployment scan interval, in seconds. See more information in chapter [Hot deployment](Hot-deployment).

* `scanDir` defines one or more directories, scanned by hot-deployment. See more information in chapter [Hot deployment](Hot-deployment).

* `onScan` defines closure to be called on hot-deployment scan. See more information in chapter [Hot deployment](Hot-deployment).

* `onScanFilesChanged` defines closure to be called whenever hot-deployment detects that files or folders were changed. See more information in chapter [Hot deployment](Hot-deployment).

* `fastReload` defines which folders are to be fast-reloaded on change, i.e. copied to running webapp without restarting webapp. See more information in chapter [Fast reload](Fast-reload).

* `logbackConfigFile` defines the absolute or relative path to logback configuration file (.groovy or .xml). See more information in chapter [Logging](Logging).

* `loggingLevel` defines slf4j logging-level for jetty process. See more information in chapter [Logging](Logging).

* `consoleLogEnabled` defines, whether log messages are written to the terminal. See more information in chapter [Logging](Logging).

* `fileLogEnabled` defines, whether log messages are written to the log-file. See more information in chapter [Logging](Logging).

* `logFileName` defines log file name (without path). See more information in chapter [Logging](Logging).

* `logDir` defines directory, where log file is created. See more information in chapter [Logging](Logging).

* `integrationTestTask` defines name of existing gradle task, which gretty "encloses" with jetty start/stop. See more information in chapter [Integration tests support](Integration-tests-support).

<a name="jvmargs"></a>
* `jvmArgs` defines the JVM arguments which will be passed to the Jetty process when it starts. 

GrettyStartTask workflow is illustrated by the following state diagram:

![GrettyStartTask_StateDiagram.svg](http://akhikhl.github.io/gretty/media/GrettyStartTask_StateDiagram.svg "GrettyStartTask Diagram")
