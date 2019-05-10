## 一、SQL语句

1.什么是SQL

SQL（structured query language）：结构化查询语言

SQL是一种对关系型数据库中的数据进行定义和操作的语言

SQL语言简洁，语法简单，好学好用

2.什么是SQL语句

使用SQL语言编写出来的句子\代码，就是SQL语句

在程序运行过程中，要想操作（增删改查，CRUD）数据库中的数据，必须使用SQL语句

3.SQL语句的特点

不区分大小写（比如数据库认为user和UsEr是一样的）

每条语句都必须以分号 ; 结尾

4.SQL中的常用关键字有

select、insert、update、delete、from、create、where、desc、order、by、group、table、alter、view、index等等

数据库中不可以使用关键字来命名表、字段

## 二、SQL语句的种类

1.数据定义语句（DDL：Data Definition Language）

包括create和drop等操作

在数据库中创建新表或删除表（create table或 drop table）

 
2.数据操作语句（DML：Data Manipulation Language）

包括insert、update、delete等操作

上面的3种操作分别用于添加、修改、删除表中的数据

 
3.数据查询语句（DQL：Data Query Language）

可以用于查询获得表中的数据

关键字select是DQL（也是所有SQL）用得最多的操作

其他DQL常用的关键字有where，order by，group by和having

## 三、基本操作

1.创建表

create table 表名 (字段名1 字段类型1, 字段名2 字段类型2, …) ;

create table if not exists 表名 (字段名1 字段类型1, 字段名2 字段类型2, …) ;

示例

```objc
create table t_student (id integer, name text, age integer, score real) ;
```

2.字段类型

SQLite将数据划分为以下几种存储类型：

integer : 整型值

real : 浮点值

text : 文本字符串

blob : 二进制数据（比如文件）

注意：实际上SQLite是无类型的，就算声明为integer类型，还是能存储字符串文本（主键除外）

建表时声明啥类型或者不声明类型都可以，也就意味着创表语句可以这么写：

```objc
create table t_student(name, age);
```
提示：为了保持良好的编程规范、方便程序员之间的交流，编写建表语句的时候最好加上每个字段的具体类型

3.删表

格式

drop table 表名 ;

drop table if exists 表名 ;

示例

```objc
drop table t_student ;
```

4.插入数据（insert）

格式

insert into 表名 (字段1, 字段2, …) values (字段1的值, 字段2的值, …) ;

示例

```objc
insert into t_student (name, age) values ('mj', 10) ; 
```
注意

数据库中的字符串内容应该用单引号 ' 括住

5.更新数据（update）

格式

update 表名 set 字段1 = 字段1的值, 字段2 = 字段2的值, … ;

示例

```objc
update t_student set name = 'jack', age = 20 ; 
```
注意

上面的示例会将t_student表中所有记录的name都改为jack，age都改为20

6.删除数据（delete）

格式

delete from 表名 ;

示例

```objc
delete from t_student ;
```
注意

上面的示例会将t_student表中所有记录都删掉

7.条件语句

如果只想更新或者删除某些固定的记录，那就必须在DML语句后加上一些条件

条件语句的常见格式

where 字段 = 某个值 ;   // 不能用两个 =

where 字段 is 某个值 ;   // is 相当于 =

where 字段 != 某个值 ;

where 字段 is not 某个值 ;   // is not 相当于 !=

where 字段 > 某个值 ;

where 字段1 = 某个值 and 字段2 > 某个值 ;  // and相当于C语言中的 &&

where 字段1 = 某个值 or 字段2 = 某个值 ;  //  or 相当于C语言中的 ||

示例

将t_student表中年龄大于10 并且 姓名不等于jack的记录，年龄都改为 5

```objc
update t_student set age = 5 where age > 10 and name != 'jack' ;
```

删除t_student表中年龄小于等于10 或者 年龄大于30的记录

```objc
delete from t_student where age <= 10 or age > 30 ;
```

下面语句的作用
```objc
update t_student set score = age where name = 'jack' ;
```

将t_student表中名字等于jack的记录，score字段的值 都改为 age字段的值

8.DQL语句

格式

```objc
select 字段1, 字段2, … from 表名 ;
 
select * from 表名;  // 查询所有的字段
```

示例
```objc
select name, age from t_student ;
 
select * from t_student ;
 
select * from t_student where age > 10 ; // 条件查询
```

9.起别名

格式(字段和表都可以起别名)

select 字段1 别名 , 字段2 别名 , … from 表名 别名 ;

select 字段1 别名, 字段2 as 别名, … from 表名 as 别名 ;

select 别名.字段1, 别名.字段2, … from 表名 别名 ;

示例

```objc
select name myname, age myage from t_student ;
```

给name起个叫做myname的别名，给age起个叫做myage的别名
```objc
select s.name, s.age from t_student s ;
```

给t_student表起个别名叫做s，利用s来引用表中的字段

10.计算记录的数量

格式

select count (字段) from 表名 ;

select count ( * ) from 表名 ;

示例
```objc
select count (age) from t_student ;
 
select count ( * ) from t_student where score >= 60;
```

11.排序

查询出来的结果可以用order by进行排序

select * from t_student order by 字段 ;

```objc
select * from t_student order by age ;
```

默认是按照升序排序（由小到大），也可以变为降序（由大到小）

```objc
select * from t_student order by age desc ; //降序
 
select * from t_student order by age asc ;  // 升序（默认）
```

也可以用多个字段进行排序

```objc
select * from t_student order by age asc, height desc ;
```

先按照年龄排序（升序），年龄相等就按照身高排序（降序）

12.limit

使用limit可以精确地控制查询结果的数量，比如每次只查询10条数据

格式

select * from 表名 limit 数值1, 数值2 ;

示例

```objc
select * from t_student limit 4, 8 ;
```

可以理解为：跳过最前面4条语句，然后取8条记录

limit常用来做分页查询，比如每页固定显示5条数据，那么应该这样取数据

第1页：limit 0, 5

第2页：limit 5, 5

第3页：limit 10, 5

…

第n页：limit 5*(n-1), 5

 

select * from t_student limit 7 ;这条语句的作用相当于select * from t_student limit 0, 7 ;表示取最前面的7条记录

 

四、约束

1.简单约束

建表时可以给特定的字段设置一些约束条件，常见的约束有

not null ：规定字段的值不能为null

unique ：规定字段的值必须唯一

default ：指定字段的默认值

（建议：尽量给字段设定严格的约束，以保证数据的规范性）

 

示例

create table t_student (id integer, name text not null unique, age integer not null default 1) ;

name字段不能为null，并且唯一

age字段不能为null，并且默认为1

 

2.主键约束

（1）简单说明

如果t_student表中就name和age两个字段，而且有些记录的name和age字段的值都一样时，那么就没法区分这些数据，造成数据库的记录不唯一，这样就不方便管理数据

良好的数据库编程规范应该要保证每条记录的唯一性，为此，增加了主键约束

也就是说，每张表都必须有一个主键，用来标识记录的唯一性

（2）什么是主键？

主键（Primary Key，简称PK）用来唯一地标识某一条记录

例如t_student可以增加一个id字段作为主键，相当于人的身份证

主键可以是一个字段或多个字段

（3）主键的设计原则

主键应当是对用户没有意义的

永远也不要更新主键

主键不应包含动态变化的数据

主键应当由计算机自动生成

（4）主键的声明

在创表的时候用primary key声明一个主键

```objc
create table t_student (id integer primary key, name text, age integer) ;
```
integer类型的id作为t_student表的主键

主键字段

只要声明为primary key，就说明是一个主键字段

主键字段默认就包含了not null 和 unique 两个约束

说明：如果想要让主键自动增长（必须是integer类型），应该增加autoincrement

```objc
create table t_student (id integer primary key autoincrement, name text, age integer) ;
```

3.外键约束

利用外键约束可以用来建立表与表之间的联系

外键的一般情况是：一张表的某个字段，引用着另一张表的主键字段

新建一个外键

```objc
create table t_student (id integer primary key autoincrement, name text, age integer, class_id integer, constraint fk_student_class foreign key (class_id) references t_class (id));
```

t_student表中有一个叫做fk_t_student_class_id_t_class_id的外键

这个外键的作用是用t_student表中的class_id字段引用t_class表的id字段

 

4.表连接查询

表连接查询：需要联合多张表才能查到想要的数据

表连接的类型

内连接：inner join 或者 join  （显示的是左右表都有完整字段值的记录）

左外连接：left outer join （保证左表数据的完整性）

示例

查询0316iOS班的所有学生

```objc
select s.name,s.age from t_student s, t_class c where s.class_id = c.id and c.name = '0316iOS';
```

## 四、SQLITE3函数总结

* 打开数据库

打开数据库链接sqlite3_open使用方法

原型：

```objc
SQLITE_API int sqlite3_open(
  const char *filename,   /* Database filename (UTF-8) */
  sqlite3 **ppDb          /* OUT: SQLite db handle */
);
```

用这个函数打开数据库操作。

须要传入两个参数：

一是数据库文件名称，比方`Students.sqlite`在iOS中通常是数据库路径(Char *类型)

```objc
NSString * file = [documentsPath stringByAppendingPathComponent:@"Students.sqlite"];
const char *cSql = [file UTF8String];
```

二是`sqlite3 **`參数即前面提到的重要数据结构。

这个结构底层细节怎样。你不要管它。函数返回值表示操作是否正确，假设是`SQLITE_OK`则表示操作正常。相关的返回值sqlite定义了一些宏。

具体这些宏的含义能够參考sqlite3.h文件。里面有具体定义.

參考代码例如以下:

```objc
//指向数据库的指针
static sqlite3 * db = nil;

//打开数据库
+ (sqlite3 *)open
{
    //推断数据库对象是否打开, 即db 是否有值
    if (db != nil) {
        //db有值, 直接使用,不须要再打开
        return db;
    }
    
#pragma ------第一次实现了拷贝 第二次须要推断documents里面是否已经有数据库文件
    //先找到documents文档
    NSString * documentsPath = kDocuments;
    //在documents 里面 拼接一个目录
    NSString * file = [documentsPath stringByAppendingPathComponent:@"Students.sqlite"];
    //从包里面取到 叫Students名字 后缀是sqlite的文件
    NSString * bundleFile = [[NSBundle mainBundle]pathForResource:@"Students" ofType:@"sqlite"];
    //创建文件管理器
    NSFileManager * fileManager = [NSFileManager defaultManager];

    //推断文件是否存在
    if ([fileManager fileExistsAtPath:file] == NO) {
        
        //然后把包里的文件复制到documents目录里
        [fileManager copyItemAtPath:bundleFile toPath:file error:nil];
        //UTF8tring 会把C语言 转换为 OC字符串    
    }
    sqlite3_open([file UTF8String], &db);
    
    return db;
}
```

* 关闭数据库

原型：`SQLITE_API int sqlite3_close(sqlite3 *);`

參考代码例如以下:

```objc
//关闭数据库
+ (void)close
{
    sqlite3_close(db);
    db = nil;    
}
```

* SQL语句操作

*当数据库被打开后执行创建数据库表 `sqlite3_exec:`

```objc
SQLITE_API int sqlite3_exec(
  sqlite3*,                                  /* An open database */
  const char *sql,                           /* SQL to be evaluated */
  int (*callback)(void*,int,char**,char**),  /* Callback function */
  void *,                                    /* 1st argument to callback */
  char **errmsg                              /* Error msg written here */
);
```
这就是运行一条sql语句的函数。

第1个參数不再说了，是前面open函数得到的指针。说了是重要数据结构。

第2个參数const char *sql 是一条 sql 语句。以/0结尾。

第3个參数sqlite3_callback 是回调，当这条语句运行之后，sqlite3会去调用你提供的这个函数。

第4个參数void * 是你所提供的指针，你能够传递不论什么一个指针參数到这里，这个參数终于会传到回调函数里面。假设不须要传递指针给回调函数。能够填NULL。等下我们再看回调函数的写法，以及这个參数的使用。

第5个參数char ** errmsg 是错误信息。

注意是指针的指针。sqlite3里面有非常多固定的错误信息。

运行sqlite3_exec之后，运行失败时能够查阅这个指针（直接 printf(“%s/n”,errmsg)）得到一串字符串信息，这串信息告诉你错在什么地方。sqlite3_exec函数通过改动你传入的指针的指针，把你提供的指针指向错误提示信息，这样sqlite3_exec函数外面就能够通过这个 char*得到详细错误提示。

说明：通常，sqlite3_callback 和它后面的 void * 这两个位置都能够填 NULL。

填NULL表示你不须要回调。比方你做 insert 操作，做 delete 操作,做update 操作，就没有必要使用回调。而当你做 select 时，就要使用回调。由于 sqlite3 把数据查出来，得通过回调告诉你查出了什么数据。

參考代码例如以下:

```objc
// 创建数据库表语句 , primary key autoincrement修饰主键在表中值是唯一存在(最后一个单词自动增加)
// 条件：
// 1.表中必须要有一个主键；
// 2.在插入数据时主键自动增加使用 autoincrement修饰;
// 3.主键的值在表中是唯一的，如果插入的数据主键值一样则不能添加在表内
NSString * sqliteStr = @"create table if not exists StudentList(stu_number integer primary key autoincrement,stu_name text,stu_gender text,stu_age integer)";
// 执行语句
sqlite3_exec(db, [sqliteStr UTF8String], NULL,NULL, NULL);
```

* 验证数据库语句，nByte传-1时自动计算zSql数据库语句长度`sqlite3_prepare_v2:`

原型：

```objc
SQLITE_API int sqlite3_prepare_v2(
  sqlite3 *db,            /* Database handle */
  const char *zSql,       /* SQL statement, UTF-8 encoded */
  int nByte,              /* Maximum length of zSql in bytes. */
  sqlite3_stmt **ppStmt,  /* OUT: Statement handle */
  const char **pzTail     /* OUT: Pointer to unused portion of zSql */
)
```
參考代码例如以下:
```objc
int result =sqlite3_prepare_v2(db, "select * from BJS140523 ", -1, &stmt, nil);
if(result == SQLITE_OK) {
}
```

* 从数据库中取出每条数据的每一列对应的数据`sqlite3_column_`

原型：
```objc
SQLITE_API const void *sqlite3_column_blob(sqlite3_stmt*, int iCol);
SQLITE_API int sqlite3_column_bytes(sqlite3_stmt*, int iCol);
SQLITE_API int sqlite3_column_bytes16(sqlite3_stmt*, int iCol);
SQLITE_API double sqlite3_column_double(sqlite3_stmt*, int iCol);
SQLITE_API int sqlite3_column_int(sqlite3_stmt*, int iCol);
SQLITE_API sqlite3_int64 sqlite3_column_int64(sqlite3_stmt*, int iCol);
SQLITE_API const unsigned char *sqlite3_column_text(sqlite3_stmt*, int iCol);
SQLITE_API const void *sqlite3_column_text16(sqlite3_stmt*, int iCol);
SQLITE_API int sqlite3_column_type(sqlite3_stmt*, int iCol);
SQLITE_API sqlite3_value *sqlite3_column_value(sqlite3_stmt*, int iCol);
```

參考代码例如以下:

```objc
 int sID = sqlite3_column_int(stmt, 0);//列的编号从0開始
 const unsigned char * sName = sqlite3_column_text(stmt, 1);
 int sAge = sqlite3_column_int(stmt, 2);
 const unsigned char * sSex = sqlite3_column_text(stmt, 3);
```

* 使用这个函数在记录集中移动`sqlite3_step()`

原型：

`SQLITE_API int sqlite3_step(sqlite3_stmt*);`

參考代码例如以下:

```objc
    if (falg == SQLITE_OK) {
        sqlite3_step(stmt);
    }
```

* 释放和关闭数据库`sqlite3_finalize()`

原型：

`SQLITE_API int sqlite3_finalize(sqlite3_stmt *pStmt);`

參考代码例如以下:
`sqlite3_finalize(stmt);`

* 绑定数据`sqlite3_bind_text`

```objc
//bind  绑定 
原型：
SQLITE_API int sqlite3_bind_blob(sqlite3_stmt*, int, const void*, int n, void(*)(void*));
SQLITE_API int sqlite3_bind_double(sqlite3_stmt*, int, double);
SQLITE_API int sqlite3_bind_int(sqlite3_stmt*, int, int);
SQLITE_API int sqlite3_bind_int64(sqlite3_stmt*, int, sqlite3_int64);
SQLITE_API int sqlite3_bind_null(sqlite3_stmt*, int);
SQLITE_API int sqlite3_bind_text(sqlite3_stmt*, int, const char*, int n, void(*)(void*));
SQLITE_API int sqlite3_bind_text16(sqlite3_stmt*, int, const void*, int, void(*)(void*));
SQLITE_API int sqlite3_bind_value(sqlite3_stmt*, int, const sqlite3_value*);
SQLITE_API int sqlite3_bind_zeroblob(sqlite3_stmt*, int, int n);
```

參考代码例如以下:
```objc
    int falg = sqlite3_prepare_v2(db, "update BJS140523 set sSex = ?,sAge = ? where sID = ?", -1, &stmt, nil);
    //绑定
    //问号是从 1 開始的
    sqlite3_bind_text(stmt,1,[sex UTF8String], -1, NULL);
    sqlite3_bind_int(stmt, 2, age);
    sqlite3_bind_int(stmt, 3, sID);
```

## 项目Demo

* 数据模型文件代码
```objc

#import <Foundation/Foundation.h>
 
@interface StudentEntity : NSObject
 
@property(nonatomic,assign)NSInteger number;
@property(nonatomic,copy)NSString *name;
@property(nonatomic,copy)NSString *gender;
@property(nonatomic,assign)NSInteger age;
 
@end
```

```objc
#import "StudentEntity.h"
 
@implementation StudentEntity
 
@end
```

* 数据库操作文件

```objc
#import <Foundation/Foundation.h>
 
 
@class StudentEntity ;
 
@interface DataBaseHandle : NSObject
 
+(instancetype)dataBaseHandleWithDataBaseName:(NSString *)dataBaseName;
 
// 打开数据库
-(void)openDataBase ;
// 关闭数据库
-(void)closeDataBase ;
 
// 插入数据
-(void)insertDataWithKeyValues:(StudentEntity *)entity ;
 
// 更新
-(void)updateStudentGender:(NSString *)gender byNumber:(NSInteger)number ;
 
// 查询
// 查询所有数据
-(NSArray<StudentEntity *> *)selectAllKeyValues ;
 
// 根据条件查询
-(StudentEntity *)selectOneStudentByNumber:(NSInteger)number ;
 
// 模糊查询,只要包含 likeName 内容
-(StudentEntity *)selectOneStudentLikeName:(NSString *)likeName ;
 
// 删除表中数据
-(void)deleteOneStudentByNumber:(NSInteger)number ;
 
// 删除表
-(void)dropTable;
 
 
@end
```

```objc
#import "DataBaseHandle.h"
 
#import "StudentEntity.h"
#import <sqlite3.h>
 
@interface DataBaseHandle ()
 
@property (nonatomic , copy)NSString * dataBaseName ;
 
@end
 
@implementation DataBaseHandle
 
static sqlite3 * db ;
 
+(instancetype)dataBaseHandleWithDataBaseName:(NSString *)dataBaseName
{
    DataBaseHandle * dataBaseHandle = [[self alloc] init];
    dataBaseHandle.dataBaseName = dataBaseName ;
    
    NSString * dataBaseFile = [dataBaseHandle dataBaseFile];
    
    // 打开数据库
    int result = sqlite3_open([dataBaseFile UTF8String], &db);
    
    if (result == SQLITE_OK) {
        // 创建数据库表语句 , primary key autoincrement 修饰主键在表中值是唯一存在(最后一个单词自动增加)
        // 条件：
        // 1.表中必须要有一个主键；
        // 2.在插入数据时主键自动增加使用 autoincrement 修饰;
        // 3.主键的值在表中是唯一的，如果插入的数据主键值一样则不能添加在表内
        NSString * sqliteStr = @"create table if not exists StudentList(stu_number integer primary key autoincrement,stu_name text,stu_gender text,stu_age integer)";
        // 执行语句
        sqlite3_exec(db, [sqliteStr UTF8String], NULL, NULL, NULL);
    }
    
    return dataBaseHandle ;
}
 
// 数据库文件存放所在的 Caches 文件夹路径
-(NSString *)dataBasePath
{
    return [NSSearchPathForDirectoriesInDomains(NSCachesDirectory, NSUserDomainMask, YES) lastObject];
}
 
// 数据库文件路径
-(NSString *)dataBaseFile
{
    return [[self dataBasePath] stringByAppendingPathComponent:[self.dataBaseName stringByAppendingString:@".db"]];
}
 
// 打开数据库
-(void)openDataBase
{
    NSString * dataBaseFile = [self dataBaseFile];
 
    NSLog(@"%@",dataBaseFile);
    
    int result = sqlite3_open([dataBaseFile UTF8String], &db);
    
    if (result == SQLITE_OK) {
        NSLog(@"打开成功");
    }
    else{
        NSLog(@"打开失败");
    }
}
 
// 关闭数据库
-(void)closeDataBase
{
    int result = sqlite3_close(db);
    NSLog(@"%@",result == SQLITE_OK ? @"关闭成功":@"关闭失败");
}
 
// 插入数据
-(void)insertDataWithKeyValues:(StudentEntity *)entity
{
    // 1.打开数据库
    [self openDataBase];
    
    // 2.插入语句
    NSString * sqlStr = @"insert into StudentList(stu_name,stu_gender,stu_age,stu_number)values(?,?,?,?)";
 
    // 3.创建数据管理指针
    sqlite3_stmt * stmt = nil ;
    
    // 4.验证数据库语句，
    int result = sqlite3_prepare_v2(db, [sqlStr UTF8String], -1, &stmt, NULL);
    
    if (result == SQLITE_OK) {
        NSLog(@"可以插入数据");
        // 5.帮定数据
        // 参数：数据库管理指针 , 在 sqlStr 的第n个 ？, 数据库语句 , 语句长度(-1表示自动计算长度) ,
        sqlite3_bind_text(stmt, 1, [entity.name UTF8String], -1, NULL);
        sqlite3_bind_text(stmt, 2, [entity.gender UTF8String], -1, NULL);
        sqlite3_bind_int(stmt, 3, (int)entity.age);
        sqlite3_bind_int(stmt, 4, (int)entity.number);
 
        // 6.让 sql 语句执行
        sqlite3_step(stmt);
    }
    
    // 7.释放
    sqlite3_finalize(stmt);
    
    // 8.关闭数据库
    [self closeDataBase];
}
 
// 更新数据
-(void)updateStudentGender:(NSString *)gender byNumber:(NSInteger)number
{
    [self openDataBase];
    
    sqlite3_stmt * stmt = nil ;
    
    NSString * sql = @"update StudentList set stu_gender = ? where stu_number = ?";
    
    int result = sqlite3_prepare_v2(db, [sql UTF8String], -1, &stmt, NULL);
    
    if (result == SQLITE_OK) { // 是否可以执行
        
        sqlite3_bind_text(stmt, 1, [gender UTF8String], -1, NULL);
        sqlite3_bind_int(stmt, 2, (int)number);
        
        sqlite3_step(stmt);
    }
    
    sqlite3_finalize(stmt);
    [self closeDataBase];
}
 
// 查询所有数据
-(NSArray<StudentEntity *> *)selectAllKeyValues
{
    
    // 1.打开数据库
    [self openDataBase];
    
    // 2.准备语句
    NSString * sql = @"select * from StudentList ";
    
    // 3.创建数据管理指针
    sqlite3_stmt * stmt = nil ;
    
    // 4.验证语句是否正确
    int result = sqlite3_prepare_v2(db, [sql UTF8String], -1, &stmt, NULL);
    
    NSMutableArray * mArr = [[NSMutableArray alloc] initWithCapacity:0];
 
    if (result == SQLITE_OK) {
        
        // 5.获取数据
        while (sqlite3_step(stmt) == SQLITE_ROW) {
            StudentEntity * entity = [[StudentEntity alloc] init];
            [mArr addObject:entity];
            
            entity.number = sqlite3_column_int(stmt, 0);
            entity.name = [NSString stringWithUTF8String:(char *)sqlite3_column_text(stmt, 1)];
            entity.gender = [NSString stringWithUTF8String:(char *)sqlite3_column_text(stmt, 2)];
            entity.age = sqlite3_column_int(stmt, 3);
        }
    }
    
    // 6.释放 和 关闭数据库
    sqlite3_finalize(stmt);
    [self closeDataBase];
    
    return mArr ;
}
 
// 查询某一个满足条件的数据
-(StudentEntity *)selectOneStudentByNumber:(NSInteger)number
{
    [self openDataBase];
    
    // 数据库语句：* 表示每条数据的所有字段；? 表示需要帮定的值
    NSString * sql = @"select * from StudentList where stu_number = ?";
    // 多条件查询如：@"select * from StudentList where stu_number = ? and stu_name = ?"
    // @"select * from StudentList where stu_number = ? or stu_name"
    // @"select * from StudentList where stu_number > ?"
    // @"select * from StudentList where stu_number > ? limit 5" 满足条件的5条数据
    // @"select * from StudentList where stu_number > ? limit 3,5" 跳过前三条数据 接着取后5条
    // @"select * from StudentList where stu_number > ?  order by stu_age disc " 在数据库中的数据满足条件 stu_number > ?(帮定的值) 选出的个数，然后以 stu_age 列把数据降序排列
    // @"select stu_name,stu_age from StudentList where ...... " 选出满足条件数据条的 stu_name 和 stu_age 值
 
    
    // 创建数据管理指针
    sqlite3_stmt * stmt = nil ;
    StudentEntity * entity = [[StudentEntity alloc] init];
    
    // 验证语句是否正确
    int result = sqlite3_prepare_v2(db, [sql UTF8String], -1, &stmt, NULL);
    
    if (result == SQLITE_OK) {
        // 帮定参数
        sqlite3_bind_int(stmt, 1, (int)number);
        sqlite3_bind_text(stmt, 2, [@"李四" UTF8String], -1, NULL);
        
        while (sqlite3_step(stmt) == SQLITE_ROW) {
            entity.number = sqlite3_column_int(stmt, 0);
            entity.name = [NSString stringWithUTF8String:(char *)sqlite3_column_text(stmt, 1)];
            entity.gender = [NSString stringWithUTF8String:(char *)sqlite3_column_text(stmt, 2)];
            entity.age = sqlite3_column_int(stmt, 3);
        }
    }
    
    sqlite3_finalize(stmt);
    [self closeDataBase];
    
    return entity ;
}
 
// 模糊查询
-(StudentEntity *)selectOneStudentLikeName:(NSString *)likeName
{
    [self openDataBase];
    
    sqlite3_stmt * stmt = nil ;
    StudentEntity * entit = [[StudentEntity alloc] init] ;
    
    NSString * sql = [NSString stringWithFormat:@"select * from StudentList where stu_name like '%%%@%%'",likeName];
    
    int result = sqlite3_prepare_v2(db, [sql UTF8String], -1, &stmt, NULL);
    
    if (result == SQLITE_OK) {
        
        NSLog(@"可以模糊查询");
        
//        sqlite3_bind_text(stmt, 1, [likeName UTF8String], -1, NULL);
        
        while (sqlite3_step(stmt) == SQLITE_ROW) {
            entit.number = sqlite3_column_int(stmt, 0);
            entit.name = [NSString stringWithUTF8String:(char *)sqlite3_column_text(stmt, 1)];
            entit.gender = [NSString stringWithUTF8String:(char *)sqlite3_column_text(stmt, 2)];
            entit.age = sqlite3_column_int(stmt, 3);
        }
    }
    
    sqlite3_finalize(stmt);
    [self closeDataBase];
    
    return entit ;
}
 
// 删除表中的数据
-(void)deleteOneStudentByNumber:(NSInteger)number
{
    [self openDataBase];
    
    NSString * sql = @"delete from StudentList where stu_number = ?";
    
    sqlite3_stmt * stmt = nil ;
    
    int result = sqlite3_prepare_v2(db, [sql UTF8String], -1, &stmt, NULL);
    
    if (result == SQLITE_OK) {
        
        sqlite3_bind_int(stmt, 1, (int)number);
        
        // 执行语句
        sqlite3_step(stmt);
    }
    
    sqlite3_finalize(stmt);
    [self closeDataBase];
}
 
// 删除整个表
-(void)dropTable
{
    [self openDataBase];
    
    NSString * sql = @"drop table StudentList";
    
    sqlite3_stmt * stmt = nil ;
    
    int result = sqlite3_prepare_v2(db, [sql UTF8String], -1, &stmt, NULL);
    
    if (result == SQLITE_OK) {
        NSLog(@"成功删除当前表");
        sqlite3_step(stmt);
    }
    
    sqlite3_finalize(stmt);
    [self closeDataBase];
}
 
 
@end
```

* 使用数据库操作的测试代码

```objc
#import <UIKit/UIKit.h>
 
@interface ViewController : UIViewController
 
 
@end
```

```objc
#import "ViewController.h"
 
#import "DataBaseHandle.h"
#import "StudentEntity.h"
 
@interface ViewController ()
 
@end
 
@implementation ViewController
 
- (void)viewDidLoad {
    [super viewDidLoad];
 
    
    DataBaseHandle * dataBaseHandle = [DataBaseHandle dataBaseHandleWithDataBaseName:@"StudentDB"];
    
    // 查询所有缓存的数据
    NSArray * allStudents = [dataBaseHandle selectAllKeyValues];
    
    
    // 1.插入数据
    StudentEntity * entity = [[StudentEntity alloc] init];
    entity.number = 1000 ;
    entity.name = @"张三";
    entity.gender = @"男";
    entity.age = 20 ;
    
    StudentEntity * entity2 = [[StudentEntity alloc] init];
    entity2.number = 1001 ;
    entity2.name = @"李四";
    entity2.gender = @"女";
    entity2.age = 25 ;
    
    [dataBaseHandle insertDataWithKeyValues:entity];
    [dataBaseHandle insertDataWithKeyValues:entity2];
 
    // 2.查询所有数据
    allStudents = [dataBaseHandle selectAllKeyValues];
    
    // 查询单个数据
    StudentEntity * selectStudent = [dataBaseHandle selectOneStudentByNumber:1000];
    StudentEntity * selectStudent2 = [dataBaseHandle selectOneStudentByNumber:1001];
    
    
    
    // 3.更新数据
    [dataBaseHandle updateStudentGender:@"女" byNumber:1000];
    [dataBaseHandle updateStudentGender:@"男" byNumber:1001];
    
    // 查询所有数据
    allStudents = [dataBaseHandle selectAllKeyValues];
    
    
    
    [dataBaseHandle deleteOneStudentByNumber:1001];
    
    // 查询所有数据
    allStudents = [dataBaseHandle selectAllKeyValues];
    
    // 查询单个数据
    selectStudent = [dataBaseHandle selectOneStudentByNumber:1000];
    selectStudent2 = [dataBaseHandle selectOneStudentByNumber:1001];
    
    // 删除整张表
    [dataBaseHandle dropTable];
    
    // 查询所有数据
    allStudents = [dataBaseHandle selectAllKeyValues];
}
 
 
 
 
- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}
 
 
@end
```

[第四十二篇：IOS 的 sqlite3 一些基本使用](https://blog.csdn.net/u010372095/article/details/73613747)

[DataBaseDome](https://github.com/793116483/DataBaseDome)