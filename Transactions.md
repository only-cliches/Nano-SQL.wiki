# THESE DOCS ARE DEPRECIATED, PLEASE USE OFFICIAL DOCS. [docs.nanoSQL.io](https://docs.nanosql.io)
These pages will be deleted soon. 

Transactions allow you to perform a series of operations very quickly by batching them together.

> **IMPORTANT** All the queries ran inside a transactions are executed in parallel, do NOT arrange the queries in such a way that they depend on each other or a specific execution order.

Here's a simple transaction example:

```ts
nSQL().doTransaction(function(transactionDB, complete) {

    // transactionDB holds a special nSQL variable used for transaction queries.
    // complete holds a callback function to call once you're done running transactions.

    // Transaction queries are identical to normal queries, except they DON'T return a promise
    transactionDB("users").query("upsert",{age:2}).where(["age", ">", 1]).exec();

    // ORM Updates are also supported
    // ORM rebuilds with ormUpdate("rebuild") are NOT supported, run them manually after the transaction if needed
    transactionDB("posts").ormUpdate("add", "users", [1,2]).where(["id", "=", 3]).exec(); 

    /*
        transactionDB only supports .query and .ormUpdate
        import/export functions like loadJS already use transactions so aren't supported.
        select and related modifiers like orderBy aren't supported in transactions.
    */ 

    complete(); // Ready to run the transaction

}).then(function(results) {
    console.log(results);
});

```

> The transaction data is stored in memory before it's shifted into the database, if you plan to move around millions of records you'll likely crash your browser/node with a stack overflow error.  Transactions should be moving no more than tens of thousands of records per transaction to keep things safe.