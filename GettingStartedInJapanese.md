# ScalikeJDBC - Wrapped JDBC for Scala

## 基本的な使い方

こちらのサンプルをご覧ください。

https://github.com/seratch/scalikejdbc/blob/master/scalikejdbc-library/src/test/scala/BasicUsageSpec.scala


## DB オブジェクトについて

`scalikejdbc.DB` はこのライブラリの基本的なクラスです。

このクラスは DB コネクション管理とトランザクション制御を提供します。


### コネクション管理

DB コネクション管理のやり方は 2 通りあります。

#### DriverManager を使う

`java.sq.DriverManager` を使うやり方は最もシンプルな方法です。

```scala
import scalikejdbc._
Class.forName(driverName)
using(DB(DriverManager.getConnection(url, user, password))) { db =>
  val name: Option[String] = db readOnly { implicit session => 
    SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply() 
  }
}
```


#### コネクションプールを使う

`DriverManager` よりも `scalikejdbc.ConnectionPool` を使うことを推奨します。`ConnectionPool` は、デフォルトでは [Apache Commons DBCP](http://commons.apache.org/dbcp/) で実装されています。

```scala
import scalikejdbc._
Class.forName(driverName)
ConnectionPool.singleton(url, user, password)
using(DB(ConnectionPool.borrow())) { db =>
  // ...
}
```

もし複数のデータソースに接続する必要があれば、このように `ConnectionPool.add(dbName)` を使ってください。

```scala
import scalikejdbc._
Class.forName(driverName)
ConnectionPool.add('db1, url1, user1, password1)
ConnectionPool.add('db2, url2, user2, password2)
using(DB(ConnectionPool('db1).borrow())) { db =>
  // ...
}
```

ただ、上記の例はあまりに冗長です。`DB` オブジェクトを使うともっとシンプルになります。

```scala
// 新しいコネクションを自動的に取得する
val name: Option[String] = DB readOnly { implicit session => 
  SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply()
} // この時点ではコネクションは既に close されている

val name: Option[String] = NamedDB('named) readOnly { implicit session => 
  SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply()
} 
```

もしデフォルトの Apache Commons DBCP ではないコネクション提供機構を使いたければ、このように自前の `ConnectionPoolFactory` を指定してください。

```scala
class MyConnectionPoolFactory extends ConnectionPoolFactory {
  def apply(url: String, user: String, password: String, settings: ConnectionPoolSettings) = {
    new MyConnectionPool(url, user, password)
  }
}

val factory = new MyConnectionPoolFactory
ConnectionPool.add('xxxx, url, user, password)(factory)
```


### スレッドローカルコネクション

DB コネクションをスレッドローカルな値として保持し、使い回すことができます。

```scala
def init() = {
  val newDB = ThreadLocalDB.create(conn)
  newDB.begin()
}
// init が呼び出された後で
def action() = {
  val db = ThreadLocalDB.load()
}
def finalize() = {
  try { ThreadLocalDB.load().close() } catch { case e => }
}
```


## SQL インタフェース

ScalikeJDBC の標準的な使い方は `SQL(String).map(f).{output}.apply()` という API を利用するスタイルです。 

```scala
val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?")
    .bind(1)
    .map { rs => rs.string("name") }
    .single
    .apply()
}
```

この API が内部的に実行している 'DBSession` クラスのメソッドを直接呼び出すことも可能です。

```scala
val name: Option[String] = DB readOnly { session =>
  session.single("select * from emp where id = ?", 1) { rs => 
    rs.string("name") 
  }
}
```

以下はいくつかのサンプル例です。

```scala
import scalikejdbc._
import scala.Option

DB autoCommit { implicit session =>

  case class Emp(id: Int, name: Option[String])
  val * = (rs: WrappedResultSet) => Emp(rs.int("id"), Option(rs.string("name")))

  // Query
  val all: List[Emp] = SQL("select * from emp order by id limit 10").map(*).list.apply()
  val first: Option[Emp] = SQL("select * from emp order by id limit 10").map(*).first.apply()
  val andy: Option[Emp] = SQL("select * from emp where id = ? and name = ?")
    .bind(1, "Andy").map(*).single.apply()

  // Update
  SQL("insert into company values (?, ?)").bind(1,"Typesafe").update.apply()

  val id: Long = SQL("insert into company (name) values (?)")
    .bind("Oracle")
    .updateAndReturnGeneratedKey.apply()

  // Execute
  SQL("create table company (id integer primary key, name varchar(30))").execute.apply()

}
```

なお `#apply` メソッドを呼び出すまでは SQL は実際にはまだ実行されていません。つまり `SQL` の `#apply` メソッドよりも前の部分については常に再利用することができます。


## WrappedResultSet からの変換

シンプルに `WrappedResultSet => A` の関数を定義するだけです。

```scala
case class User(id: Long, name: Option[String])
val * = (rs: WrappedResultSet) => User(id = rs.long("id"), name = Option(rs.string("name")))
val users: List[User] = DB readOnly { implicit session =>
  SQL("select * from users").map(*).list.apply()
}
```

ただし `boolean`、`byte`、`double`、`float`、`int`、`long`、`short` については注意が必要です。

例えば `scalikejdbc.WrappedResultSet#long(String)` からは `scala.Long` ではなく `java.lang.Long` が返ることに注意してください。これは nullable な値が返ることを考慮して意図的にこのようにデザインしています。

そのため、Int や Long をそのまま戻り値として扱う場合、以下のようにコンパイルエラーになることがあります。

```scala
scala> val idOnly = (rs: WrappedResultSet) => rs.long("id")
idOnly: scalikejdbc.WrappedResultSet => java.lang.Long = <function1>

scala> val ids: List[Long] = DB readOnly { implicit s => SQL("select id from users").map(idOnly).list.apply() }
<console>:11: error: type mismatch;
 found   : List[java.lang.Long]
 required: List[scala.Long]
```

このようなケースには、万が一値が null だった場合にどうすべきかを明示して対応してください。

```scala
val idOnly = (rs: WrappedResultSet) => rs.longOpt("id").getOrElse(999L) // null のとき 999L

val idOnly = (rs: WrappedResultSet) => rs.long("id").asInstanceOf[Long] // null のとき 0L
```

また（ScalikeJDBC に限らず）Scala 実行環境で以下のようなコードは実行時例外を throw します。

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

この問題を回避するために `Option(rs.long("nullable_value"))` は避けて `rs.longOpt("nullable_value")` を使うようにしてください。


## オペレーション

### Query API

Query API としていくつかの API を提供しています。 これら（`single`、 `first`、 `list`、 `foreach`）はすべて `java.sql.PreparedStatement#executeQuery()` を実行します。


#### single

`single` はマッチした単一の行を `Option` 型に包んで返します。複数の行がマッチした場合は例外を throw します。

```scala
// シンプルな例
val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?").bind(1).map(rs => rs.string("name")).single.apply()
}

// マッパーを関数として定義
val nameOnly = (rs: WrappedResultSet) => rs.string("name")

val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?").bind(1).map(nameOnly).single.apply()
}

// 結果をマッピングするためのクラスを定義
case class Emp(id: String, name: String)

val emp: Option[Emp] = DB readOnly { implicit session =>
  SQL("select * from emp where id = ?")
    .bind(1).map(rs => Emp(rs.string("id"), rs.string("name")))
    .single.apply()
}
```

#### first

`first` はマッチした行のうち、最初の行を `Option` 型に包んで返します。

```scala
val name: Option[String] = DB readOnly { implicit session =>
  SQL("select * from emp").map(rs => rs.string("name")).first.apply()
}
```

#### list

`list` はマッチした複数の行を `scala.collection.immutable.List` 型として返します。

```scala
val names: List[String] = DB readOnly { implicit session =>
  SQL("select * from emp").map(rs => rs.string("name")).list.apply()
}
```

#### foreach

`foreach` はイテレーション操作（一度に結果全体を読み込まない）の中で副作用を伴う処理を行うことができます。この API は巨大な検索結果に対して処理を行うときに有用です。

```scala
DB readOnly { implicit session =>
  SQL("select * from emp") foreach { rs => out.write(rs.string("name")) }
}
```


### Update API

`update` は `java.sql.PreparedStatement#executeUpdate()` を実行します。

```scala
val conn = ConnectionPool.borrow()
val db = DB(conn)
db.begin()

db withinTx { implicit session =>
  SQL("""insert into emp (id, name, created_at) values (?, ?, ?)""")
    .bind(123, "foo", DateTime.now) // java.util.Date, java.sql.* も使えます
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

`execute` は `java.sql.PreparedStatement#execute()` を実行します。

```scala
DB autoCommit { implicit session =>
  SQL("create table emp (id integer primary key, name varchar(30))").execute.apply()
}
```


### Batch API

`batch` と `batchByName` は `java.sql.PreparedStatement#executeBatch()` を実行します。

```scala
DB localTx {
implicit session =>
  // プレースホールダーを使ったやり方
  val batchParams1: Seq[Seq[Any]] = (2001 to 3000).map(i => Seq(i, "name" + i))
  SQL("insert into emp (id, name) values (?, ?)").batch(batchParams1: _*).apply()
  // 名前付きパラメータ指定を使ったやり方
  val batchParams2: Seq[Seq[(Symbol, Any)]] = (3001 to 4000).map(i => Seq('id -> i, 'name -> ("name" + i)))
  SQL("insert into emp (id, name) values ({id}, {name})").batchByName(batchParams2: _*).apply()
}
```


## トランザクション

### readOnly ブロック / セッション

クエリをリードオンリーモードで実行します。

```scala
val names = DB readOnly { implicit session => 
  SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
}

implicit val session = DB.readOnlySession
val names = SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
val names = session.list("select * from emp") { rs => rs.string("name") }
session.close()
```

当然、更新処理をリードオンリーモードで実行すると `java.sql.SQLException` が発生します。

```scala
DB readOnly { implicit session =>
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply()
} // java.sql.SQLException が throw される
```


### autoCommit ブロック / セッション

クエリや更新をオートコミットモードで実行します。

```scala
val count = DB autoCommit { implicit session =>
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply()
}
```

autoCommit セッションを使っているときは、すべての処理はオートコミットモードで実行されます。

```scala
implicit val session = DB.autoCommitSession
try {
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply() // auto-commit
  SQL("update emp set name = ? where id = ?").bind("bar", 2).update.apply() // auto-commit
} finally { session.close() }
```

### localTx ブロック

クエリや更新をブロックのスコープに閉じた同一トランザクションで実行します。ブロック内で例外が throw された場合、自動的にトランザクションはロールバックされます。

```scala
val count = DB localTx { implicit session =>
  // --- トランザクション開始 ---
  SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply()
  SQL("update emp set name = ? where id = ?").bind("bar", 2).update.apply()
  // --- トランザクション終了 ---
} // 途中で例外が throw されたらロールバック
```

### withinTx ブロック / セッション

クエリや更新を既に存在しているトランザクション内で実行します。トランザクションについての操作（`Tx#begin()`、 `Tx#rollback()` や `Tx#commit()`）はすべてライブラリ利用者によって制御される必要があります。

```scala
val db = DB(conn)
try {
  db.begin()
  val names = db withinTx { implicit session => 
    // トランザクションが開始されていない場合 IllegalStateException が throw される
    SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
  }
  db.rollback() // 例外が throw される可能性がある
} finally { db.close() }

val db = DB(conn)
try {
  db.begin()
  implicit val session = db.withinTxSession()
  val names = SQL("select * from emp").map { rs => rs.string("name") }.list.apply()
  db.rollbackIfActive() // 例外が throw される可能性はない
} finally { db.close() }
```


### Anorm ライクな SQL テンプレート

`?`(プレースホルダ)を埋め込む代わりに [Anorm](http://www.playframework.org/documentation/2.0.1/ScalaAnorm) に似た名前つきパラメータを指定することができます。

もし `#bindByName` で渡されたパラメータが使用されていなかったり、 実行可能 SQL テンプレートが指定されている思われるにも関わらず `#bind` メソッドが使われている場合には、実行時例外を throw します。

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


### 実行可能 SQL テンプレート（2Way SQL）

`?`(プレースホルダ)を埋め込む代わりに 実行可能 SQL テンプレートを指定することができます。この API を使うと、アプリケーションに組み込む前に SQL が正しいかを検証することができます。 

このスタイルは日本の Java エンジニアの間ではかなり人気があります（2Way SQL と呼ばれています）。しかし、あなたを含むこれを読んでいるほとんどの方にはあまりなじみのないものかもしれません。

でも、ご心配なく。使い方はとてもシンプルです。

Scala のシンボルリテラルを SQL コメントの中に指定しそのすぐ後にダミー値を添えること、名前付きのパラメータを `#bindByName((Symbol, Any)*)` を使って渡すこと。これだけです。

名前付きパラメータが使用されていかどうかのチェック処理は Anorm テンプレートと同様に有効です。

```scala
val andy: Option[Emp] = SQL("select * from emp where id = /*'id*/123 and name = /*'name*/'Alice'")
  .bindByName('id -> 1, 'name -> "Andy")
  .map(empMapper).single.apply() // or toOption.apply()

SQL("insert into company values (/*'id*/1, /*'name*/'Oracle')")
  .bindByName('id -> 1, 'name -> "Typesafe")
  .update.apply()
```


### AutoSession

`scalikejdbc.AutoSession` は、既に開始されている有効な DB セッションがなければ自動的に新しいセッションを開始します。

`AutoSession` が渡された場合 `DB readOnly { session => ... }` (`#executeQuery()` の場合) や `DB autoCommit { session => ... }` (`#exeute()` や `#executeUpdate()` の場合) が内部的に実行されます。

```scala
def find(id: Long)(implicit session: DBSession = AutoSession): Option[User] = {
  SQL("select * from user where id = ?").bind(id).map(*).single.apply() 
}
```

上記は、以下と同じ挙動になります。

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

以下は `AutoSession` をうまく使ったサンプル例です。

```scala
User.find(123) // AutoSession

DB localTx { implicit session =>
  User.findByName("Alice").foreach { user => 
    user.copy(something = "wrong").save() 
  } 
  val mightBeUpdated = User.find(123) // localTx ブロックのトランザクション内で実行されている、 AutoSession ではない
}
```

`NamedDB` で同じことをやりたい場合は `NamedAutoSession` を使ってください。

```scala
def find(id: Long)(implicit session: DBSession = NamedAutoSession('secondary)): Option[User] = {
  SQL("select * from user where id = ?").bind(id).map(*).single.apply() 
}
```


## Appendix

### TxFilter の例

以下は `javax.servlet.Filter` を使ってスレッドローカルなトランザクション制御を提供するサンプル例です。

より詳細については https://github.com/seratch/scalikejdbc/tree/master/src/test/scala/snippet/unfiltered.scala をご覧ください。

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

### Unfiltered を使った例

先ほど作った `TxFilter` を [unfiltered](https://github.com/unfiltered/unfiltered) アプリケーションで使ってみましょう。

```scala
class PlanWithTx extends Plan {
  def intent = {
    case req @ GET(Path("/rollbackTest")) =>
      val db = ThreadLocalDB.load()
      db withinTx { implicit session =>
        SQL("update emp set name = ? where id = ?").bind("foo", 1).update.apply() 
      } 
      throw new RuntimeException("Rollback Test!")
      // ロールバックされる
  }
}

// スレッドモデルなサーバ（Jetty）を起動
object Server1 extends App {
  unfiltered.jetty.Http.anylocal
    .filter(new TxFilter)
    .plan(new PlanWithTx)
    .run { s => unfiltered.util.Browser.open("http://127.0.0.1:%d/rollbackTest".format(s.port))}
}
```

### Working with Play framework 2.x

ScalikeJDBC は Play framework(2.x) アプリケーションでも使うことができます。

https://github.com/playframework/Play20

https://github.com/seratch/scalikejdbc-play-plugin


ScalikeJDBC は `*WithConnection` ブロック内であれば、スムーズに Anorm API を使えます。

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