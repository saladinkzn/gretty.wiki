Internal task, please, don't invoke it on command line!

Gretty automatically defines and invokes this task, when you define ["integrationTestTask"](Integration-tests-support) property.

### Effects

1. Embedded jetty starts in separate java process against compiled classes and their dependencies and listens for HTTP-requests on [port](Gretty-configuration#port) (default 8080).
2. Gradle script waits until jetty is online.
3. Gradle script proceeds to integration test task.

See also: [integration tests support](Integration-tests-support).
