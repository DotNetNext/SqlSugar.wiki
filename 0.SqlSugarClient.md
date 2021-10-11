##  Database operation object  (Non-thread-safe)
```CS
 SqlSugarClient db = new SqlSugarClient(new ConnectionConfig()
 {
            ConnectionString = "Server=.xxxxx", 
            DbType = DbType.SqlServer,  
            IsAutoCloseConnection = true 
 });
 ``` 
## Database operation object (Singleton , thread-safe)
```CS
 static SqlSugarScope scope= new SqlSugarScope(new ConnectionConfig()
 {
            ConnectionString = "Server=.xxxxx", 
            DbType = DbType.SqlServer, 
            IsAutoCloseConnection = true  
 },
  db=> {
      // A Global configuration
      // db.Aop.xxx=xxxx..
  });
  // B current context configuration
  //scope.Aop.xxx=xxxx..
  
  Task.Run(()=>{
    scope.Queryable<T>().ToList();//A
  });
  //A&B
```