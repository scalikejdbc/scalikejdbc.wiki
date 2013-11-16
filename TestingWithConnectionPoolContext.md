------
__This page is no longer maintained. See http://scalikejdbc.org/__
------

```scala
import org.scalatest._
import org.scalatest.matchers._

import scalikejdbc._
import org.joda.time._

// NEVER used for this test
trait DefaultSettings {
  Class.forName("org.postgresql.Driver")
  ConnectionPool.singleton("jdbc:postgresql://localhost:5432/dummy", "never", "used")
}

// used for this test
trait InMemoryDB {
  Class.forName("org.h2.Driver")
  implicit val context: ConnectionPoolContext = new MultipleConnectionPoolContext(
    ConnectionPoolContext.DEFAULT_NAME -> CommonsConnectionPoolFactory.apply("jdbc:h2:mem:test", "", "")
  )
  DB localTx { implicit session =>
    SQL("create table members (id bigint primary key, name varchar(256), created_at timestamp not null);").execute.apply()
    (1 to 1000) foreach { i =>
      SQL("insert into users values (?,?,?)").bind(i, "user%05d".format(i), DateTime.now).update.apply()
    }
  }
}


object Member {
  def countAll()(implicit session: DBSession = AutoSession
    context: ConnectionPoolContext = NoConnectionPoolContext): Long = {
    SQL("select count(1) c from members").map(rs => rs.long("c")).single.apply.get
  }
}

// override ConnectionPoolContext with InMemoryDB trait
class CPContextWithAutoSessionSpec extends FlatSpec with ShouldMatchers with DefaultSettings with InMemoryDB {

  behavior of "ConnectionPoolContext with AutoSession"

  it should "count all" in {
    Member.countAll() should equal(1000L)
  }
}
```