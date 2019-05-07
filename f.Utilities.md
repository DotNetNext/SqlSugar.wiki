Some common functions
```cs
var list = db.Utilities.DataTableToList(datatable);
```
|Name |Description|Return type|
|-----------|-----------|-----------|
|DataReaderToExpandoObject|||
|DataReaderToExpandoObject|||
|DataReaderToExpandoObject|||  
        List<ExpandoObject> DataReaderToExpandoObjectList(IDataReader reader);
        List<T> DataReaderToList<T>(IDataReader reader);
        string SerializeObject(object value);
        T DeserializeObject<T>(string value);
        T TranslateCopy<T>(T sourceObject);
        SqlSugarEngine CopyContext(bool isCopyEvents = false);
        dynamic DataTableToDynamic(DataTable table);
        List<T> DataTableToList<T>(DataTable table);
        Dictionary<string, object> DataTableToDictionary(DataTable table);
        ICacheService GetReflectionInoCacheInstance();
        void RemoveCacheAll();
        void RemoveCacheAll<T>();
        void RemoveCache<T>(string key);
        void PageEach<T>(IEnumerable<T> pageItems, int pageSize, Action<List<T>> action);