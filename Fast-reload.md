There are cases, when restart of the web-application on resource change is not optimal (too slow).
Specifically for such cases Gretty implements "fast reload" feature.

Gretty fast reload assumes the following defaults:

* [fastReload](Gretty-configuration#fastReload) property is set to false, that means that fast reload feature is disabled. Effect: any resource changes will cause full restart of web-application (as far as scanInterval is specified, see [Hot deployment](Hot-deployment)).

* Fast reload always excludes the following files: `'*.jar', '*.class', 'web.xml', 'web-fragment.xml', 'jetty.xml', 'jetty-env.xml', 'WEB-INF/lib/**', 'WEB-INF/classes/**'`. That means: these files, when changed, are always causing full restart of web-application.

You can simply enable fast reload feature by setting fastReload property to true:

```groovy
gretty {
  scanInterval = 1 // in seconds
  fastReload = true
}
```

Effect: webAppDir folder (which is typically src/main/webapp) is set as being fast-reloaded.
That means: whenever some files are changed within webAppDir, these files are copied into running webapp without webapp restart.

You can fine-tune fast reload by setting map properties for fastReload property:

```groovy
gretty {
  scanInterval = 1 // in seconds
  fastReload baseDir: 'xyz', pattern: /.*\.html/, excludesPattern: /abc\.html/
}
```

- "baseDir" is required and should have type String or java.io.File. If baseDir represents a relative path, gretty tries  to find corresponding existing folder in the following directories:

  - `"$project.projectDir"`
  - `"$project.webAppDir"`
  - `"$project.buildDir/classes/main"`
  - `"$project.buildDir/resources/main"`
  
  each resolved subfolder within these folders is added to fast reload.
  
- "pattern" is optional and should have type String or java.util.regex.Pattern. 
  - If "pattern" is not specified, then all files within baseDir are fast-reloaded. 
  - If "pattern" is specified, then only the files, whose relative (to baseDir) paths satisfy "pattern", are fast-reloaded, other files are full-reloaded.
  
- "excludesPattern" is optional and should have type String or java.util.regex.Pattern. 
  - If "excludesPattern" is not specified, then "pattern" fully defines which files are fast-reloaded. 
  - If "excludesPattern" is specified, then those files whose relative (to baseDir) paths satisfy "excludesPattern", are not fast-reloaded. 
  "excludesPattern" is always applied after "pattern".
  
You can add more than one fastReload specification. In such case all specified folders are fast-reloaded.
