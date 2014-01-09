**ver. 2.2.1**
* Sqlite DDL bugs fixed (thanks CharlesW)
* Other bug fixing

**ver. 2.2.0**
* Added support for Poco buddy classes (thanks CaspianCanuck)

**ver. 2.1.0**
* Added support for multiple resultsets (thanks Matt Sollars)
* Added simple Query<T>()
* SqlFuConnection can use an existing DbConnection
* Fixed known bugs
* POCOs can have non public constructors
* Can map to private properties

**ver. 2.0.0**
* Breaking changes - not compatible with v1
 * Replaced DbAccess (IAccessDb) with DbConnection
 * All functionality is implemented via extension methods
* Targets .net 4.5 also.
* Added async methods (.net 4.5 only).
* Improved performance, especially when dealing with dynamic.
* Misc bugs fixed.

**ver. 1.4.1**
* Escape identifier method accounts for user already escaped names 

**ver. 1.4.0**
* Improved performance (~10%)
* Handled a case with PagedQuery where the db provider returned the result of "select count(*)" as long 
* Added extension CreateTable<T> to IAccessDb

**ver. 1.3.1**
* forgot to add Query<T> extension method

**ver. 1.3.0**
* dropped Oracle support
* added extension methods for specifying criteria using typed expressions
* fixed Insert for SqlCe

**ver. 1.2.1**
* updated for CavemanTools 1.6.1
* MySql provider will store DateTimeOffset as DateTime

**ver. 1.2.0**
* Added database migrations support
* Added fluent interface for DDL generation support (SqlServer, Mysql, Postgres, partial Sqlite )
* Added support for stored procedures
* You can set separator for detecting multi poco mapping
* DbAccess now implements IAccessDb interface, much easier to unit test
* (possible breaking change) Renamed DBType to DbEngine for better clarity.
* Renamed ExecuteScalar<T> to GetValue<T>. You can still use the old method, but it's marked as obsolete
* The DefaultComplexTypeMapper (aka multi poco mapper) now knows how to map Nullable(T),TimeSpan,Enum, CultureInfo.
* Misc bugs fixed and improvements.

**ver. 1.1.0**
* Added support for SQLite and SQlServerCE 4
* Added Transaction Isolation Level support