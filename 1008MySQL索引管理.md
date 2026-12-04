# MySQL索引管理

## 索引介绍

![image-20211010205239178](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010205241866-2029529121.png)

索引就好比，一本书的目录 

**主要作用**：能够快速的查找到想要查询的数据

## 索引类型

1） Btree索引

- B-tree（Btree）
- B+tree
- B*tree

2）Hash索引：不支持范围查询

3）fulltext索引

4）Rtree索引

### B-tree

![image-20211010214308010](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010214312117-1050353914.png)

从上往下依次分为：

- 根节点
- 枝节点
- 叶子节点

BTREE算法存储数据：

- 磁盘块：产生IO
- 指针：指向下一个节点
- 列值：真实数据

```bash
select * from 表 where id=28; # B-Tree 算法中产生3次IO
```

### B+tree

```bash
# B+tree特性
1.优化存储
2.增加了相邻叶子节点的指针
3.优化了范围查询
```

![image-20211010214430889](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010214434482-1589090009.png)

```bash
select * from 表 where id=63;

1. 磁盘空间进行了优化
2. B+Tree 算法中产生3次IO

select * from 表 where id < 63 and id > 10;
## B-tree 算法 15次IO
## B+tree 算法 7次IO （MySQL默认索引算法）Btree
1. 磁盘空间进行了优化
2. 添加了相邻叶子节点的指针
3. 优化了，范围查询

```

![image-20211010214535009](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211010214538280-556583392.png)

## 索引跟字段的对应关系

1.索引是创建在字段上的 

2.如果想要查询走索引，需要加where条件 

3.并不是所有where条件，都走索引 

一个字段 创建 一个索引 
多个字段 创建 一个索引（联合索引） 
一个字段创建多个索引（不建议）

## 索引的分类

- 主键索引（primary key）
- 唯一键索引（unique key）
- 普通索引
  - 联合索引
  - 前缀索引

## 创建普通索引

```bash
## 查询索引
show index from 表名;
show create table 表名;
desc 表名;

mysql> desc zls1.student;
mysql> show create table zls1.student;

## 增 创建索引 add index
alter table 表名 动作 值;
alter table 表名 add index 索引名(字段名);
alter table 表名 add index 索引名(字段名1,字段名2);
alter table 表名 add index 索引名(字段名(数字));
alter table 表名 add index 索引名(字段名1(数字),字段名2(数字));

mysql> show tables from zls1;
+----------------+
| Tables_in_zls1 |
+----------------+
| stu3    		|
+----------------+

mysql> desc zls1.stu3;
+--------+---------------------+------+-----+
| Field  | Type                | Null | Key |
+--------+---------------------+------+-----+
| id  	 | int(11)             | NO   | PRI |
| name   | varchar(30)         | NO   |     |
| age    | tinyint(3) unsigned | NO   |     |
| gender | enum('0','1')       | NO   |     |
| bir    | datetime            | NO   |     |
| phone  | char(11)            | NO   |     |
| addr   | varchar(100)        | NO   |     |
| status | enum('0','1')       | YES  |     |
+--------+---------------------+------+-----+

## 创建普通索引
mysql> alter table zls1.stu3 add index idx_name(name);

mysql> desc zls1.stu;
+--------+---------------+------+-----+---------+-------+
| Field  | Type          | Null | Key | Default | Extra |
+--------+---------------+------+-----+---------+-------+
| id     | int(11)       | YES  |     | NULL    |       |
| name   | varchar(30)   | YES  |     | NULL    |       |
| age    | tinyint(4)    | YES  |     | NULL    |       |
| gender | enum('0','1') | YES  |     | NULL    |       |
| bir    | datetime      | YES  |     | NULL    |       |
| phone  | char(11)      | YES  |     | NULL    |       |
| addr   | varchar(100)  | YES  |     | NULL    |       |
+--------+---------------+------+-----+---------+-------+

## 创建主键索引（在建表过程中添加）
mysql> alter table zls1.student add primary key(stuno);
mysql> alter table zls1.student modify stuno int primary key auto_increment;

## 创建唯一索引
mysql> alter table zls1.student add unique key uni_score(score);

mysql> desc zls1.student;
+---------+--------+------+-----+---------+-------+
| Field   | Type   | Null | Key | Default | Extra |
+---------+--------+------+-----+---------+-------+
| stuno   | int(5) | NO   | PRI | NULL    |       |
| classno | int(3) | YES  | MUL | NULL    |       |
| score   | int(3) | YES  | UNI | NULL    |       |
+---------+--------+------+-----+---------+-------+

## 删除索引 drop index
mysql> alter table zls1.student drop index uni_score;

### 想要创建唯一索引，要先判断，该列是否能创建唯一索引
mysql> select * from zls1.stu3;
+----+------+-----+--------+---------------------+-----------+-------+--------+
| id | name | age | gender | bir                 | phone     | addr  | status |
+----+------+-----+--------+---------------------+-----------+-------+--------+
| 1  | zls  | 18  | 1      | 2021-09-30 08:47:56 | 130000000 | aaa   | 1      |
| 2  | cls  | 20  | 0      | 2021-10-08 10:46:18 | 123       | tokyo | 1      |
| 3  | cls  | 20  | 0      | 2021-10-08 10:46:28 | 123       | tokyo | 1      |
+----+------+-----+--------+---------------------+-----------+-------+--------+
3 rows in set (0.00 sec)

mysql> alter table zls1.stu3 add unique key uni_name(name);
ERROR 1062 (23000): Duplicate entry 'cls' for key 'uni_name'

## 查看该字段，总数据
mysql> select count(name) from zls1.stu3;
+-------------+
| count(name) |
+-------------+
| 3 		 |
+-------------+
1 row in set (0.00 sec)
mysql> select distinct(name) from zls1.stu3;
+------+
| name |
+------+
| zls  |
| cls  |
+------+
2 rows in set (0.00 sec)
mysql> select count(distinct(name)) from zls1.stu3;
+-----------------------+
| count(distinct(name)) |
+-----------------------+
| 2                     |
+-----------------------+
```

## 前缀索引

```bash
## 创建前缀索引
mysql> alter table zls1.stu3 add index idx_name(name(3));

一般给，列值较长的创建前缀索引
排序的时候，按照指定前缀数来排序
```

## 联合索引

```bash
联合普通索引
联合主键索引

mysql> alter table zls1.stu3 add index idx_age_gender(gender,age);
按照用户喜好来创建索引，查询次数越多，就放在前面

a.性别
b.年龄
c.身材
d.有钱

alter table zls1.stu3 add index idx_age_gender(a,d,c,b);

select * from 表 where a b

a,ab,ac,abc,abcd,acb 可以走索引或部分走索引
b bc bcd cd c d ba ... 不走索引

原则：把最常用来做为条件查询的列放在最前面
```

## explain desc

```bash
explain SQL语句;
desc SQL语句;
mysql> select * from zls1.stu3;
+----+------+-----+--------+---------------------+-----------+-------+--------+
| id | name | age | gender | bir | phone | addr | status |
+----+------+-----+--------+---------------------+-----------+-------+--------+
| 1 | zls | 18 | 1 | 2021-09-30 08:47:56 | 130000000 | aaa | 1 |
| 2 | cls | 20 | 0 | 2021-10-08 10:46:18 | 123 | tokyo | 1 |
| 3 | cls | 20 | 0 | 2021-10-08 10:46:28 | 123 | tokyo | 1 |
+----+------+-----+--------+---------------------+-----------+-------+--------+
3 rows in set (0.00 sec)

mysql> explain select * from zls1.stu3;
+----+-------------+-------+------------+------+---------------+------+---------+-----
-+------+----------+-------+
| id | select_type | table | partitions | type | possible_keys | key | key_len | ref
| rows | filtered | Extra |
+----+-------------+-------+------------+------+---------------+------+---------+-----
-+------+----------+-------+
| 1 | SIMPLE | stu3 | NULL | ALL | NULL | NULL | NULL | NULL
| 3 | 100.00 | NULL |
+----+-------------+-------+------------+------+---------------+------+---------+-----
-+------+----------+-------+
```

## 查询数据的方式

- 全表扫描
  - type ： ALL
  - 1.查询所有数据 select * from 表;
  - 2.不走索引
    - 没有索引
    - **语句问题**
    - 索引坏了

- 索引扫描

  - index （全索引扫描）只有在查询列是主键，并且查出所有数据的时候

    ```bash
    mysql> desc select id from world.city;
    ```

  - range （范围索引扫描，一般认为，SQL执行的type是range）

    ```bash
    mysql> desc select * from world.city where id>3000;
    ```

  - ref:用非唯一索引扫描或者唯一索引的前缀扫描，返回匹配某个单独值的记录行。

    ```bash
    mysql> desc select * from world.city where countrycode='USA' or countrycode='CHN';
    mysql> desc select * from world.city where countrycode in ('CHN','USA');
    type : range
    mysql> desc select * from world.city where countrycode='CHN' union all select *
    from world.city where countrycode='USA';
    type : ref
    ```

  - eq_ref：类似ref，区别就在使用的索引是唯一索引，对于每个索引键值，表中只有一条记录匹配，简单来 说，就是多表连接中使用primary key或者 unique key作为关联条件A

    ```bash
    join on
    ```

  - const、system：使用主键索引查询的时候

  - null

## 建立索引的原则

1.尽量使用唯一键索引（列值不重复） 

```bash
条件：列值不能重复
select count(添加索引的字段名) from 表名; # 总数据量
select distinct(添加索引的字段名) from 表名;
select count(distinct(添加索引的字段名)) from 表名; # 去重后的数据量
```

2.联合索引（按照用户喜好） 
3.普通索引（用户经常查询的列，一定要做索引） 
4.尽量使用前缀来索引 
5.限制索引的数量 
6.删除，使用较少或者不用的索引

### 优化SQL语句-走索引

**面试题：**现在有一条SQL语句是，慢查询（慢SQl），如何优化？

```bash
## 1.首先
explain 先看级别 ALL

## 2.是不是全表扫描（有没有这个需求）
没有需求

## 3.查看是否该字段创建了索引
show index from
desc 表名
show create table

## 4.看SQL语句，没有走索引的原因

### 1）结果集 超过25%
mysql> desc select * from world.city where population >1;
查询的结果，超过表数据的25%，则不走索引
优化方案：使用limit（翻页功能）
mysql> desc select * from world.city where population >1 limit 10,10;

### 2）不要在索引列上做计算
mysql> desc select * from world.city where id-1=8;
优化方案：杀了写这条SQL语句的程序员，祭天

### 3）隐式转换
在创建表的时候，使用varchar类型，那么查询的时候，请加上单引号
show create table test;
desc test;

### 4）<> ，not in 不走索引 跟结果集有关系
优化方案：
1.加上 limit
2.尽量减少 not in 和 <>的使用

### 5）模糊查询 like ，%在前面 不走索引
mysql> explain select * from world.city where countrycode like '%CH';
mysql> explain select * from world.city where countrycode like 'CH%';
结局方案：
1.百分号放后面
2.不使用MySQL，建议使用elasticsearch
### 6）联合索引
解决方案：按照创建索引的位置来进行查询

### 7）索引损坏，或者索引本身失效
解决方案：删除索引，重新创建

```

### 优化SQL语句-不走索引

```bash
1.select * 不接条件;
2.没有索引
3.结果集 大于25% 解决方案： limit
4.模糊查询 like %在前面 解决方案：1.%放后面 2.使用elasticsearch
5.隐式转换 建表的时候，数据类型和查询时候数据类型不一致
6.not in 和 <> 或 != 和结果集有关，limit
7.字段运算 id-1=9
8.联合索引，没有按照创建索引的顺序查询
9.索引损坏，删除重新创建
```

