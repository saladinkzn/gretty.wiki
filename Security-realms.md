Gretty configuration supports two properties related to Jetty realms:

```groovy
gretty {
  // ...
  realm 'auth'
  realmConfigFile 'WEB-INF/jetty-realm.properties'
  // ...
}
```

`realm` property defines security realm for the given web-application. When specified, it must match 
/web-app/login-config/realm-name element in "web.xml".

`realmConfigFile` property defines relative (to web-application root) path to the properties file, 
containing properties for HashLoginService. See more information to that at http://wiki.eclipse.org/Jetty/Tutorial/Realms.

`realm` and `realmConfigFile` affect only jettyRun[War][Debug], jettyStart[War][Debug] tasks. If you assemble WAR file and deploy it to some servlet container, you must define security realms by means of that container.

Gretty contains example programs, demonstrating use of Jetty realms:

- ["securityRealm7"](https://github.com/akhikhl/gretty/tree/master/examples/securityRealm7)
- ["securityRealm8"](https://github.com/akhikhl/gretty/tree/master/examples/securityRealm8)
- ["securityRealm9"](https://github.com/akhikhl/gretty/tree/master/examples/securityRealm9)

