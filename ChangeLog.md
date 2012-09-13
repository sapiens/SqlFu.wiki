**ver. 1.2.0 (unreleased)**
* (possible breaking change) Renamed DBType to DbEngine for better clarity.
* The DefaultComplexTypeMapper (aka multi poco mapper) now knows to map Nullable(T),TimeSpan,Enum, CultureInfo.
* Misc bug fixed.

**ver. 1.1.0**
* Added support for SQLite and SQlServerCE 4
* Added Transaction Isolation Level support