> The features below are in development, do not use them until this notice has been removed.

Transactions allow you to perform a series of operations very quickly by batching them together.

With the history system enabled, you can even use transactions to batch multiple changes inside the same history point.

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

    // You can even do selects if you'd like.
    transactionDB("posts").query("select").where(["id","=", 3]).exec();

    /*
        transactionDB only supports .query and .ormUpdate
        import/export functions like loadJS already use transactions so aren't supported.
    */

    complete(); // Ready to run the transaction

}).then(function(results) {
    // results var will contain an array of returned values from each query ran durring the transaction
    console.log(results);
});

```

> **NOTICE** The transaction data is stored in memory before it's shifted into the database, if you plan to move around millions of records you'll likely crash your browser/node with a stack overflow error.  Transactions should be moving less than a hundred thousand records per transaction to keep things safe.