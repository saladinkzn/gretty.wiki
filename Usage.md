Add the following to "build.gradle" of your web-application:

```groovy
apply from: 'https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty.plugin'
```

then do "gradle jettyRun" from command-line.

Alternatively, you can download the script from https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty.plugin 
to the project folder and include it like this:

```groovy
apply from: 'gretty.plugin'
```

or feel free copying (and modifying) the declarations from this script to your "build.gradle", like this:

```groovy
buildscript {
  repositories {
    jcenter()
  }
  
  dependencies {
    classpath 'org.akhikhl.gretty:gretty-plugin:+'
  }
}

repositories {
  jcenter()
}

apply plugin: 'gretty'
```

* **Gotcha:** don't try to apply from "grettyX-X.plugin" AND define classpath for gretty simultaneously:

  ```groovy
  // ATTENTION: this script does not work! It contains error!
  buildscript {
    repositories {
      jcenter()
    }
    
    dependencies {
      classpath 'org.akhikhl.gretty:gretty-plugin:+'
    }
  }

  repositories {
    jcenter()
  }

  apply from: 'https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty.plugin'
  ```
  The following happens, when you try to use this script: gradle loads gretty-plugin JARs twice, class-loading gets confused and you get exceptions like GroovyCastException.

All versions of gretty are available at jcenter and maven central under the group 'org.akhikhl.gretty'.
