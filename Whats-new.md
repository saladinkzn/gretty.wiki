# What's new in Gretty:

### Version 0.0.15

- Introduced [fastReload property](Configuration#fastreload) in plugin extension.

- Fixed compatibility with JDK 8 issues.

### Version 0.0.14

- Introduced [jvmArgs property](Configuration#jvmargs) in plugin extension.

### Version 0.0.13

- Implemented [support of web fragments](Web-fragments-support)
- Implemented integration tests for most of the examples
- Introduced bintray publishing configuration in build.gradle

### Version 0.0.12

- Implemented [support of integration tests](Integration-tests-support)

### Version 0.0.11

- Introduced plugin extension property ["logbackConfigFile"](Configuration#logbackconfigfile)
  (in response to [issue #6](https://github.com/akhikhl/gretty/issues/6) "Possibility to provide custom logback.xml or logback.groovy configuration")

### Version 0.0.10

- Fixed overlay WAR generation.
- Upgraded to logback version 1.1.1 and slf4j version 1.7.6.
- Updated documentation.

### Version 0.0.9

- Implemented out-of-the-box [JEE annotations support](JEE-annotations-support).
- Various bug-fixes.

### Version 0.0.8

- Implemented support of [jetty.xml](jetty.xml-support) and [jetty-env.xml](jetty-env.xml-support).

### Version 0.0.7

- Implemented accurate re-configuration of logback loggers and appenders on hot-deployment.

### Version 0.0.6

- Implemented support of [multiple jetty versions and multiple servlet API versions](Switching-between-jetty-and-servlet-API-versions).

### version 0.0.5

- Implemented [debugger support](Debugger-support) and [logging](Logging).

### Version 0.0.4

- Implemented support of [hot deployment](Hot-deployment).
