# 1. Clean Model

You do not need to set properties ,ORM reads these Info from system tables

你不需要设置属性,ORM会从系统表读取这些信息

```c
    public class School
    {
        [SugarColumn(IsPrimaryKey = true, IsIdentity = true)]
        public int Id { get; set; }
        public string Name { get; set; }
    }
```
### That's ok
```c
    public class School
    {
        public int Id { get; set; }
        public string Name { get; set; }
    }
```

# 2.MappingTables
Class name and table name do not have the same name 表名和类名不一样
db.MappingTables.Add("School","Ado_Student")

# 3.MappingColumnList
Property name and column name do not have the same name   属性和列名称不一样
db.MappingColumnList.Add(xx,xx,xx)

# 4.IgnoreComumnList
Unnecessary attributes 
db.IgnoreComumnList.Add(xx,xx)