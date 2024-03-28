⼀张表只允许存在⼀个聚簇索引

Page Cache,磁盘页高速缓存，是Linux内核使用的主要磁盘高速缓存

mysql使用join查询时，为什么要小表驱动大表，即小表放在join左边？
减少内部循环次数： 当 MySQL 执行 JOIN 查询时，如果小表在 JOIN 条件的左边，那么对于每个小表的记录，数据库只需要在大表中查找匹配的记录一次。如果小表在右边，数据库需要针对大表中的每条记录去小表中查找匹配的记录，这会导致更多的循环和比较
减少内存使用： 在使用 Nested Loop Join 算法时（MySQL 默认的 JOIN 算法之一），小表作为外表，其结果集会首先被加载到内存中。如果小表较小，那么占用的内存也会较少


# MySQL每行记录隐藏的三个字段：（不是两个）
DB_TRX_ID：事务 ID
DB_ROLL_PTR：回滚指针，用于在 InnoDB 存储引擎中记录数据行的回滚信息。
DB_ROW_ID：行 ID，用于 InnoDB 存储引擎内部的行定位，特别是当表中没有主键或 AUTO_INCREMENT 列时

```
show engine innodb mutex
```
mysql锁分类：
Lock锁（事务时使用，重量级）和latch (轻量级锁)
锁定的时间短，在InonoDB中又可分为mutex（互斥量）和rwlock（读写锁）
Lock锁： Lock通常与事务相关联，由MySQL的锁定管理器管理，支持事务的ACID特性
Latch：闩锁通常是无条件的，且短时间持有，不需要事务上下文。包括页面闩锁（Page Latches）、表空间闩锁（Tablespace Latches）等,用于引擎的内部操作。
共享锁
排他锁：排他锁XLock,共享锁ILock,可以是表锁也可以是行锁。
意向锁(IS ,IX)：是表锁。当事务对一个行记录施加共享锁（S锁）或排他锁（X锁）时，InnoDB会自动在包含该行的表上施加相应的意向锁（IS或IX）。
行锁：行记录锁、gap锁 、next-key锁、可重复读
插⼊意向锁其实也是⼀种 gap 锁
一致性非锁写读（Mvcc），一致性锁定读（for update 或 lock in share mode）

# Mvcc
READ COMMITTED —— 每次读取数据前都生成一个ReadView
REPEATABLE READ —— 在第一次读取数据时生成一个ReadView
READ COMMITTED和REPEATABLE READ隔离级别之间的不同之处就是生成ReadView的时机不同
READ COMMITTED：活跃事务修改数据commit后，当前事务可见
REPEATABLE READ：活跃事务修改数据commit后，当前事务不可见

MVCC版本链中保存的是当前事务要修改的行记录，当前事务不修改的不会保存。
purge线程会删除MVCC链表中没有的