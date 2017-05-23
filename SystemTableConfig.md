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
## Class and table do not have the same name 表名和类名不一样
db.MappingTables.Add("School","Ado_Student")