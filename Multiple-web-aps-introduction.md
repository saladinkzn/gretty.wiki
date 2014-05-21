Gretty can start arbitrary number of web-apps: either projects or compiled WARs. This feature works nicely with integration tests and debugging and is fully configurable/customizable.

The central concept of Multiple web-apps feature is *farm* - a collection of web-apps, that should run together.

There are two ways to define and use farms:

* Default farm is automatically created for you by jetty. You may add artbitrary web-apps to it and then invoke farm-specific tasks: farmRun, farmRunDebug, etc. Note that farm-specific tasks are not using gretty tasks (jettyRun, jettyRunDebug, etc.), but they understand and use gretty configurations.

* Named farms, which you create yourself in gradle script. You can add as many named farms as you want, and you can add web-apps to farms in arbitrary constellations. Each named farm provides a specific set of farm tasks. For example, if you define farm with name "XYZ", there will be new tasks farmRunXYZ, farmRunDebugXYZ, etc. available.

If this is what you need, proceed to link:Multiple-web-apps-simplest-setup[Multiple web apps simplest setup].

