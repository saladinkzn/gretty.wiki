When you apply Gretty, it facilitates project with the following configuration:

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
  logFileName = project.name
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
* `onStart` defines closure to be called just before jetty server is started.
<a name="onStop"></a>
* `onStop` defines closure to be called just after jetty server is stopped.
<a name="overlay"></a>
* `overlay` defines another project as WAR overlay source. See more information in chapter [WAR Overlays](War-overlays).
<a name="scanInterval"></a>
* `scanInterval` defines hot-deployment scan interval, in seconds. See more information in chapter [Hot deployment](Hot-deployment).
<a name="scanDir"></a>
* `scanDir` defines one or more directories, scanned by hot-deployment. See more information in chapter [Hot deployment](Hot-deployment).
<a name="onScan"></a>
* `onScan` defines closure to be called on hot-deployment scan. See more information in chapter [Hot deployment](Hot-deployment).
<a name="onScanFilesChanged"></a>
* `onScanFilesChanged` defines closure to be called whenever hot-deployment detects that files or folders were changed. See more information in chapter [Hot deployment](Hot-deployment).
<a name="fastReload"></a>
* `fastReload` defines which folders are to be fast-reloaded on change, i.e. copied to running webapp without restarting webapp. See more information in chapter [Fast reload](Fast-reload).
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
