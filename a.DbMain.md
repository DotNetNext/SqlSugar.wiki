## Description
Some special operations on databases


##### 1.Example
```cs

var tables = db.DbMaintenance.GetTableInfoList();
foreach (var table in tables)
{
     Console.WriteLine(table.Description);
}
```

#### 2. APi