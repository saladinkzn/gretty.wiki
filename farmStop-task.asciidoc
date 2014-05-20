farmStop sends "stop" command to a running jetty server.

== Syntax

[source,bash]
----
gradle farmStop
----

== Effects

farmStop does not build source code, it only sends "stop" signal to
localhost:link:Farm-configuration#servicePort[servicePort]. Usually
farmStop is used to stop Gretty/Jetty process started by farmStart[War][Debug].

WARNING: do not try to stop JettyServer with farmStop, if it was started with jettyStart[War][Debug] or with farmStop from another farm. Reason is simple: each farm may redefine it's TCP-ports in farm configuration, so stop tasks of other farms (or non-farm jettyStop) may try to send commands to the incorrect port.