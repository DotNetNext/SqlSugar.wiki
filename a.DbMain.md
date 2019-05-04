## Description
Some special operations on databases
```cs

##### 1.Example
var tables = db.DbMaintenance.GetTableInfoList();
foreach (var table in tables)
{
     Console.WriteLine(table.Description);
}
```

#### 2. APi