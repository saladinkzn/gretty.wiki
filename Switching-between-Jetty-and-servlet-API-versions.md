To use specific version of jetty and servlet API, add one of the following to "build.gradle" of your web-application (instead of 'gretty.plugin'):

```groovy
apply from: 'https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty7.plugin'
```

  This adds jetty 7.6.14.v20131031 and servlet API 2.5 to the web-application.

```groovy
apply from: 'https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty8.plugin'
```

  This adds jetty 8.1.8.v20121106 and servlet API 3.0.1 to the web-application.

```groovy
apply from: 'https://raw.github.com/akhikhl/gretty/master/pluginScripts/gretty9.plugin'
```

  This adds jetty 9.1.0.v20131115 and servlet API 3.1.0 to the web-application.
  
**Attention:** please *do not* add several variants of grettyX.plugin at the same time. Only one of the abovementioned plugins should be used in the same web-application.

Of course, you can download any of these scripts from github to the project folder and include it like this:

```groovy
apply from: 'gretty7.plugin'
```

or feel free copying (and modifying) the declarations from this script to your "build.gradle".
