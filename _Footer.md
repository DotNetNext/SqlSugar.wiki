# Object Description
We can operate the database through SqlSugarClient or SqlSugarScope, both of which have the same APIs but different modes.

(1) SqlSugarClient: Native Mode to Access the Database
(2) SqlSugarScope: Singleton Mode to Access the Database
## SqlSugarClient
High Performance: Its usage is similar to Dapper, Ado, and EF. It cannot be used as a singleton. Each context requires a new object, ensuring ultra-high performance. Improper usage may lead to occasional errors. Create a new object through IOC or db.CopyNew() to avoid using the same object in multiple contexts. Detailed explanation of thread issues when using as a singleton.

Question: Why is creating a new object efficient? Because a new C# object doesn't occupy much memory or CPU until there are over 1 million concurrent requests. The database operations are managed by ADO's connection pool, and .NET ORM's performance far exceeds Java's.

## SqlSugarScope
Medium to High Performance: Friendly to beginners, it can solve all thread safety issues except for asynchronous operations while maintaining good performance. Its principle is implemented through AsyncLocal. For asynchronous concurrent operations like Task.WhenAll or when not writing await, use db.CopyNew() to ensure thread safety.

Note: It can only be used as a singleton. Continuously creating new objects is not recommended as it can lead to memory and thread issues. Detailed explanation of these issues.

# 1. Native Mode: SqlSugarClient
1.1.1 Complete Example
```cs
using SqlSugar;  
  
// Create a database object (ensure thread safety by creating a new instance each time, similar to EF and Dappper)  
SqlSugarClient Db = new SqlSugarClient(new ConnectionConfig()  
{  
    ConnectionString = "datasource=demo.db",  
    DbType = DbType.Sqlite,  
    IsAutoCloseConnection = true  
},  
db => {  
    db.Aop.OnLogExecuting = (sql, pars) =>  
    {  
        // Get the native SQL (recommended for version 5.1.4.63 and above, good performance)  
        Console.WriteLine(UtilMethods.GetNativeSql(sql, pars));  
        // Get the non-parameterized SQL (affects performance, especially for large SQLs with many parameters, use for debugging)  
        // Console.WriteLine(UtilMethods.GetSqlString(DbType.SqlServer, sql, pars))  
    };  
    // Note: For multi-tenancy, set as many as you need  
    // db.GetConnection(i).Aop  
});  
  
// Create a database (not supported by Dameng and Oracle)  
Db.DbMaintenance.CreateDatabase();  
  
// Create tables (refer to the documentation for migration)  
Db.CodeFirst.InitTables<Student>(); // Supported by all databases  
  
// Query all records from the table  
var list = Db.Queryable<Student>().ToList();  
  
// Insert  
Db.Insertable(new Student() { SchoolId = 1, Name = "jack" }).ExecuteCommand();  
  
// Update  
Db.Updateable(new Student() { Id = 1, SchoolId = 2, Name = "jack2" }).ExecuteCommand();  
  
// Delete  
Db.Deleteable<Student>().Where(it => it.Id == 1).ExecuteCommand();  
  
// Entity class that matches the database structure  
public class Student  
{  
    [SugarColumn(IsPrimaryKey = true, IsIdentity = true)]  
    public int Id { get; set; }  
    public int? SchoolId { get; set; }  
    public string? Name { get; set; }  
}
```
Demo
[SqlSugarClient_Demo.zip](https://www.donet5.com/_theme/ueditor/utf8-net/net/upload/file/20240304/6384511406385515609529570.zip)


1.2 Using IOC in Native Mode
In this section, we will use SqlSugarClient with the Scope dependency injection pattern.

```cs
// Register context: You can obtain IOC objects in AOP. If there is an existing framework like Furion, this line can be omitted.
services.AddHttpContextAccessor();

// Register SqlSugar using AddScoped
services.AddScoped<ISqlSugarClient>(s =>
{
    // Use SqlSugarClient with Scoped
    SqlSugarClient sqlSugar = new SqlSugarClient(new ConnectionConfig()
    {
        DbType = SqlSugar.DbType.Sqlite,
        ConnectionString = "DataSource=sqlsugar-dev.db",
        IsAutoCloseConnection = true,
    },
    db =>
    {
        // This will be executed for each context
            
        // Obtain IOC objects without requiring the same context
        // var log = s.GetService<Log>();
                
        // Obtain IOC objects requiring the same context
        // var appService = s.GetService<IHttpContextAccessor>();
        // var log = appService?.HttpContext?.RequestServices.GetService<Log>();
                 
        db.Aop.OnLogExecuting = (sql, pars) =>
        {
            // Logging or other logic here
        };
    });
    return sqlSugar;
});
 
 
public class MyClass
{
    private readonly ISqlSugarClient _db;

    public MyClass(ISqlSugarClient db)
    {
        _db = db;
    }

    // Your methods using _db here
}
```
This configuration ensures that SqlSugarClient is properly registered and available for dependency injection throughout your application.