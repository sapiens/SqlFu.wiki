**DbAccess** and **IAccessDb** don't exist anymore. SqlFu functionality is provided by extension methods to DbConnection (implemented by SqlFuConnection). 

The **SqlFuDAo** class acts as a registry where you can configure connection string, logging (similarly to the old DbAccess, but the properties are static and only _OnCommand, OnException, OnOpen_ and _OnClose_ are available) and as a connection factory. You can use the **GetConnection** factory method or you can instantiate the **SqlFuConnection** class (you can consider SqlFuConnection the new DbAccess).

### Important
**DbAccess** open and closed connection automatically, but **SqlFuConnection** doesn't do that. While DbAccess acted more as a DAO, SqlFuConnection is a DbConnection and must be treated as such. So, ALWAYS dispose it.