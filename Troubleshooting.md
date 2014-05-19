### GroovyCastException while starting web-app with Gretty

Don't try to apply from "grettyX-X.plugin" AND define classpath for gretty simultaneously:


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

Here the following happens: gradle loads gretty-plugin JARs twice, class-loading gets confused and you get exceptions like GroovyCastException.
