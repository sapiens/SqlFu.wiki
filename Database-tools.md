Now it's easier to do some generic db management. 

```csharp
var db= SqlFuDao.GetConnection();
var tools=db.DatabaseTools();

tools.TableExists("Name","dbo");

tools.RenameTable("OldName","NewName");

tools.DropTable("TableNamee");

tools.TruncateTable("TableName");

tools.TableHasColumn("Table","Column");

tools.TableHasPrimaryKey("Table");

tools.GetPrimaryKeyName("Table");

tools.GetCreateTableBuilder<T>().ExecuteDDL();
```