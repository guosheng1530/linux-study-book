# MySQL自动故障恢复-CSR

## 事务日志

- redo log 重做

  - 在事务ACID过程中，实现的是“D”持久化的作用。
  - 文件：ib_logfile0 和 ib_logfile1

  ![image-20211011163414563](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211011163416690-1327147822.png)

- undo log 不做

  - 在事务ACID过程中，实现的是“A”原子性的作用。当然CI的特性也和undo有关
  - 文件：ibdata1

  ![image-20211011163454506](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211011163456596-1655154442.png)

**在MySQL中有个特性：**WAL（Write Ahead Log）日志优先写

## MySQL如何CSR自动故障恢复

![image-20211011163557396](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211011163559886-212544369.png)

## InnoDB 锁粒度

**MyiSam ：** 表级锁

**InnoDB ：** 行级锁

![image-20211011162511570](https://img2020.cnblogs.com/blog/2409633/202110/2409633-20211011162515293-324416386.png)

**最终数据结果:**

- 没有主键索引 结果 A=2

  update py A=2 where A=1; 
  update py A=3 where A=1;

- 有主键索引 结果 A=3

  update py A=2 where id=1;

  update py A=3 where id=1;

  | id   (主键索引) | A    |
  | --------------- | ---- |
  | 1               | 1    |

## InnoDB 锁分类

- **排它锁 ：** 第一个事务在修改数据时，其它事务无法进行修改

- **共享锁：** 在事务修改数据期间，其它事务是可以查询的

- **乐观锁：** 谁先提交，是谁的

- **悲观锁：** 事务执行期间，其它事务无法看该事务的数据

  

- **延申：** 多版本并发控制（MVCC）由三个锁构成

  - 排他
  - 共享
  - 乐观

