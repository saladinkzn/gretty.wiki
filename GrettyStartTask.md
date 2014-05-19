This is task class you can instantiate and configure in your gradle scripts. Many standard Gretty tasks are actually instances of this class.

**Attention:** this is "low-level" class. You will have to program properties and dependencies on other tasks yourself. If this is too much and you want that "things just work", consider using [jettyRun task](jettyRun-task) or other [supported tasks](Gretty-tasks).

### Syntax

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

### Properties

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
* `port` - integer, optional, default is [project.gretty.port](Gretty-configuration#port).<br>
  Defines TCP-port used by Jetty for incoming HTTP-requests.
<a name="servicePort"></a>
* `servicePort` - integer, optional, default is [project.gretty.servicePort](Gretty-configuration#servicePort).<br>
  Defines TCP-port used by Gretty to send commands to Jetty process.
<a name="statusPort"></a>
* `statusPort` - integer, optional, default is [project.gretty.statusPort](Gretty-configuration#statusPort).<br>
  Defines TCP-port used by Jetty process to send status to Gretty.
<a name="contextPath"></a>
* `contextPath` - string, optional, default is [project.gretty.contextPath](Gretty-configuration#contextPath).<br>
  Defines context path for the web-application. "contextPath" affects only jettyRun[War][Debug], jettyStart[War][Debug] tasks. If you assemble WAR file and deploy it to some servlet container, you'll have to define context path by means of that container.
<a name="initParameter"></a>
* `initParameter` - function(String key, String value), optional, multiple.<br>
  Defines web-application initialization parameter(s). It has the same meaning/effect as /web-app/servlet/init-param element in "web.xml". You can specify more than one initParameter. When initParameter was not called, GrettyStartTask borrows init-parameters from gretty configuration.
<a name="realm"></a>
* `realm` - string, optional.<br>
  Defines security realm for the given web-application. When not specified, GrettyStartTask borrows realm definition from gretty configuration.<br>
  See more information in chapter [Security Realms](Security-realms). 
<a name="realmConfigFile"></a>
* `realmConfigFile` - string or java.io.File, optional.<br>
  Defines properties file, containing security realm properties. When realmConfigFile is relative, Gretty tries to resolve it against project.webAppDir. When not specified, GrettyStartTask borrows realm definition from gretty configuration.<br>
  See more information in chapter [Security Realms](Security-realms).
<a name="jettyXmlFile"></a>
* `jettyXmlFile` - string or java.io.File, optional, default is [project.gretty.jettyXmlFile](Gretty-configuration#jettyXmlFile).<br>
  Defines name and/or location of "jetty.xml" file.<br>
  See more information in chapter [jetty.xml support](jetty.xml-support).
<a name="jettyEnvXmlFile"></a>
* `jettyEnvXmlFile` - string or java.io.File, default is [project.gretty.jettyEnvXmlFile](Gretty-configuration#jettyEnvXmlFile).<br>
  Defines name and/or location of "jetty-env.xml" file.<br>
  See more information in chapter [jetty-env.xml support](jetty-env.xml-support).
<a name="onStart"></a>
* `onStart` - function(Closure), optional, multiple.<br>
  Defines closure to be called just before jetty server is started.
<a name="onStop"></a>
* `onStop` - function(Closure), optional, multiple.<br>
  Defines closure to be called just after jetty server is stopped.
<a name="scanInterval"></a>
* `scanInterval` - integer, optional, default is [project.gretty.scanInterval](Gretty-configuration#scanInterval).<br>
  Defines hot-deployment scan interval, in seconds.<br>
  See more information in chapter [Hot deployment](Hot-deployment).
<a name="scanDir"></a>
* `scanDir` - function(String) or function(java.io.File), optional, multiple.<br>
  Adds a directory to the list of directories scanned by hot-deployment.<br>
  See more information in chapter [Hot deployment](Hot-deployment).
<a name="onScan"></a>
* `onScan` - function(Closure), optional, multiple.<br>
  Defines closure to be called on hot-deployment scan.<br>
  See more information in chapter [Hot deployment](Hot-deployment).
<a name="onScanFilesChanged"></a>
* `onScanFilesChanged` - function(Closure), optional, multiple.<br>
  Defines closure to be called whenever hot-deployment detects that files or folders were changed.<br>
  See more information in chapter [Hot deployment](Hot-deployment).
<a name="fastReload"></a>
* `fastReload` - boolean or function(String) or function(java.io.File) or function(Map), optional, multiple.<br>
  Defines which folders are to be fast-reloaded on change, i.e. copied to running webapp without restarting webapp.
  - when boolean, enables/disables fast-reload of project.webAppDir.
  - when function(String) or function(java.io.File), enables fast-reload and adds the specified directory or file to fast-reloaded resources.
  - when function(Map), enables fast-reload and adds the specified directory to fast-reloaded resources, with additional specification of `pattern` and `excludesPattern` to fine-tune fast-reloading.<br>
  See more information in chapter [Fast reload](Fast-reload).
<a name="logbackConfigFile"></a>
* `logbackConfigFile` - string, optional, default is [project.gretty.logbackConfigFile](Gretty-configuration#logbackConfigFile).<br>
  Defines the absolute or relative path to logback configuration file (.groovy or .xml).<br>
  See more information in chapter [Logging](Logging).
<a name="loggingLevel"></a>
* `loggingLevel` - string, optional, default is [project.gretty.loggingLevel](Gretty-configuration#loggingLevel).<br>
  Defines slf4j logging-level for jetty process.<br>
  See more information in chapter [Logging](Logging).
<a name="consoleLogEnabled"></a>
* `consoleLogEnabled` - boolean, optional, default is [project.gretty.consoleLogEnabled](Gretty-configuration#consoleLogEnabled).<br>
  Defines, whether log messages are written to the terminal.<br>
  See more information in chapter [Logging](Logging).
<a name="fileLogEnabled"></a>
* `fileLogEnabled` - boolean, optional, default is [project.gretty.fileLogEnabled](Gretty-configuration#fileLogEnabled).<br>
  Defines, whether log messages are written to the log-file.<br>
  See more information in chapter [Logging](Logging).
<a name="logFileName"></a>
* `logFileName` - string, optional, default is [project.gretty.logFileName](Gretty-configuration#logFileName).<br>
  Defines log file name (without path).<br>
  See more information in chapter [Logging](Logging).
<a name="logDir"></a>
* `logDir` - string, optional, default is [project.gretty.logDir](Gretty-configuration#logDir).<br>
  Defines directory, where log file is created.<br>
  See more information in chapter [Logging](Logging).
<a name="jvmargs"></a>
* `jvmArgs` - List<String>, optional, default is [project.gretty.jvmArgs](Gretty-configuration#jvmArgs).<br>
  Defines JVM arguments for Jetty process.
<a name="classPath"></a>
* `classPath` - List<URL>, optional, default is project's runtime classpath.<br>
  Defines a classpath for Jetty process. 
<a name="inplaceResourceBase"></a>
* `inplaceResourceBase` - string, optional, default is `"${project.buildDir}/inplaceWebapp"`.<br>
  Defines a directory to be used for inplace web-app (i.e. when `inplace == true`).
<a name="warResourceBase"></a>
* `warResourceBase` - string, optional, default is `project.ext.finalWarPath ?: project.tasks.war.archivePath`.<br>
  Defines a WAR file to be used for WAR web-app (i.e. when `inplace == false`).
<a name="executorService"></a>
* `executorService` - java.util.concurrent.ExecutorService, optional, default is `project.ext.executorService ?: Executors.newSingleThreadExecutor()`.<br>
  Defines an ExecutorService to be used for asynchronous communication to Jetty process. 

### Workflow

![GrettyStartTask_StateDiagram.svg](http://akhikhl.github.io/gretty/media/GrettyStartTask_StateDiagram.svg "GrettyStartTask Diagram")

See also: [Gretty supported tasks](Gretty-tasks).
