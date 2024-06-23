


# API description
```cs
.ToPageList(pagenumber, pageSize)// Count is not returned 
.ToPageList(pagenumber, pageSize, ref totalCount)// Returns Count
.ToPageList(pagenumber, pageSize, ref totalCount,ref totalPage)// Returns Count+ total pages

//Do not consider the lower version can be used
.ToOffsetPage 


// If the database version is newer, use ToOffsetPage instead of ToPageList
//ToPageList supports an earlier version of the database

// Note that ToPagedList with d is not sqlsugar encapsulated
```
# Synchronous paging
```cs
int pagenumber= 1;  // pagenumber starts at 1, not zero
int pageSize = 20;
int totalCount=0;
// Single table paging
var page = db.Queryable<Student>().ToPageList(pagenumber, pageSize, ref totalCount);
// If SqlServer does not want Rownumber, you can use the newer version of ToOffsetPage to support it


// Multi-table paging
var list = db.Queryable<Student>().LeftJoin<School>((st,sc)=>st.SchoolId==sc.Id)
.Select((st,sc)=>new{Id=st.Id,Name=st.Name,SchoolName=sc.Name})
.ToPageList(pageIndex, pageSize, ref totalCount);
```
# Asynchronous paging
```cs
RefAsync<int> total = 0; //REF and OUT do not support asynchronous, so this is the best solution for true asynchronous
Db.Queryable<Order>().ToPageListAsync(pagenumber, pageSize, total); //ToPageAsync
```
# Generated Sql
```sql
SELECT * FROM
(SELECT [ID],[SchoolId],[Name],[CreateTime],ROW_NUMBER()
OVER(ORDER BY GetDate())AS RowIndex FROM [STudent]) T
WHERE RowIndex BETWEEN 1 AND 20
```
SqlSever2012 paging
5.0.3.2 Supported

Replace ToPageList with ToOffsetPage //offest page
Oracle High performance paging
New function: 5.1.2.6-preview03

Oracle divided into two kinds of paging, under special circumstances slow performance can be changed to the following

Replace ToPageList with ToOffsetPage //offest page
Get line number
Mode 1: Only SqlServer or Oracle (row_index) is supported.

[SugarColumn(IsIgnore=true)]// Needs to be added
public int RowIndex{get; set; } // Line number sequence number

db.Queryable<Student>().ToPageList(pageIndex, pageSize, ref totalCount)
Method 2: All are common

// Other databases can do this
int i = 1;
var getAll = db.Queryable<Order>().Mapper((it,cache)=> {
it.num= i; // If there are pages, it needs to be calculated (pageindex-1)*pagesize+i
i++;
}).ToList();
Method 3: Open window function (database needs to support open window function to use)


// Windowing function implementation
//index  =  SqlFunc.RowNumber($"{it.Id} asc ,{it.Name} desc ");
Why isn't Count long
A: The Count of 100 million data takes 1 minute, not to mention the 2 billion data of int.max, so it is not recommended to query count for more than 10 million queries, because the count time is longer than the query data