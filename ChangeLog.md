**ver. 1.2.0 (unreleased)**
* Added fluent interface for DDL generation support (SqlServer, Mysql, Postgres, partial Sqlite ) - WiP
* Added database migrations support
* Added support for stored procedures
* You can set separator for to detect multi poco mapping
* DbAccess now implements IAccessDb interface, much easier to unit test
* (possible breaking change) Renamed DBType to DbEngine for better clarity.
* renamed ExecuteScalar<T> to GetValue<T>. You can still use the old method, but it's marked as obsolete
* The DefaultComplexTypeMapper (aka multi poco mapper) now knows to map Nullable(T),TimeSpan,Enum, CultureInfo.
* Misc bug fixed.

**ver. 1.1.0**
* Added support for SQLite and SQlServerCE 4
* Added Transaction Isolation Level support