## What is it?

`cassandra-migration` is a simple and lightweight [Apache Cassandra] and [DataStax Enterprise] database schema migration tool. It is designed to work similar to [Flyway] with support for both plain CQL and Java-based migrations, using [DataStax's Cassandra Java driver] in its implementation.

## Limitations

**The tool does not roll back the database upon migration failure.** You're expected to manually restore backup.

[Apache Cassandra]: http://cassandra.apache.org/
[DataStax's Cassandra Java driver]: https://github.com/datastax/java-driver
[DataStax Enterprise]: https://www.datastax.com/products/datastax-enterprise
[Flyway]: https://flywaydb.org/