When you apply gretty-farm plugin, it adds +farm+ extension to the project. 
You can (but you don't have to) customize farm properties in gradle script:

[source,groovy]
----
farm {
  // ... properties
}
----

`farm` extension corresponds to _default farm_.

Default farm defines set of link:Farm-tasks[farm tasks]: farmRun, farmRunDebug, etc.

If you don't specify any properties in farm extension (or omit it altogether),
farm tasks run with reasonable defaults.

Farm extension consists of two parts:

* link:Farm-server-specific-properties[farm server-specific properties]
* link:Farm-web-app-list[farm web-app list]

See also: link:Home#Multiple-web-apps[Multiple web-apps].