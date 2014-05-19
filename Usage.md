Add the following to "build.gradle" of your web-app:

```groovy
apply from: 'https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty.plugin'
```

That's all! Now you can start your web-app with the command:

```bash
gradle jettyRun
```

you can also use other [tasks for running and debugging](Home#supportedTasks) your web-app or [configure Gretty](GrettyConfiguration) to your needs.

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

If you experience problems starting Gretty, first look into [troubleshooting](Troubleshooting) section. If it does not help, raise an issue at [Gretty issue tracker](https://github.com/akhikhl/gretty/issues) or [send an email](mailto:akhikhl@gmail.com) to Gretty developer.

All versions of gretty are available at jcenter and maven central under the group 'org.akhikhl.gretty'.
