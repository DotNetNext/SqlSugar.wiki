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
| name | description | return type|
| ------ | ------ | ------ |
|GetViewInfoList|Get all tables in the database|List<DbTableInfo>|
|GetTableInfoList|Get all views in the database|List<DbTableInfo>|
|GetColumnInfosByTableName | Get columnInfos By tableName---- |  List<DbColumnInfo>|
| GetIsIdentities |  Get identity columns  |  List<string> |
| GetPrimaries |  Get  Primary key columns  |  List<string> |
| IsAnyTable |  Is any table  | bool |
| IsAnyColumn |  Is any column  | bool |
| IsPrimaryKey |  Is primary key  | bool |
| IsIdentity |  Is identity   | bool |
| IsAnyConstraint |  Is any constraint  | bool |
| DropTable |  Drop table  | bool |
| TruncateTable |  Truncate table  | bool |
| CreateTable |  Create  table  | bool |
| AddColumn |  Add  column  | bool |
| UpdateColumn |  Update  column  | bool |
 