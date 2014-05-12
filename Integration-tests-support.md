### Syntax

```groovy
gretty {
  // ...
  integrationTestTask = 'integrationTest' // name of existing gradle task
  // ...
}
```

### Effects

When you run `gradle integrationTest` from command-line, Gretty starts Jetty before `integrationTest` task and stops it after.

**Attention:** Gretty does not define integration test task nor does it augment it in any way. All it does is start and stop Jetty.

### Workflow

![integrationTest_StateDiagram.svg](http://akhikhl.github.io/gretty/media/integrationTest_StateDiagram.svg "integrationTest Diagram")

See also: [jettyBeforeIntegrationTest task](jettyBeforeIntegrationTest-task) and [jettyAfterIntegrationTest task](jettyAfterIntegrationTest-task).
