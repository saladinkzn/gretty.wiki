Since version 0.0.23 Gretty link:HTTPS-support[supports HTTPS protocol] out-of-the-box.

=== Simplest syntax

[source,groovy]
----
gretty {
  httpsEnabled = true
}
----

==== Effect

On first run:

. Gretty generates 1024-bit RSA key
. Gretty generates self-signed X.509 certificate using "SHA256WithRSA" signature algorithm
. Gretty writes certificate to the file "${project.buildDir}/ssl/cert"
. Gretty generates random passwords for key-store and key-manager
. Gretty adds key and certificate to a new key-store, using key-manager password
. Gretty writes key-store to the file "${project.buildDir}/ssl/keystore", using key-store password
. Gretty saves key-store and key-manager passwords to the file "${project.buildDir}/ssl/properties"
. Gretty uses key-store "${project.buildDir}/ssl/keystore" for configuring HTTPS-connector
. Gretty starts Jetty server with two connectors: HTTP, listening to httpPort (default 8080) and HTTPS, listening to httpsPort (default 8443).

On consequent runs:

. Gretty reads key-store and key-manager passwords from the file "${project.buildDir}/ssl/properties"
. Gretty uses key-store "${project.buildDir}/ssl/keystore" for configuring HTTPS-connector
. Gretty starts Jetty server with two connectors: HTTP, listening to httpPort (default 8080) and HTTPS, listening to httpsPort (default 8443).

[NOTE]
====
When you open HTTPS page in browser for the first time, you typically see the message:
http://akhikhl.github.io/gretty/media/Connection_is_untrusted.png
The message is caused by the fact that Gretty uses self-signed certificate, not chained to http://en.wikipedia.org/wiki/Certificate_authority[Certificate Authority (CA)].
After you click "I understand the risks" and accept the certificate, the web-browser shows your web-app.
====

[IMPORTANT]
====
This is OK for development environment, but not OK for production
====
