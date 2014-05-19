Internal task, please, don't invoke it on command line!

Gretty automatically defines and invokes this task, when you define ["integrationTestTask"](Integration-tests-support) property.

### Effects

1. Sends "stop" signal to localhost:[servicePort](Gretty-configuration#servicePort) (default 9900).
2. When "stop" signal comes, jetty process stops.
3. Gradle script waits for jetty process to complete.
4. Gradle script continues normal execution of tasks.

See also: [integration tests support](Integration-tests-support).
