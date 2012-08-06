# ScalikeJDBC - A thin JDBC wrapper in Scala

## Basic Usage

Please see this sample:

https://github.com/seratch/scalikejdbc/blob/master/scalikejdbc-library/src/test/scala/BasicUsageSpec.scala

## Getting started with DB blocks

`scalikejdbc.DB` is the basic class in using this library. This classs manages connections and transactions.


### Connection management

There are two approaches to DB connection management.

#### Using DriverManager

Using `java.sq.DriverManager` is the simplest approach.

```scala
import scalikejdbc._
Class.forName(driverName)
using(DB(DriverManager.getConnection(url, user, password))) { db =>
  val name: Option[String] = db readOnly { implicit session => 
    SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply() 
  }
}
```


#### Using ConnectionPool

Using `scalikejdbc.ConnectionPool` is encouraged. `ConnectionPool` is built with [Apache Commons DBCP](http://commons.apache.org/dbcp/) by default.

```scala
import scalikejdbc._
Class.forName(driverName)
ConnectionPool.singleton(url, user, password)
using(DB(ConnectionPool.borrow())) { db =>
  // ...
}
```

If you need to connect several data-sources, use `ConnectionPool.add(dbName)` as follows:

```scala
import scalikejdbc._
Class.forName(driverName)
ConnectionPool.add('db1, url1, user1, password1)
ConnectionPool.add('db2, url2, user2, password2)
using(DB(ConnectionPool('db1).borrow())) { db =>
  // ...
}
```

But above are too verbose. Using `DB` object is much simpler. 

```scala
// borrow a new connection automatically
val name: Option[String] = DB readOnly { implicit session => 
  SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply()
} // Already the borrowed connection closed

val name: Option[String] = NamedDB('named) readOnly { implicit session => 
  SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply()
} // Already the borrowed connection closed
```

If you want to use another one which is not Commons DBCP as the connection provider, You can also specify your own `ConnectionPoolFactory` as follows:

```scala
class MyConnectionPoolFactory extends ConnectionPoolFactory {
  def apply(url: String, user: String, password: String, settings: ConnectionPoolSettings) = {
    new MyConnectionPool(url, user, password)
  }
}

val factory = new MyConnectionPoolFactory
ConnectionPool.add('xxxx, url, user, password)(factory)
```


### Thread-local Connection pattern

You can share DB connections as thread-local values.

```scala
def init() = {
  val newDB = ThreadLocalDB.create(conn)
  newDB.begin()
}
// after that..
def action() = {
  val db = ThreadLocalDB.load()
}
def finalize() = {
  try { ThreadLocalDB.load().close() } catch { case e => }
}
```


## SQL, bind params, map, specify output type and apply

The default way is `SQL(String).map(f).{output}.apply()` API. 

```scala
val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?")
    .bind(1)
    .map { rs => rs.string("name") }
    .single
    .apply()
}
```

It's also possible to directly use `DBSession`'s methods that are called by SQL API internally.

```scala
val name: Option[String] = DB readOnly { session =>
  session.single("select * from emp where id = ?", 1) { rs => 
    rs.string("name") 
  }
}
```

The following are some usage exmaples:

```scala
import scalikejdbc._
import scala.Option

DB autoCommit { implicit session =>

  case class Emp(id: Int, name: Option[String])
  val * = (rs: WrappedResultSet) => Emp(rs.int("id"), Option(rs.string("name")))

  // query
  val all: List[Emp] = SQL("select * from emp order by id limit 10").map(*).list.apply()
  val first: Option[Emp] = SQL("select * from emp order by id limit 10").map(*).first.apply()
  val andy: Option[Emp] = SQL("select * from emp where id = ? and name = ?")
    .bind(1, "Andy").map(*).single.apply()

  // update
  SQL("insert into company values (?, ?)").bind(1,"Typesafe").update.apply()

  val id: Long = SQL("insert into company (name) values (?)")
    .bind("Oracle")
    .updateAndReturnGeneratedKey.apply()

  // execute
  SQL("create table company (id integer primary key, name varchar(30))").execute.apply()

}
```

Before calling `#apply` method, the SQL statement has not been executed yet. In other words, the part of `SQL` in advance of `#apply` method is always reusable. 


## Mapping from WrappedResultSet

Just simply define a `WrappedResultSet => A` function.

```scala
case class User(id: Long, name: Option[String])
val * = (rs: WrappedResultSet) => User(id = rs.long("id"), name = Option(rs.string("name")))
val users: List[User] = DB readOnly { implicit session =>
  SQL("select * from users").map(*).list.apply()
}
```

However, it is necessary to take care against `boolean`, `byte`, `double`, `float`, `int`, `long`, `short`.

For instance, `scalikejdbc.WrappedResultSet#long(String)` returns not a `scala.Long` value but  `java.lang.Long` one. We purposely designed like that on consideration on nullable values that might be returned by `java.sql.ResultSet`.

So using Int or Long values might cause a compile error as follows:

```scala
scala> val idOnly = (rs: WrappedResultSet) => rs.long("id")
idOnly: scalikejdbc.WrappedResultSet => java.lang.Long = <function1>

scala> val ids: List[Long] = DB readOnly { implicit s => SQL("select id from users").map(idOnly).list.apply() }
<console>:11: error: type mismatch;
 found   : List[java.lang.Long]
 required: List[scala.Long]
```

In these cases, please explicitly define how to treat nullable values.

```scala
val idOnly = (rs: WrappedResultSet) => rs.longOpt("id").getOrElse(999L) // 999L if null

val idOnly = (rs: WrappedResultSet) => rs.long("id").asInstanceOf[Long] // 0L if null
```

Also, the following code will throw a runtime exception due to the Scala runtime.

```scala
scala> val l: java.lang.Long = null
l: java.lang.Long = null

scala> val lopt: Option[Long] = Option(l)
java.lang.NullPointerException
	at scala.Predef$.Long2long(Predef.scala:304)
	at .<init>(<console>:11)
	at .<clinit>(<console>)
	at .<init>(<console>:11)
```

For avoiding this problem, please use not `Option(rs.long("nullable_value"))` but `rs.longOpt("nullable_value")`.


# Operations

### Query API

There are various query APIs. All of them (`single`, `first`, `list` and `foreach`) will execute `java.sql.PreparedStatement#executeQuery()`.


#### single

`single` returns matched single row as an `Option` value. If matched rows is not single, Exception will be thrown.

```scala
// simple example
val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply()
}

// defined mapper as a function
val nameOnly = (rs: WrappedResultSet) => rs.string("name")

val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?").bind(1).map(nameOnly).single.apply()
}

// define a class to map the result
case class Emp(id: String, name: String)

val emp: Option[Emp] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?")
    .bind(1).map(rs => Emp(rs.string("id"), rs.string("name")))
    .single.apply()
}
```

#### first

`first` returns the first row of matched rows as an `Option` value.

```scala
val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp").map(rs => rs.string("name")).first.apply()
}
```

#### list

`list` returns matched multiple rows as `scala.collection.immutable.List`.

```scala
val names: List[String] = DB readOnly { implicit session =>
  SQL("select * from emp").map(rs => rs.string("name")).list.apply()
}
```

#### foreach

`foreach` allows you to make some side-effect in iterations. This API is useful for handling large resultset values.

```scala
DB readOnly { implicit session =>
  SQL("select * from emp") foreach { rs => out.write(rs.string("name")) }
}
```


### Update API

`update` executes `java.sql.PreparedStatement#executeUpdate()`.

```scala
val conn = ConnectionPool.borrow()
val db = DB(conn)
db.begin()

db withinTx { implicit session =>
  SQL("""insert into emp (id, name, created_at) values (?, ?, ?)""")
    .bind(123, "foo", DateTime.now) // java.util.Date, java.sql.* are also available
    .update.apply() 
}

val id: Long = db withTx { implicit session =>
  SQL("insert into emp (name, created_at) values (?, ?)")
    .bind("bar", new java.util.Date)
    .updateAndReturnGeneratedKey.apply() 
}

db withinTx { implicit session => 
  SQL("update emp set name = ? where id = ?").bind("bar", 1).update.apply() 
}

db withinTx { implicit session =>
  SQL("delete emp where id = ?").bind(1).update.apply() 
}

db.commit()
db.close()
```

### Execute API

`execute` executes `java.sql.PreparedStatement#execute()`.

```scala
DB autoCommit { implicit session =>
  SQL("create table emp (id integer primary key, name varchar(30))").execute.apply()
}
```


### Batch API

`batch` and `batchByName` executes `java.sql.PreparedStatement#executeBatch()`.

```scala
DB localTx {
implicit session =>
  // placeholder
  val batchParams1: Seq[Seq[Any]] = (2001 to 3000).map(i => Seq(i, "name" + i))
  SQL("insert into emp (id, name) values (?, ?)").batch(batchParams1: _*).apply()
  // bind by name
  val batchParams2: Seq[Seq[(Symbol, Any)]] = (3001 to 4000).map(i => Seq('id -> i, 'name -> ("name" + i)))
  SQL("insert into emp (id, name) values ({id}, {name})").batchByName(batchParams2: _*).apply()
}
```


## Transaction

### readOnly block / session

Executes query in read-only mode.

```scala
val names = DB readOnly { implicit session => 
  SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
}

implicit val session = DB.readOnlySession
val names = SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
val names = session.list("select * from emp") { rs => rs.string("name") }
session.close()
```

Of course, update operations in read-only mode will cause `java.sql.SQLException`.

```scala
DB readOnly { implicit session =>
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply()
} // will throw java.sql.SQLException
```


### autoCommit block / session

Executes query / update in auto-commit mode.

```scala
val count = DB autoCommit { implicit session =>
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply()
}
```

When using autoCommitSession, every operation will be executed in auto-commit mode.

```scala
implicit val session = DB.autoCommitSession
try {
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply() // auto-commit
  SQL("update emp set name = ? where id = ?").bind("bar", 2).update.apply() // auto-commit
} finally { session.close() }
```

### localTx block

Executes query / update in block-scoped transactions. 

If an Exception was thrown in the block, the transaction will perform rollback automatically.

```scala
val count = DB localTx { implicit session =>
  // --- transcation scope start ---
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply()
  SQL("update emp set name = ? where id = ?").bind("bar", 2).update.apply()
  // --- transaction scope end ---
}
```

### withinTx block / session

Executes query / update in already existing transactions. In this case, all the transactional operations (such as `Tx#begin()`, `Tx#rollback()` or `Tx#commit()`) should be managed by users of ScalikeJDBC. 

```scala
val db = DB(conn)
try {
  db.begin()
  val names = db withinTx { implicit session => 
    // if a transaction has not been started, IllegalStateException will be thrown
    SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
  }
  db.rollback() // it might throw Exception
} finally { db.close() }

val db = DB(conn)
try {
  db.begin()
  implicit val session = db.withinTxSession()
  val names = SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
  db.rollbackIfActive() // it NEVER throws Exception
} finally { db.close() }
```


### Anorm SQL template

Instead of embedding `?`(place holder), you can specify named values that is similar to [Anorm](http://www.playframework.org/documentation/2.0.1/ScalaAnorm).

If some of the passed names by `#bindByName` are not used, or `#bind` is used although the template seems to be Anorm SQL template, runtime exception will be thrown.


```scala
SQL("""
insert into user (
  id,
  email,
  name,
  encrypted_password
) values (
  {id},
  {email},
  {name},
  {encryptedPassword}
)
""").bindByName(
  'id -> 132430,
  'emal -> "bob@example.com",
  'name -> "Bob",
  'encryptedPassword -> "xfewSZe2sd3w"
).update.apply()
```


### Executable SQL template

Instead of embedding `?`(place holder), you can specify executable SQL as template. Using this API, it's possible to validate SQL before building into applications. 

This style is so popular among Java engineers in Japan (they calls this template as '2way SQL'). But at this time, it may be unfamiliar for most people that read this including you. 

However, please don't worry. The usage is very simple. 

Only embedding Scala Symbol literal in comment followed by some dummy value, and passing named values by `bindByName((Symbol, Any)*)`. That's all.

Checking named values is used is also available as same as Anorm SQL template.

```scala
val andy: Option[Emp] = SQL("select * from emp where id = /*'id*/123 and name = /*'name*/'Alice'")
  .bindByName('id -> 1, 'name -> "Andy")
  .map(empMapper).single.apply() // or toOption.apply()

SQL("insert into company values (/*'id*/1, /*'name*/'Oracle')")
  .bindByName('id -> 1, 'name -> "Typesafe")
  .update.apply()
```


### AutoSession

`scalikejdbc.AutoSession` starts a new DB session automatically if there is no active session. 

When `AutoSession` is passed, `DB readOnly { session => ... }` (for `#executeQuery()`) or `DB autoCommit { session => ... }` (for `#exeute()` and `#executeUpdate()`) will be executed internally.

```scala
def find(id: Long)(implicit session: DBSession = AutoSession): Option[User] = {
  SQL("select * from user where id = ?").bind(id).map(*).single.apply() 
}
```

Above means this:

```scala
def find(id: Long)(implicit session: DBSession = AutoSession): Option[User] = {
  session match {
    case AutoSession => DB readOnly { implicit s => 
        SQL("select * from user where id = ?").bind(id).map(*).single.apply()
      }
    case _ => SQL("select * from user where id = ?").bind(id).map(*).single.apply() 
  }
}
```

The following is an example using `AutoSession` efficiently:

```scala
User.find(123) // AutoSession

DB localTx { implicit session =>
  User.findByName("Alice").foreach { user => 
    user.copy(something = "wrong").save() 
  } 
  val mightBeUpdated = User.find(123) // in the transaction which is provided by the localTx block
}
```

If you want to do the same with `NamedDB`, use `NamedAutoSession` as follows.

```scala
def find(id: Long)(implicit session: DBSession = NamedAutoSession('secondary)): Option[User] = {
  SQL("select * from user where id = ?").bind(id).map(*).single.apply() 
}
```


## Appendix

### TxFilter Example

The following is an example with `javax.servlet.Filter` which provides thread-local transactions.

for details at https://github.com/seratch/scalikejdbc/tree/master/src/test/scala/snippet/unfiltered.scala

```scala
class TxFilter extends Filter {

  def init(filterConfig: FilterConfig) = {
    ConnectionPool.singleton(url, user, password)
  }

  def doFilter(req: ServletRequest, res: ServletResponse, chain: FilterChain) = {
    using(ConnectionPool.borrow()) {
      conn =>
        val db = ThreadLocalDB.create(conn)
        handling(classOf[Throwable]) by {
          case e: Exception =>
            db.rollbackIfActive()
            throw e
        } apply {
          db.begin()
          chain.doFilter(req, res)
          db.commit()
        }
    }
  }

  def destroy() = {}

}
```

### Unfiltered Example

Using the `TxFilter` in an [unfiltered](https://github.com/unfiltered/unfiltered) application:

```scala
class PlanWithTx extends Plan {
  def intent = {
    case req @ GET(Path("/rollbackTest")) =>
      val db = ThreadLocalDB.load()
      db withinTx { implicit session =>
        SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply() 
      } 
      throw new RuntimeException("Rollback Test!")
      // will perform rollback
  }
}

// Thread-based server
object Server1 extends App {
  unfiltered.jetty.Http.anylocal
    .filter(new TxFilter)
    .plan(new PlanWithTx)
    .run { s => unfiltered.util.Browser.open("http://127.0.0.1:%d/rollbackTest".format(s.port))}
}
```

### Working with Play framework 2.x

ScalikeJDBC works with Play framework(2.x).

https://github.com/playframework/Play20

https://github.com/seratch/scalikejdbc-play-plugin


ScalikeJDBC works fine with Anorm API in `*WithConnection` blocks.

```scala
import anorm._
import anorm.SqlParser._

case class Emp(id: Int, name: Option[String])

DB localTxWithConnection { implicit conn =>
  val allColumns = get[Int]("id") ~ get[Option[String]]("name") map { case id ~ name => Emp(id, name) }
  val empOpt: Option[Emp] = SQL("select * from emp where id = {id}").on('id -> 1).as(allColumns.singleOpt)
  val emps: List[Emp] = SQL("select * from emp").as(allColumns.*)
}
```