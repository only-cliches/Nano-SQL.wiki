# THESE DOCS ARE DEPRECIATED, PLEASE USE OFFICIAL DOCS. [docs.nanoSQL.io](https://docs.nanosql.io)
These pages will be deleted soon. 

NanoSQL is an extendable RDBMS for the browser and NodeJS.

Supported commands are `GROUP BY`, `ORDER BY`, `HAVING`, `SELECT`, `WHERE`, `JOIN`, `DROP`, `UPSERT`, `DELETE`, `SHOW TABLES` and `DESCRIBE`.  

When you use NanoSQL you should follow these steps:

1. [Setup Database](https://github.com/ClickSimply/Nano-SQL/wiki/1.-Setup)
2. [Query Database](https://github.com/ClickSimply/Nano-SQL/wiki/2.-Query)

You can also read specific details about the built in [default database driver](https://github.com/ClickSimply/Nano-SQL/wiki/4.-Default-Store) and how to use [events and import/export data](https://github.com/ClickSimply/Nano-SQL/wiki/3.-Advanced).

## Drivers

Driver support was a major goal of NanoSQL from the beginning, the idea being you can take the exact same syntax used in NanoSQL and apply any number of backend storage systems depending on your needs.  It's a lot like [Knex](https://github.com/tgriesser/knex), except NanoSQL includes it's own memory database by default and makes no attempt to take advantage of all features of SQL, only the common ones.

Currently there is only one driver you can use (the built in one), with more in progress:

| Type      | Description                                                              | Node | Browser |
|-----------|--------------------------------------------------------------------------|------|---------|
| [Default](https://github.com/ClickSimply/Nano-SQL/wiki/4.-Default-Store) | Runs anywhere, can persist to IndexedDB in the browser or Level DB in Node | ✓    | ✓       |
| [SQLite](https://github.com/ClickSimply/Nano-SQL/wiki/5.-SQLite)  | WIP (Coming very soon)            | ✓    | ✕       |
| LevelDB Cordova  | Planned           | ✕    | ✕       |
| MySQL  | Planned            | ✓    | ✕       |
| Cassandra  | Planned            | ✓    | ✕       |