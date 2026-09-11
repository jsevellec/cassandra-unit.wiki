> **This page has moved.**
>
> CassandraUnit's documentation now lives in the repository, so that it is versioned with the code
> and reviewed alongside it. This wiki is no longer maintained — everything on it described
> CassandraUnit 3.x/4.x, and much of it documented classes and options that no longer exist.

## This feature was removed

The XML, JSON and YAML dataset loaders were removed years ago, and 5.0.0 removes the last traces of
them — the `DataSetFileExtensionEnum` type and the `@CassandraDataSet(type = ...)` attribute.

**CQL scripts are the only supported dataset format.** See [Datasets](https://github.com/jsevellec/cassandra-unit/blob/main/docs/datasets.md).

See **[Migrating from 4.x](https://github.com/jsevellec/cassandra-unit/blob/main/docs/migrating-from-4.md)** for what to do instead, and
**[the documentation index](https://github.com/jsevellec/cassandra-unit/blob/main/docs/)** for everything else.

---

*The content that used to be here is still available in this wiki's
[page history](https://github.com/jsevellec/cassandra-unit/wiki/Available-dataSet-format/_history).*
