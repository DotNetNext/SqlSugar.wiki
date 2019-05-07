Some common functions

### Use case
```cs
var list = db.Utilities.DataTableToList(datatable);
```
### API
|Name |Description|Return type|
|-----------|-----------|-----------|
|DataReaderToExpandoObject||ExpandoObject|
|DataReaderToExpandoObjectList||   List<ExpandoObject>|
|DataReaderToList|| List<T>|  
|SerializeObject|| string|  
|DeserializeObject||string|   
|TranslateCopy||T|          
|DeserializeObject||T| 
|DataTableToDynamic||dynamic| 
|DataTableToList||List<T>| 
|DataTableToDictionary||Dictionary<string, object>| 
|RemoveCacheAll|Clear the cache in ORM||         
|PageEach|Memory Page||     

### PageEach
````cs
List<int> ids = Enumerable.Range(1, 100000).ToList();
db.Utilities.PageEach(ids, 10, list =>
{
  //list.Count()==10
});
````