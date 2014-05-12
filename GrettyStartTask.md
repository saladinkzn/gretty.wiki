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
  initParameter 'param1', 'buildTimeEvaluationParameter'
  initParameter 'param2', { 'lazyEvaluationParameter' }
  realm 'auth'
  realmConfigFile 'WEB-INF/jetty-realm.properties'
  jettyXmlFile = 'jetty.xml'
  jettyEnvXmlFile = 'jetty-env.xml'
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
  inplaceResourceBase = "${project.buildDir}/inplaceWebapp"
  warResourceBase = project.tasks.war.archivePath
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
* `port` - integer, optional, default is [project.gretty.port](Configuration#port).
  Defines TCP-port used by Jetty for incoming HTTP-requests.
<a name="servicePort"></a>
* `servicePort` - integer, optional, default is [project.gretty.servicePort](Configuration#servicePort).
  Defines TCP-port used by Gretty to send commands to Jetty process.
<a name="statusPort"></a>
* `statusPort` - integer, optional, default is [project.gretty.statusPort](Configuration#statusPort).
  Defines TCP-port used by Jetty process to send status to Gretty.
<a name="contextPath"></a>
* `contextPath` - string, optional, default is [project.gretty.contextPath](Configuration#contextPath).
  Defines context path for the web-application. "contextPath" affects only jettyRun[War][Debug], jettyStart[War][Debug] tasks. If you assemble WAR file and deploy it to some servlet container, you'll have to define context path by means of that container.
<a name="initParameter"></a>
* `initParameter` - function(String key, String value), optional, multiple. 
  Defines web-application initialization parameter(s). It has the same meaning/effect as /web-app/servlet/init-param element in "web.xml". You can specify more than one initParameter. When initParameter was not called, GrettyStartTask borrows init-parameters from gretty configuration.
<a name="realm"></a>
* `realm` - string, optional.
  Defines security realm for the given web-application. When not specified, GrettyStartTask borrows realm definition from gretty configuration. See more information in chapter [Security Realms](Security-realms). 
<a name="realmConfigFile"></a>
* `realmConfigFile` - string or java.io.File, optional.
  Defines properties file, containing security realm properties. When realmConfigFile is relative, Gretty tries to resolve it against project.webAppDir. When not specified, GrettyStartTask borrows realm definition from gretty configuration. See more information in chapter [Security Realms](Security-realms).
<a name="jettyXmlFile"></a>
* `jettyXmlFile` - string or java.io.File, optional, default is [project.gretty.jettyXmlFile](Configuration#jettyXmlFile).
  Defines name and/or location of "jetty.xml" file. See more information in chapter [jetty.xml support](jetty.xml-support).
<a name="jettyEnvXmlFile"></a>
* `jettyEnvXmlFile` - string or java.io.File, default is [project.gretty.jettyEnvXmlFile](Configuration#jettyEnvXmlFile).
  Defines name and/or location of "jetty-env.xml" file. See more information in chapter [jetty-env.xml support](jetty-env.xml-support).
<a name="onStart"></a>
* `onStart` - function(Closure), optional, multiple. 
  Defines closure to be called just before jetty server is started.
<a name="onStop"></a>
* `onStop` - function(Closure), optional, multiple.
  Defines closure to be called just after jetty server is stopped.
<a name="scanInterval"></a>
* `scanInterval` - integer, optional, default is [project.gretty.scanInterval](Configuration#scanInterval).
  Defines hot-deployment scan interval, in seconds. See more information in chapter [Hot deployment](Hot-deployment).
<a name="scanDir"></a>
* `scanDir` - function(String) or function(java.io.File), optional, multiple. 
  Adds a directory to the list of directories scanned by hot-deployment. See more information in chapter [Hot deployment](Hot-deployment).
<a name="onScan"></a>
* `onScan` - function(Closure), optional, multiple.
  Defines closure to be called on hot-deployment scan. See more information in chapter [Hot deployment](Hot-deployment).
<a name="onScanFilesChanged"></a>
* `onScanFilesChanged` - function(Closure), optional, multiple.
  Defines closure to be called whenever hot-deployment detects that files or folders were changed. See more information in chapter [Hot deployment](Hot-deployment).
<a name="fastReload"></a>
* `fastReload` - boolean or function(String) or function(java.io.File) or function(Map), optional, multiple. 
  - when boolean, enables/disables fast-reload of the default directories.
  Defines which folders are to be fast-reloaded on change, i.e. copied to running webapp without restarting webapp. See more information in chapter [Fast reload](Fast-reload).
<a name="logbackConfigFile"></a>
* `logbackConfigFile` defines the absolute or relative path to logback configuration file (.groovy or .xml). See more information in chapter [Logging](Logging).
<a name="loggingLevel"></a>
* `loggingLevel` defines slf4j logging-level for jetty process. See more information in chapter [Logging](Logging).
<a name="consoleLogEnabled"></a>
* `consoleLogEnabled` defines, whether log messages are written to the terminal. See more information in chapter [Logging](Logging).
<a name="fileLogEnabled"></a>
* `fileLogEnabled` defines, whether log messages are written to the log-file. See more information in chapter [Logging](Logging).
<a name="logFileName"></a>
* `logFileName` defines log file name (without path). See more information in chapter [Logging](Logging).
<a name="logDir"></a>
* `logDir` defines directory, where log file is created. See more information in chapter [Logging](Logging).
<a name="integrationTestTask"></a>
* `integrationTestTask` defines name of existing gradle task, which gretty "encloses" with jetty start/stop. See more information in chapter [Integration tests support](Integration-tests-support).
<a name="jvmargs"></a>
* `jvmArgs` defines the JVM arguments which will be passed to the Jetty process when it starts. 
<a name="classPath"></a>
* `classPath` defines a list of URLs which will be passed as classpath to the Jetty process. Default is project's runtime classpath.
<a name="inplaceResourceBase"></a>
* `inplaceResourceBase` defines a directory to be used for inplace web-app (i.e. when `inplace == true`). Default is `"${project.buildDir}/inplaceWebapp"`.
<a name="warResourceBase"></a>
* `warResourceBase` defines a WAR file to be used for WAR web-app (i.e. when `inplace == false`). Default is `project.ext.finalWarPath ?: project.tasks.war.archivePath`.
<a name="executorService"></a>
* `executorService` defines an ExecutorService to be used for asynchronous communication to Jetty process. Default is `project.ext.executorService ?: Executors.newSingleThreadExecutor()`.

GrettyStartTask workflow is illustrated by the following state diagram:

![GrettyStartTask_StateDiagram.svg](http://akhikhl.github.io/gretty/media/GrettyStartTask_StateDiagram.svg "GrettyStartTask Diagram")
