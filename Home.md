NanoSQL is an extendable RDBMS for the browser and NodeJS.

Supported commands are `GROUP BY`, `ORDER BY`, `HAVING`, `SELECT`, `WHERE`, `JOIN`, `DROP`, `UPSERT`, `DELETE`, `SHOW TABLES` and `DESCRIBE`.  

When you use NanoSQL you should follow these steps:

1. [Setup Database](https://github.com/ClickSimply/Nano-SQL/wiki/1.-Setup)
2. [Query Database](https://github.com/ClickSimply/Nano-SQL/wiki/2.-Query)

You can also read specific details about the built in [memory database driver](https://github.com/ClickSimply/Nano-SQL/wiki/4.-Immutable-Store) and how to use [events and import/export data](https://github.com/ClickSimply/Nano-SQL/wiki/3.-Advanced).

## Drivers

Driver support was a major goal of NanoSQL from the beginning, the idea being you can take the exact same syntax used in NanoSQL and apply any number of backend storage systems depending on your needs.  It's a lot like [Knex](https://github.com/tgriesser/knex), except NanoSQL includes it's own memory database by default and makes no attempt to take advantage of all features of SQL, only the common ones.

Currently there are two drivers you can use, with more in progress:

| Type      | Description                                                              | Node | Browser |
|-----------|--------------------------------------------------------------------------|------|---------|
| [Immutable](https://github.com/ClickSimply/Nano-SQL/wiki/4.-Immutable-Store) | Runs anywhere, can persist to IndexedDB in the browser, used by default. | ✓    | ✓       |
| [SQLite](https://github.com/ClickSimply/Nano-SQL/wiki/5.-SQLite)  | WIP (Coming very soon)            | ✓    | ✕       |
| SQLite Cordova  | Planned           | ✕    | ✕       |
| MySQL  | Planned            | ✓    | ✕       |
| Cassandra  | Planned            | ✓    | ✕       |