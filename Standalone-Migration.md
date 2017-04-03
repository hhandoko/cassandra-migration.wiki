## Standalone Migration

`cassandra-migration` supports running standalone migrations by invoking the uber-jar. It is available on [Maven Central] or from the [Releases] page.

Logging level can be set by passing the following arguments:
* `INFO`: This is the default
* `DEBUG`: `-X`
* `WARNING`: `-q`

Configuration can be set by passing in system properties JVM arguments, or by using a centralised configuration file. Refer to the [Configuration / Options] page for more information.

Example using system properties JVM arguments:
``` shell
java -jar \
-Dcassandra.migration.scripts.locations=filesystem:target/test-classes/migration/integ \
-Dcassandra.migration.table.prefix=another_app_ \
-Dcassandra.migration.cluster.contactpoints=localhost \
-Dcassandra.migration.cluster.port=9147 \
-Dcassandra.migration.cluster.username=cassandra \
-Dcassandra.migration.cluster.password=cassandra \
-Dcassandra.migration.keyspace.name=cassandra_migration_test \
-Dcassandra.migration.keyspace.consistency=QUORUM \
target/*-jar-with-dependencies.jar migrate
```

and an example using centralised configuration file:
``` shell
java -jar \
-Dconfig.file=src/test/application.test.conf \
target/*-jar-with-dependencies.jar migrate
```

Refer to [reference.conf] to examine the reference configuration, or [application.test.conf] or [application.it-test.conf] for an example usage within the test context.

[application.it-test.conf]: https://github.com/builtamont-oss/cassandra-migration/blob/master/src/test/resources/application.it-test.conf
[application.test.conf]: https://github.com/builtamont-oss/cassandra-migration/blob/master/src/test/resources/application.test.conf
[Configuration / Options]: https://github.com/builtamont-oss/cassandra-migration/wiki/Configuration-Options
[Maven Central]: http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.builtamont%22%20AND%20a%3A%22cassandra-migration%22
[reference.conf]: https://github.com/builtamont-oss/cassandra-migration/blob/master/src/main/resources/reference.conf
[Releases]: https://github.com/builtamont-oss/cassandra-migration/releases