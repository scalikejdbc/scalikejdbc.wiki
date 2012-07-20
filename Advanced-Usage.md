# Advanced Usage

scalikejdbc-mapper-generator creates a model object with some simple methods.
You can add more methods to the object that executes more complicated query.
But unfortunately scalikejdbc-gen doesn't support re-generating now.
When the table's definition is changed, you need to delete the object, execute 'scalikejdbc-gen' and add the same methods again. You may feel it is too painful.


To minimize the cost, How about 'Cake pattern'. 


You have a 'User table' that is created the following ddl now.
```sql
create table user (
  id integer primary key,
  name varchar(30),
  email varchar(300)
);
```

The following Model object is created by hitting 'scalikejdbc-gen user'.

```scala
object User {

  def find(id: Int)(implicit session: DBSession = AutoSession): Option[User] = {

  ....more methods...
}
```


Just change the signature of that when you need to customize.
* Change 'User' object to trait
* define another 'User' object that extends 'User' trait and 'ExtendedUser' trait.

```scala
trait User { self: ExtendedUser =>

  def find(id: Int)(implicit session: DBSession = AutoSession): Option[User] = {

  ....more methods...
}

object User extends User with ExtendedUser
```

'ExtendedUser' trait is the place for you to add new methods.

```scala
trait ExtendedUser { self: User =>
  
  def findByName(name: String)(implicit session: DBSession = AutoSession): Option[User] = {
  ...

}
```
Of course it is not perfect, but shouldn't be so bad as workaround.

