Some extensions method were added where you can specify a query criteria using typed expressions (see [Readme](https://github.com/sapiens/SqlFu) for examples).

A few .Net methods and properties are supported within a criteria. 

If a column is **string**:
* Substring
* StartsWith
* EndsWith
* ToUpper and ToUpperInvariant
* ToLower and ToLowerInvariant
* Length

If a column is **DateTime**:
* Year
* Day

A column can be contained by an IEnumerable. Only **Contains** method is supported
```csharp
var list= new []{"a","b"};
db.Get<Post>(p=>list.Contains(p.Title)) // select * from Post where Title in ('a','b')
```