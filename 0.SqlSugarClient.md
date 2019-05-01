### 1.Create SqlSugarClient
```cs
var config=new ConnectionConfig()
{ 
     DbType=DbType.MySql,
     ConnectionString ="",
     IsAutoCloseConnection=true,
     InitKeyType=InitKeyType.Attribute
};
SqlSugarClient db = new SqlSugarClient(config);
```
 
### 2. Create  ConnectionConfig
| name | description | required |
| ------ | ------ | ------ |
| DbType |DbType.SqlServer Or Other | yes |
| ConnectionString | Database Connection string | yes |
| IsAutoCloseConnection|  true does not need to close the connection|  |
| InitKeyType| Default SystemTable,If you do not have system table permissions, use attribute |  |
| IsShardSameThread|If true, there is only one connection instance in the same thread within the same connection string|  |
| ConfigureExternalServices|  Configure External Services replace default services,For example, Redis storage |  |
| MoreSettings|  More Gobal Settings |  |
|SlaveConnectionConfigs| If SlaveConnectionStrings has value,ConnectionString is write operation, SlaveConnectionStrings is read operation.All operations within a transaction is ConnectionString||


### 3.Create Entity
When inserting or updating, we need the primary key as a condition. We also need to consider whether insertion is an identity.

a.Read from Attribute
```cs
var config=new ConnectionConfig()
{ 
     DbType=DbType.MySql,
     ConnectionString ="",
     IsAutoCloseConnection=true,
     InitKeyType=InitKeyType.Attribute//Read from Attribute
};
public class Student
{
    [SugarColumn(IsPrimaryKey = true, IsIdentity = true]
    public int Id { get; set; }
    public int? SchoolId { get; set; }
    [SugarColumn(ColumnName ="StudentName")]//It's different from the name in the database.
    public string Name { get; set; }
}
```

b.Read primary key and identity information from the database,No need attribute
```cs
var config=new ConnectionConfig()
{ 
     DbType=DbType.MySql,
     ConnectionString ="",
     IsAutoCloseConnection=true,
     InitKeyType=InitKeyType.SystemTable//Read from database
};
//No need attribute
public class Student
{
    public int Id { get; set; }
    public int? SchoolId { get; set; }
    public string Name { get; set; }
}
```

### 4.Complex parameter description
#### ConnectionConfig.SlaveConnectionConfigs
Read-write separation after configuration
```cs
SqlSugarClient db = new SqlSugarClient(new ConnectionConfig()
{
                ConnectionString = Config.ConnectionString,//Master Connection
                DbType = DbType.SqlServer,
                InitKeyType=InitKeyType.Attribute,
                IsAutoCloseConnection = true,
                SlaveConnectionConfigs = new List<SlaveConnectionConfig>() {
                     new SlaveConnectionConfig() { HitRate=10, ConnectionString=Config.ConnectionString2 } ,
                       new SlaveConnectionConfig() { HitRate=10, ConnectionString=Config.ConnectionString2 }
                }
 });
 ```