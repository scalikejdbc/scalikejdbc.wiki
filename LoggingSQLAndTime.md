
## Checking the actual SQL and timing

Using LogginSQLAndTime feature, you can check the actual SQL(not exactly) and time.

### Settings

```scala
import scalikejdbc._
GlobalSettings.loggingSQLAndTime = LoggingSQLAndTimeSettings(
  enabled = true,
  logLevel = 'DEBUG,
  warningEnabled = true,
  warningThresholdMillis = 1000L,
  warningLogLevel = 'WARN
)
```

### Output

For example, logging as follows:

```
[warn] s.StatementExecutor$$anon$1 - SQL execution completed

  [Executed SQL]
   select * from user; (3489 ms)

  [Stack Trace]
    ...
    scalikejdbc.StatementExecutor.executeQuery(StatementExecutor.scala:168)
    scalikejdbc.DBSession$$anonfun$list$1.apply(DBSession.scala:74)
    scalikejdbc.DBSession$$anonfun$list$1.apply(DBSession.scala:73)
    scalikejdbc.LoanPattern$.using(LoanPattern.scala:29)
    scalikejdbc.package$.using(package.scala:12)
    scalikejdbc.DBSession.list(DBSession.scala:72)
    scalikejdbc.SQLToList.apply(SQL.scala:112)
    models.User$$anonfun$findAll$1.apply(User.scala:36)
    models.User$$anonfun$findAll$1.apply(User.scala:35)
    scalikejdbc.DB$$anonfun$readOnly$2.apply(DB.scala:177)
    scalikejdbc.DB$$anonfun$readOnly$2.apply(DB.scala:176)
    scalikejdbc.LoanPattern$.using(LoanPattern.scala:29)
    scalikejdbc.package$.using(package.scala:12)
    scalikejdbc.DB.readOnly(DB.scala:176)
    scalikejdbc.DB$$anonfun$readOnly$1.apply(DB.scala:37)
    ...
```
