Gretty provides you a very simple way to start jetty before integration tests and stop it after.
All you have to do is to specify "integrationTestTask" property:

```groovy
gretty {
  // ...
  integrationTestTask = 'integrationTest' // name of existing gradle task
  // ...
}
```

and then do "gradle integrationTest" from command-line.

As a side effect, gretty starts jetty before the given task and stops it after.

**Attention:** gretty does not define integration test task nor does it augment it in any way. All it does is start and stop jetty.

See also: tasks [jettyBeforeIntegrationTest](jettybeforeintegrationtest) and [jettyAfterIntegrationTest](jettyafterintegrationtest).
