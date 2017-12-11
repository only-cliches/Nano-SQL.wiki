# THESE DOCS ARE DEPRECIATED, PLEASE USE OFFICIAL DOCS. [docs.nanoSQL.io](https://docs.nanosql.io)
These pages will be deleted soon. 

The ORM allows you to map relationships between rows across tables.  Once you establish the nature of the connection querying results against the relationships and updating them is super easy.

The ORM is handled by NanoSQL itself and not the database driver, meaning these features will work with any database driver.

## ORM Configuration 

First, ORM relationships can be many to many, many to one, or one to one.  You declare an ORM relationship by using the table name of the attached table as the `type` in your data model.  If that relationship will hold many points, append a `[]` after the row.

```js
{key:"anything",type:"Posts"} // <- Points to a single record in the `Posts` table.
{key:"anything",type: "Posts[]"} // <- Points to many records in the `Posts` table. 
```

Additionally, you can map the parent relationship into a child using the props.  You perform the mapping by telling the system which column to update in the child record.

For example, let's say we have two tables, `Users` and `Posts`.  In the `Users` data model we could set the props for the `posts` column to `["ref=>author"]`.  In combination with this, you would have a column in the `Posts` data model with the key `author` and type `Users`.

Now, when we add a post to any user in the `Users` table, the ORM will also go to that post and add the user's primary key to the `author` column of the post, automatically.  

We can do the same thing in the `Posts` table, setting the props to `["ref=>posts"]`.  Now, if we delete any post the ORM system will also reach into the affected user row and remove the post primary key from the `posts` column.

Let's look at a combined example:
```js
nSQL("Users")
.model([
    {key: "id", type: "int", props: ["pk"]},
    {key: "name", type: "string"}
    {key: "posts", type: "Posts[]", props:["ref=>author"]} // This row will hold an array of Post relationships.
])
nSQL("Posts")
.model([
    {key: "id", type: "int", props: ["pk"]},
    {key: "title", type: "string"},
    {key: "date", type: "int"}
    {key: "author", type:"Users", props:["ref=>posts"]} //This row will hold a single user relationship.
])
.connect()

```

Of course you can omit the `props` entirely from each of the ORM columns, you would do this if you're not keeping track of the relationship in the related records.  For example, if the `Posts` table didn't have an `author` column then the `props:["ref=>author"]` in the `Users` data model would be pointless.

## ORM Updating

To prevent ORM relationships from getting messed with accidentally and to maintain good performance, ORM columns are ignored in standard `upsert` queries.  Of course you can still query the raw ORM data with `select`.

ORM Updates are performed using a new query type, `.updateORM()`.  When you use this query type the records that are related to the ones you affect will also be updated accordingly.

The new query type supports up to three arguments:

| Argument    | Values                                  |
|-------------|-----------------------------------------|
| Query Type  | "add","set","delete","drop", or "rebuild"   |
| Column      | String of the desired column to affect. |
| RelationIDs | Array of IDs to work with.              |

The query supports `.where()` syntax identical to the standard `.query()`.  The returned rows from the where statement have the query parameters applied to them.

Just like standard queries you execute with `.exec()` and get a promise back, resolving when the query is compelte.

**Add & Set**

If the ORM column is an array, using the `add` query type will append the `RelationIDs` to the existing records.  `set` is used to replace the existing recods with the ones given.

If the ORM column is single, `add` and `set` do the same thing: setting the relation to the **first** item in the RelationIDs array argument.

```js
// Append posts 1 & 2 to the user with id 3.
nSQL("Users").updateORM("add", "posts", [1,2]).where(["id", "=", 3]).exec().then...

// Set all posts to an author with id = 1;
// Notice the relationID is still an array, even though we're setting a single relationship.
nSQL("Posts").updateORM("set", "author", [1]).exec().then...
```

Also, because we set the orm props like `["ref=>author"]` and `["ref=>posts"]` in the respective tables, each of this queries will make sure to update the affected relationship rows.  For example, after the most recent query above, all `Users` would show an empty `Posts` column except the first user, who would have all the `Posts` in his column, even though we didn't explicitly query the `Users` table.

**Delete** 

Woks identically to add and set, except it removes given relationship IDs from each result row.

```js
// Remove Post 3 from all authors
nSQL("Users").updateORM("delete", "Posts", [3]).exec().then...

// Remove Post 3 from the user with ID 3
nSQL("Users").updateORM("delete", "Posts", [3]).where(["id", "=", 3]).exec().then...

```

**Drop**

Drop does not use the third query parameter and removes all relatinships from the given row(s).

```js
// Remove all Posts from the user with ID 3
nSQL("Users").updateORM("drop", "Posts").where(["id", "=", 3]).exec().then...
```

**Rebuild**

If you'd like to rescan and rebuild all relationships in a given table, this will do it. 

This query scans every row of a given table, queries every relationship to confirm it exists removing deleted entries and updating child records accordingly.

`.where()` has no affect and specifying a column will also have no affect, this works on all relationship columns on the whole table.

```js
nSQL("users").updateORM("rebuild").exec().then...
```

## Manually Updating ORM Data

There are two ways to bypass the `upsert` exception mentioned in the above section and manually update the ORM data.  Using a bypass/manual method and not `updateORM()` will mean that relationships are not tracked across tables like normal, you'll have to handle that yourself.

### Manual Method 1: Transactions

Any upsert queries performed inside a transaction will bypass the ORM system entirely.

### Manual Method 2: Upsert Argument

There is a third, optional argument on the `.query()` method that will cause the system to skip the ORM sanitization for that query.

```js
// Update this row, setting the data in the ORM columns as well.
nSQL("posts").query("upsert", {data}, true).exec()
```

Again, keep in mind ORM relationships will not be checked by the system when you use a manual method.

## Querying ORM Relationships

> You cannot use ORM and JOIN modifiers together in the same query, the universe will implode on itself.  But seriously, use one or the other.

By default, all ORM records are simply the primary key or an array of primary keys pointing to the related records.

```js
// Relationship rows hold primary keys.
nSQL("users").query("select", ["posts"]).where(["id","=",1]).exec().then((rows) => {
    console.log(rows) //<= [{posts:[1,2,3...]}]
})
```

There is a specific query modifier that tells nanoSQL to convert those IDs to actual records, and it's the `.orm()` modifier.

The `.orm()` query modifier takes an array as a single argument, each element of the array can either be a `string` or a special query object.

Each element in the `.orm()` argument array typically represents a single ORM relationship column.  

Let's look at simple example:

```js
// By passing the name of our ORM column(s) into the .orm() modifier, we'll get the up to the first 5 post records of every `user` row returned by this query.
nSQL("users").query("select").orm(["posts"]).where(["id","=",1]).exec().then((rows) => {
    console.log(rows) 
    /*
    [{  
        id: 1,
        name: "Jeb",
        posts:[
            {
                id:1,
                title:"Crashing is Easy",
                date: xxxxxxxx
                author: 1,
            },
            {
                id:2,
                title:"Flying is Hard",
                date: xxxxxxxx
                author: 1,
            },
            {
                id:3,
                title:"Orbital Mechanics 101",
                date: xxxxxxxx
                author: 1,
            }
        ]
    }]
    */
});
```

The interesting thing about mapping relationships both ways is we can query `Posts` in a similar way, populating the author of each record.  So we get two views into the data for the cost of one.

```js
nSQL("Posts").query("select").orm(["author"]).where(["author","=",1]).exec().then((rows) => {
    console.log(rows) 
    /*
    [
        {
            id:1,
            title:"Crashing is Easy",
            date: xxxxxxxx
            author: {
                id: 1,
                name: "Jeb",
                posts: [1, 2, 3]
            }
        },
        {
            id:2,
            title:"Flying is Hard",
            date: xxxxxxxx
            author: {
                id: 1,
                name: "Jeb",
                posts: [1, 2, 3]
            }
        },
        {
            id:3,
            title:"Orbital Mechanics 101",
            date: xxxxxxxx
            author: {
                id: 1,
                name: "Jeb",
                posts: [1, 2, 3]
            }
        }
    ]
    */
});

```

For one to one relationshisp, passing in the column name of the relationship will always be enough, but if there are multiple records you might want a specific subset of the records.

In that case you can pass in an object instead of the column name describing your desired query.

```js
// Lets get up to the most recent 5 posts user 1 authored in the past week, ordered by most recent.
nSQL("users").query("select", ["posts"]).orm([
    {
        key: "posts", // Column name
        limit: 5, // Optional, limits records
        offset: 0, // Optional, offsets the returned records
        orderBy: {"date":"desc"}, // Optional, identical syntax to normal "orderBy" queries.
        where: ["date", ">", new Date().getTime()-(7*24*60*60*1000)] // Optional, all standard .where() arguments are possible.
    },
    "anotherORMcolumn"
]).where(["id","=",1]).exec().then((rows) => {
    console.log(rows) //<= [{posts:[postRow..,postRow...,postRow...]}]
});

```

If you have a large number of records related to a given row, the best performance will happen when you only use `limit` and `offset` in the orm query.

**.length**

You can also query data based on the number of records in a given relationship.

Lets look at some examples:

```js
// Get all users with more than 4 posts.
nSQL("Users").query("select").where(["posts.length", ">", 4]).exec().then...

// Get the number of posts for each user
nSQL("Users").query("select",["name","posts.length AS NumPosts"]).exec().then...

// Group users by post count
nSQL("Users").query("select",["COUNT(*) AS NumUsers","posts.length AS NumPosts"])
.groupBy({"posts.length":"asc"}).exec().then...

// Order users by post count
nSQL("Users").query("select").orderBy({"posts.length":"asc"}).exec().then...
```

## Using With Secondary Indexes

With the combination of secondary indexes and the ORM, you can do really cool stuff.

Let's take another look at the data model from above, with a slight change.  We're going to add a secondary index to the `author` column of the `Posts` table.

```js
nSQL("Users")
.model([
    {key: "id", type: "int", props: ["pk"]},
    {key: "name", type: "string"}
    {key: "posts", type: "Posts[]", props:["ref=>author"]}
])
nSQL("Posts")
.model([
    {key: "id", type: "int", props: ["pk"]},
    {key: "title", type: "string"},
    {key: "date", type: "int"}
    {key: "author", type:"Users", props:["ref=>posts", "idx"]} // Whaaaaaat?
])
.connect()

```

Now we can perform a very useful query with near instant results:  Get all posts by author.

```js
nSQL("Posts").query("select").where(["author","=",2]).exec().then...
```

Since we have a secondary index on the author column, this query will always return near instant results, even up to hundreds of thousands of rows.