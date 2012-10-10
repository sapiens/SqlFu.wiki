**ver. 1.2.0 (unreleased)**
* DDL fluent interface support
* (possible breaking change) Renamed DBType to DbEngine for better clarity.
* renamed ExecuteScalar<T> to GetValue<T>. But you can still use the old method for now, only it's marked as obsolete
* The DefaultComplexTypeMapper (aka multi poco mapper) now knows to map Nullable(T),TimeSpan,Enum, CultureInfo.
* Misc bug fixed.

**ver. 1.1.0**
* Added support for SQLite and SQlServerCE 4
* Added Transaction Isolation Level support