**Using Named Bindings**

Instead of using ? to represent your parameter bindings, you may execute a query using named bindings:

`$results = DB::select('select * from users where id = :id', ['id' => 1]);`

**Running An Insert Statement**

To execute an insert statement, you may use the insert method on the DB facade. Like select, this method takes the raw SQL query as its first argument and bindings as its second argument:

`DB::insert('insert into users (id, name) values (?, ?)', [1, 'Dayle']);`

**Running An Update Statement**

The update method should be used to update existing records in the database. The number of rows affected by the statement will be returned:

`$affected = DB::update('update users set votes = 100 where name = ?', ['John']);`

**Running A Delete Statement**

The delete method should be used to delete records from the database. Like update, the number of rows affected will be returned:

`$deleted = DB::delete('delete from users');`

**Running A General Statement**

Some database statements do not return any value. For these types of operations, you may use the statement method on the DB facade:

`DB::statement('drop table users');`

**Database Transactions [Transaction are not working with MyIsam tables!]**

You may use the transaction method on the DB facade to run a set of operations within a database transaction. If an exception is thrown within the transaction Closure, the transaction will automatically be rolled back. If the Closure executes successfully, the transaction will automatically be committed. You don't need to worry about manually rolling back or committing while using the transaction method:

`DB::transaction(function () {`
    `DB::table('users')->update(['votes' => 1]);`
 
    `DB::table('posts')->delete();`
`});`

**Handling Deadlocks**

The transaction method accepts an optional second argument which defines the number of times a transaction should be reattempted when a deadlock occurs. Once these attempts have been exhausted, an exception will be thrown:

`DB::transaction(function () {`
    `DB::table('users')->update(['votes' => 1]);`
 
    `DB::table('posts')->delete();`
`}, 5);`

**Manually Using Transactions**

If you would like to begin a transaction manually and have complete control over rollbacks and commits, you may use the beginTransaction method on the DB facade:

`DB::beginTransaction();`

You can rollback the transaction via the rollBack method:

`DB::rollBack();`

Lastly, you can commit a transaction via the commit method:

`DB::commit();`