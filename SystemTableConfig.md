You do not need to set properties  IsPrimaryKey  IsIdentity
你不需要设置属性 IsPrimaryKey  IsIdentity
```c
    public class School
    {
        [SugarColumn(IsPrimaryKey = true, IsIdentity = true)]
        public int Id { get; set; }
        public string Name { get; set; }
        public virtual List<Student> Students { get; set; }
    }
```
