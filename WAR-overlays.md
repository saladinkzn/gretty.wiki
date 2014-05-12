When you add "overlay" property to gretty configuration:

```groovy
gretty {
  // ...
  overlay ':overlay1'
  overlay ':overlay2'
  // ...
}
```

the mentioned projects are added to current project as *overlay sources*. This produces the following effects:

1. When performing jettyRun[War][Debug] and jettyStart[War][Debug], runtime classpath of overlay sources is added to the current project. Classpath of the current project has priority.
2. When assembling WAR file, overlay sources are added (overlayed) to the current project. The files of the current project have priority over overlay source files. This allows to effectively customize web-application.

You can specify more than one overlay source.

Note that "overlay" property "understands" only gradle projects of the same project tree as an input. You can not specify maven artifacts as overlay sources.

Gretty sources contain example programs, demonstrating use of overlays:

- ["grettyOverlay7"](https://github.com/akhikhl/gretty/tree/master/examples/grettyOverlay7)
- ["grettyOverlay8"](https://github.com/akhikhl/gretty/tree/master/examples/grettyOverlay8)
- ["grettyOverlay9"](https://github.com/akhikhl/gretty/tree/master/examples/grettyOverlay9)

