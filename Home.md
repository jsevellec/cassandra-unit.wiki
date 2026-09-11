# This wiki is retired

CassandraUnit's documentation now lives **in the repository**, where it is versioned with the code
and reviewed alongside it.

## → **[Read the documentation](https://github.com/jsevellec/cassandra-unit/blob/main/docs/)**

| | |
|---|---|
| [Getting started](https://github.com/jsevellec/cassandra-unit/blob/main/docs/getting-started.md) | dependency, the mandatory surefire setup, a first test |
| [Datasets](https://github.com/jsevellec/cassandra-unit/blob/main/docs/datasets.md) | writing `.cql` scripts, keyspace create/drop control |
| [Embedded server](https://github.com/jsevellec/cassandra-unit/blob/main/docs/embedded-server.md) | the `EmbeddedCassandraServerHelper` API |
| [Spring integration](https://github.com/jsevellec/cassandra-unit/blob/main/docs/spring.md) | annotations and listeners |
| [Troubleshooting](https://github.com/jsevellec/cassandra-unit/blob/main/docs/troubleshooting.md) | failure modes whose messages hide the cause |
| [Migrating from 4.x](https://github.com/jsevellec/cassandra-unit/blob/main/docs/migrating-from-4.md) | everything removed or changed in 5.0.0 |

## Why

These pages had drifted for years. They advertised version `3.7.1.1-SNAPSHOT`, pointed at a
snapshot repository that no longer exists, and showed a `DataLoader` class and
`@EmbeddedCassandra(clusterName=…, host=…, port=…)` attributes that are not part of the API.
A wiki cannot be reviewed in a pull request or tied to a release, so it drifts the moment the code
moves. Documentation in the repository cannot.

Every page here now points at its replacement. The old text remains in each page's history.
