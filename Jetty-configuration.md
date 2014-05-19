When you apply Gretty plugin, it adds extension object `gretty` to the project. It supports the following properties:

```groovy
gretty {
  port = 8080
  servicePort = 9900
  statusPort = 9901
  contextPath = '/myWebApp'
  initParameter 'param1', 'buildTimeEvaluationParameter'
  initParameter 'param2', { 'lazyEvaluationParameter' }
  realm 'auth'
  realmConfigFile 'WEB-INF/jetty-realm.properties'
  jettyXmlFile 'jetty.xml'
  jettyEnvXmlFile 'jetty-env.xml'
  onStart {
    println 'Jetty start'
  }
  onStop {
    println 'Jetty stop'
  }
  overlay ':ProjectA'
  overlay ':ProjectB'
  scanInterval = 5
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
  logFileName = "${project.name}.log"
  logDir = "${System.getProperty('user.home')}/logs"
  integrationTestTask = 'integrationTest'
  jvmArgs = ['-Xms256m', '-Xmx512m']
}
```

<a name="port"></a>
* `port` - integer, optional, default is 8080.<br>
  Defines TCP-port used by Jetty for incoming HTTP-requests.
<a name="servicePort"></a>
* `servicePort` - integer, optional, default is 9900.<br>
  Defines TCP-port used by Gretty to send commands to Jetty process.
<a name="statusPort"></a>
* `statusPort` - integer, optional, default is 9901.<br>
  Defines TCP-port used by Jetty process to send status to Gretty.
<a name="contextPath"></a>
* `contextPath` - string, optional, default is `project.name`.
  Defines context path for the web-application. `contextPath` affects only jettyRun[War][Debug], jettyStart[War][Debug] tasks. If you assemble WAR file and deploy it to some servlet container, you must define context path by means of that container.
<a name="initParameter"></a>
* `initParameter` function(String key, String value), optional, multiple.<br>
  Defines web-application initialization parameter(s). It has the same meaning/effect as /web-app/servlet/init-param element in "web.xml". You can specify more than one initParameter.
<a name="realm"></a>
* `realm` - string, optional.<br>
  Defines security realm for the given web-application.<br>
  See more information in chapter [Security Realms](Security-realms).
<a name="realmConfigFile"></a>
* `realmConfigFile` - string or java.io.File, optional.<br>
  Defines properties file, containing security realm properties.<br>
  See more information in chapter [Security Realms](Security-realms).
<a name="jettyXmlFile"></a>
* `jettyXmlFile` - string or java.io.File, optional, default is "jetty.xml".<br>
  Defines name and/or location of "jetty.xml" file.<br>
  See more information in chapter [jetty.xml support](jetty.xml-support).
<a name="jettyEnvXmlFile"></a>
* `jettyEnvXmlFile` - string or java.io.File, optional, default is "jetty-env.xml".<br>
  Defines name and/or location of "jetty-env.xml" file.<br>
  See more information in chapter [jetty-env.xml support](jetty-env.xml-support).
<a name="onStart"></a>
* `onStart` - function(Closure), optional, multiple.<br>
  Defines closure to be called just before jetty server is started. 
<a name="onStop"></a>
* `onStop` - function(Closure), optional, multiple.<br>
  Defines closure to be called just after jetty server is stopped.
<a name="overlay"></a>
* `overlay` - string, optional, multiple.<br>
  Defines another project as WAR overlay source.<br>
  See more information in chapter [WAR Overlays](War-overlays).
<a name="scanInterval"></a>
* `scanInterval` - integer, optional, default is zero.<br>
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
* `logbackConfigFile` - string, optional.<br>
  Defines the absolute or relative path to logback configuration file (.groovy or .xml).<br>
  See more information in chapter [Logging](Logging).
<a name="loggingLevel"></a>
* `loggingLevel` - string, optional, default is 'INFO'.<br>
  Defines slf4j logging-level for jetty process.<br>
  See more information in chapter [Logging](Logging).
<a name="consoleLogEnabled"></a>
* `consoleLogEnabled` - boolean, optional, default is true.<br>
  Defines, whether log messages are written to the terminal.<br>
  See more information in chapter [Logging](Logging).
<a name="fileLogEnabled"></a>
* `fileLogEnabled` - boolean, optional, default is true.<br>
  Defines, whether log messages are written to the log-file.<br>
  See more information in chapter [Logging](Logging).
<a name="logFileName"></a>
* `logFileName` - string, optional, default is `"${project.name}.log"`.<br>
  Defines log file name (without path).<br>
  See more information in chapter [Logging](Logging).
<a name="logDir"></a>
* `logDir` - string, optional, default is `"${System.getProperty('user.home')}/logs"`.<br>
  Defines directory, where log file is created.<br>
  See more information in chapter [Logging](Logging).
<a name="integrationTestTask"></a>
* `integrationTestTask` - string, optional.<br>
  Defines name of existing gradle task, which gretty "encloses" with jetty start/stop.<br>
  See more information in chapter [Integration tests support](Integration-tests-support).
<a name="jvmargs"></a>
* `jvmArgs` - List<String>, optional.<br>
  Defines JVM arguments for Jetty process.
