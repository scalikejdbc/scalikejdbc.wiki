------
__This page is no longer maintained. See http://scalikejdbc.org/__
------

## What's StringSQLRunner?

`scalikejdbc.StringSQLRunner` is an easy-to-use tool.

### How to use

Prepare `build.sbt`.

```scala
libraryDependencies ++= Seq(
  "com.github.seratch" %% "scalikejdbc" % "[1.4,)",
  "org.slf4j" % "slf4j-simple" % "1.7.2",
  "org.hsqldb" % "hsqldb" % "[2,)"
)

initialCommands := """import scalikejdbc._
import scalikejdbc.StringSQLRunner._
Class.forName("org.hsqldb.jdbc.JDBCDriver")
ConnectionPool.singleton("jdbc:hsqldb:file:db/test", "", "")
"""
```

`sbt console` and run SQL. 

```scala
scala> "select * from members".run
res0: List[Map[String,Any]] = List(Map(ID -> 1, NAME -> Andy), Map(ID -> 2, NAME -> Brian))

scala> "insert into members values (3, 'Chris')".run.as[Boolean]
res1: Boolean = false

scala> "select * from members".run
res2: List[Map[String,Any]] = List(Map(ID -> 1, NAME -> Andy), Map(ID -> 2, NAME -> Brian), Map(ID -> 3, NAME -> Chris))

scala> "select distinct group_id from members".asList[Int]
res3: List[Int] = List(1,2,3)

scala> "select count(1) from members".as[Long]
res4: Long = 123

scala> "select group_id from members where id = 1".asOption[Long]
res5: Option[Int] = Some(111)
```
