> **This page has moved.**
>
> CassandraUnit's documentation now lives in the repository, so that it is versioned with the code
> and reviewed alongside it. This wiki is no longer maintained — everything on it described
> CassandraUnit 3.x/4.x, and much of it documented classes and options that no longer exist.

## This feature was removed

The `cu-loader` and `cu-starter` command line tools were removed in 5.0.0. `cu-starter` had in fact
never worked: it read a `samples/cassandra.yaml` that the distribution did not ship, swallowed the
resulting error and exited successfully. Neither tool had any test coverage.

Drive [`EmbeddedCassandraServerHelper`](https://github.com/jsevellec/cassandra-unit/blob/main/docs/embedded-server.md) from code instead.

See **[Migrating from 4.x](https://github.com/jsevellec/cassandra-unit/blob/main/docs/migrating-from-4.md)** for what to do instead, and
**[the documentation index](https://github.com/jsevellec/cassandra-unit/blob/main/docs/)** for everything else.

---

*The content that used to be here is still available in this wiki's
[page history](https://github.com/jsevellec/cassandra-unit/wiki/How-to-use-it-in-command-line/_history).*
