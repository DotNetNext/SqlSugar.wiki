Some common functions
```cs
var list = db.Utilities.DataTableToList(datatable);
```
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
