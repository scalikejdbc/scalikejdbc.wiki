# ScalikeJDBC Play Plugin

------
__This page is no longer maintained. See http://scalikejdbc.org/__
------

## ScalikeJDBC

ScalikeJDBC is A tidy SQL-based DB access library for Scala developers.

https://github.com/seratch/scalikejdbc


## Play2 Scala

ScalikeJDBC works with Play2 seamlessly.

http://www.playframework.com/documentation/2.1.1/ScalaHome


## Setting up manually

See Zentasks example in detail.

https://github.com/seratch/scalikejdbc/tree/master/scalikejdbc-play-plugin/test/zentasks

### project/Build.scala

```scala
val appDependencies = Seq(
  "com.github.seratch" %% "scalikejdbc"             % "[1.6,)",
  "com.github.seratch" %% "scalikejdbc-play-plugin" % "[1.6,)",
  // substitute this for whatever DB driver you're using:
  "com.h2database"     %  "h2"                      % "1.3,)"
)
```

### conf/application.conf

This plugin uses the default Database configuration.

```
# Database configuration
# ~~~~~
# You can declare as many datasources as you want.
# By convention, the default datasource is named `default`
db.default.driver=org.h2.Driver
db.default.url="jdbc:h2:mem:play"
db.default.user="sa"
db.default.password="sa"

db.secondary.driver=org.h2.Driver
db.secondary.url="jdbc:h2:mem:play2"
db.secondary.user="sa"
db.secondary.password="sa"

# ScalikeJDBC original configuration

#db.default.poolInitialSize=10
#db.default.poolMaxSize=10
#db.default.poolValidationQuery=

scalikejdbc.global.loggingSQLAndTime.enabled=true
scalikejdbc.global.loggingSQLAndTime.logLevel=debug
scalikejdbc.global.loggingSQLAndTime.warningEnabled=true
scalikejdbc.global.loggingSQLAndTime.warningThresholdMillis=1000
scalikejdbc.global.loggingSQLAndTime.warningLogLevel=warn

#scalikejdbc.play.closeAllOnStop.enabled=true

# You can disable the default DB plugin
dbplugin=disabled
evolutionplugin=disabled

# scalikejdbc logging
logger.scalikejdbc=DEBUG
```

### conf/play.plugins

```
10000:scalikejdbc.PlayPlugin
```

### app/models/Project.scala

```scala
import scalikejdbc._
import scalikejdbc.SQLInterpolation._

case class Project(id: Long, folder: String, name: String)

object Project extends SQLSyntaxSupport[Project] {

  // If the table name is same as snake_case'd name of this companion object, you don't need to specify tableName explicitly.
  override val tableName = "project"
  // By default, column names will be cached from meta data automatically when accessing this table for the first time.
  override val columns = Seq("id", "folder", "name")

  def apply(p: ResultName[Project])(rs: WrappedResultSet): Project = new Project(
    id = rs.long(p.id),
    folder = rs.string(p.folder),
    name = rs.string(p.name)
  )

  private val p = Project.syntax("p")

  def find(id: Long)(implicit session: DBSession = AutoSession): Option[Project] = withSQL {
    select.from(Project as p).where.eq(p.id, id)
  }.map(Project(p.resultName)).single.apply()
/*
The above code is mostly same as the following code:
DB.readOnly { implicit s =>
  withSQL { select.from(Company as c).where.eq(c.id, id) }.map(Company(c.resultName)).single.apply()
}
*/

...
}

case class Company(id: Long, name: String)

object Company extends SQLSyntaxSupport[Company] {
  // cannot omit `columnNames` definition for NamedDB
  override val columnNames = Seq("id", "name")

  def apply(c: ResultName[Company])(rs: WrappedResultSet): Project = new Company(id = rs.long(c.id), name = rs.string(c.name))

  private val c = Company.syntax("c")

  def find(id: Long)(implicit session: DBSession = NamedAutoSession('secondary)): Option[Company] = withSQL {
    select.from(Company as c).where.eq(c.id, id)
  }.map(Company(c.resultName)).single.apply()

/*
The above code is mostly same as the following code:
NamedDB('secondary).readOnly { implicit s =>
  withSQL { select.from(Company as c).where.eq(c.id, id) }.map(Company(c.resultName)).single.apply()
}
*/
...
}
```

## Generating models

See also:

https://github.com/seratch/scalikejdbc/tree/master/scalikejdbc-mapper-generator