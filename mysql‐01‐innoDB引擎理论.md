命令：
```mysql
show engines ;
show variables like 'xxxx'\G
SHOW engine innodb status \G
select * from innodb_buffer_pool_stats
```

```mysql
show variables like 'innodb_buffer_pool_size'
show variables like 'innodb_purge_threads'
show variables like 'innodb_read_threads'
show variables like 'log_threads'
show variables like 'innodb_buffer_pool_instances'
show variables like 'innodb_old_blocks_pct'
show variables like 'innodb_old_blocks_time'
show variables like 'innodb_log_buffer_size'  // undo log buffer
show variables like 'innodb_lru_scan_depth'   // lru页数
show variables like 'innodb_max_dirty_pages_pct' //缓存池中脏页占%
show variables like 'innodb_lru_scan_depth'   // innoDB处理io吞吐量；
show variables like 'buf_get_modified_ratio_pct' //脏页比例
show variables like 'innodb_fast_shutdown' // 
show variables like 'innodb_force_recovery' // 故障恢复
show variables like 'log_error' // 错误日志
show variables like 'long_query_time' // 慢查询日志时间
show variables like 'log_queries_not_using_indexes' // 未使用索引的sql慢查询日志
show variables like 'log_throtle_not_using_indexes' // 未使用索引的sql慢查询日志
mysqldumpslow [-s al -n 10] xxx.log  // 分析慢查询sql日志,查询超过10s的日志
show global status like '%dblwr%'; // double wirte 状态
show variables like 'innodb_flush_log_at_trx_commit'  // redo刷盘机制
show variables like '%partition%'\G //是否启用分区功能

show create table mysql.slow_log\G;
show engine innodb mutex;

select * from information_schema.INNODB_LOCKS\G;
select * from information_schema.INNODB_LOCK_WAITS\G;
```

TPC/IP
insert buffer


innoDB框架：
- 多线程模型：master thread , back thread
- pageCleanThread;io thread ,purge threads
- 缓冲池(innodb_buffer_pool)中数据页类型：多个缓冲池实例（innodb_buffer_pool_instances）
    - 索引页
    - 数据页: LRU List ，Free List ,Flush List
    - undo页
    - 插入缓冲页(insert buffer)
    - 自适应哈希索引
    - 锁信息
    - 数据字典信息
- 数据页：LRU List ，Free List ,Flush List
    - midpoint insertion strategy:这个策略的目的是为了避免全表扫描或预读机制导致的缓存页的淘汰问题2。
    - midpoint 位于LRU列表长度的5/8处 ;
    - 热数据为new区，冷数据为old区；从old区移动到new区称为page made young;
    - midpoint insertion strategy的原理是将LRU链表分成两部分，一部分用来存放热数据，也就是经常被访问的数据，另一部分用来存放冷数据，也就是刚从磁盘读进来的数据。当从磁盘读取数据页后，会先将数据页存放到LRU链表冷数据区的头部，如果这些缓存页在一定时间内（innodb_old_blocks_time）被访问，那么就将缓存页移动到热数据区的头部；如果是一定时间内没有被访问，则不会移动，缓存页仍然处于冷数据区中；定期把冷数据移出lru;
    - buffer pool hit rate
    - 压缩页功能：页大小分类：16k与非16k两种压缩方式不同；非16k是通过unzip_LRU管理；
    - Flush List:用于将页flush到磁盘中；
    - LRU list :作用是管理缓冲池中页的可用性；
- dirty page脏页：在buffer中被修改且还没有flush到磁盘中的页，此时缓存与disk中数据不一致；
- undo log页：
    -作用：事务回滚操作；保证事务的一致性；并发控制(mvcc + 一致性读视图)；
    - undlo log flash策略： masterThread 每秒都flush；每个事务commit时会flush;undo log的buffer达到1/2时会flush;


- write ahead log策略：先写重做日志再修改；
    - 事务数据库普遍采用的一种策略；
    - 作用：故障恢复防止数据丢失；
    - 实现原理：insert buffer机制 + checkpoint机制 + LSN(log seq Num)机制；
    - 循环使用

- CheckPoint机制：两类
    - 1：Sharp Checkpoint：数据库关闭刷新所有脏页；默认策略；
        - innodb_fast_shutdown=1;
    - 2：Fuzzy Checkpoint：刷新部分脏页；
        -适用场景：
            - master thread checkpoint;
            - flush_lru_list checkpoint;
            - dirty page too much checkpoint;
            - async/sync flush checkpoint
    - 作用：
        - 缩短数据库恢复时间
        - 缓冲不够时将脏页flush到disk
        - undo log 不可用时，刷新脏页

- 即使某个事务未提交，innoDb也会每秒把undo log重做日志缓冲刷新到重做日志文件中；也是大事务执行时间短的原因之一；
- 合并插入缓冲 merge insert buffer
- innoDB先根据触发条件部分删除脏页， 再full purge删除脏页；
    - 标记删除undo log脏页
- 

innoDB的 性能靠insert buffer , 可靠性(恢复)靠double write;
innodb 的脏页是16k，而linux文件页是4k，一个脏页flush到磁盘需要调用4次flush；
innodb 数据库准备刷新脏页时，需要四次IO才能将16KB的数据页刷入磁盘；如果四次io中有中断丢失数据，当前的16k页数据就不完整；
磁盘上就是不完整的数据页，使用redo log也是无法进行恢复；
- Double write页是连续的，因此这个过程是顺序写的，开销并不是很大
- redo log中记录的是对页的物理修改操作，因此，redo log无法恢复数据页损坏的问题，恢复必须是数据页正常并且redo log正常；
- redo log 保证完整物理数据页的可靠性；
- double write 保存脏页（非完整物理数据页）的可靠性；
- redo重做日志中记录的是对页的物理操作，而不是页面的全量记录，部分页写入失败时，如果出现问题的是未修改过的数据，此时redo日志无能为力
- 默认的 redo log 大小是 48MB，可配置；
https://zhuanlan.zhihu.com/p/272720373


# double write
正常的情况下，MySQL写数据页时，会写两遍到磁盘上，第一遍是写到doublewrite buffer，第二遍是写到真正的数据文件中，这便是「Doublewrite」的由来

innodb_fast_shutdown
innodb_force_recovery

innoDB中的日志文件
- 错误日志文件
- binglog 二进制文件
- redo log 重做文件
- undo log
- slow log 慢查询日志
- query log 查询日志文件

innoDB中的文件：日志文件，socket文件，pid文件，表结构文件，参数文件，存储文件（索引文件+数据文件）

# 慢查询
msyql慢查询日志默认表: slow_log
show create table mysql.slow_log\G;

page（页）的结构
- File heder
- page header
- records ，数据记录rows，rows间是链表结构；
- file trailer
- 每个页中有两个虚拟的行记录；

page diretory（页目录）
- 存放记录在页中的相对位置，不是偏移量；
- 稀疏目录；
-

二级索引是稀疏索引。
二级索引

# 索引
- https://blog.csdn.net/weixin_52834606/article/details/128893647
b+树索引
索引的数据页之间是双向链表，索引的数据页内的行记录是单向链接；
行记录类型recordType分为：0，1，2，3；
- 0 表示数据行
- 1 表示页目录
- 2 表示数据页中键的最小行标记
- 3 表示数据页中键的最大行标记


# mysql5.5以前 索引的添加与删除，mysql操作步骤：【已废弃】
1.新建临时表（alter table）
2.原表数据同步到临时表
3.删除原表
4.修改临时表名
缺点：
-需要很长的时间
-若有大量事务需要访问正在被修改的表，这意味着数据库服务不可用
# 快速索引创建Fast index create


# 小结1
- insert buffer、double write机制、buffer pool、索引下推、MRR多范围读取均是为了减少IO,提高性能；

# 在线数据定义 online DDL
- 辅助索引创建的同时支持事务操作（insert,update,delete）
- 原理：执行创建与删除操作时，将ddl操作日志写入缓存中(innodb_online_alter_log_max_size)，待索引创建完成后再重做日志数据到数据表中，以此达到数据一致性；
- 语法：
```
alter table xx  
add index xxx(`xxxx`)
algorithm = {default | inplace |copy}
lock ={default | none |shared | exclusive}
```
- algorithm 指定创建与删除索引的算法; 默认使用inplace
- lock 创建删除索引时对表添加的锁类型；其中default会根据事务最大并发判断ddl的模式：顺序为none> S > X

# DDL发展历程：
1.copy table
  MySQL最早的DDL操作方式，DDL通过Copy Table方式实现：
 - 新建temp table
 - 锁住原表，原表可读不可写
 - copy原表的数据到tempbiao
 - 删除原表，rename temp表
2.inplace
 - 在原表上直接进行ddl，锁表进行
 - 缺点：并发度低
3.online
- ddl过程不长期锁表，并发读写
- 1.inplace online ddl
- 2.copy table online ddl

# 选择度 cardinality
选择度越大，表示索引区分度越大，越好；
# 索引
- select count(1) 走辅助索引，减少io数据量
- 覆盖索引，不会进行回表
- 联合索引，使用最左匹配规则进行匹配，从左向右直到遇到范围等无法匹配时停止匹配；如 key(a,b,c) 会使用匹配规则 key（a）,key(a,b),key(a,b,c)

# 索引下推 （ICP - index condition pushdown)
使用场景：联合索引查询时where条件中有索引列与非索引列；
原理：使用联合索引查询时，通过索引初步定位到符合条件的记录行，再将where过滤条件下推到存储引擎innodb中，在innodb中过滤非索引列条件，过滤后符合则回表查询，不符合跳过；
作用：减少回表次数及查询数据量，提高查询效率；

# MRR（全称为Multi-Range Read Optimization）多范围读取优化 技术
- 适用于联合索引查询时，将数据的读取顺序由随机变为顺序的方法，从而提高查询效率。
- 使用场景：使用联合索引查询，查询条件中包含索引列和非索引列。2-range ,ref ,eq_ref类型的查询；
- 原理是： 在使用复合索引定位到符合条件的记录时，先将主键值放入一个缓冲区中，然后对缓冲区中的主键值进行排序，最后按照排序后的顺序回表获取完整的数据记录。这样做可以减少随机I/O，提高磁盘的预读效率，节省网络带宽和内存空间

-索引下推与MRR优化均使用于联合索引；

# 索引提示，强制使用索引
SELECT ... FROM table_name USE|FORCE|IGNORE INDEX (index_list) 


# mysql中的锁
- mysql中锁的分类: latch , lock

## latch-闩锁，轻量级锁，时间短，无死锁检测机制
-锁的对象：时间小并发少；
-latch模式：mutex(互斥量) 与 rwlock(读写锁)
-死锁机制：无检测处理，仅lock leveling加锁顺序保证无死锁
-锁存在位置：每个数据结构的对象中

## lock - 事务锁，重，有死锁检测机制
- lock模式：表、页、行、意向锁
- 释放时间：commit或rollback后；
-死锁机制：waits-for graph 锁等待有向图，time out超时机制进行死锁检测；
-锁存在位置：lock manager的hash表中

```
show engine innodb mutex;
show engine innodb status;
;

```
# 锁分类
- 行锁：
    - 共享锁 s
    - 排他锁 x
- 意向锁：IX,IS ;锁定对象分多个层次，意向锁意味着期望更细粒度加锁；
- 意向锁不影响全表扫描外的任何请求；
- 意向锁在多个事务并发访问数据库时起到了协调和指示的作用，有助于提高并发性能和减少锁冲突。
    如：某事务对一行加锁时，若此表已加锁了，此时再扫描行并判断是否可加锁时，耗时，直接查询表意向锁IX可知表已上锁不用再扫行；
- 锁超时处理：innodb_lock_wait_timeout ；默认情况下innodb不会rollback锁超时的事务；
- innodb事务回滚原则：undo事务最小原则
``` 
locks rec but not gap 锁住的是一个索引 不是一个范围；
```

# 一致性非锁定读
- 本质：mvcc技术;
- 作用：提高读并发量
- 适合隔离级别：rc , rr
- 在rc读提交级别下：读取的版本是最新版本的一份快照数据；
- 在rr可重复读级别下，读取的版本是事务开始时的快照数据；

# 一致性锁定读
- select ... for update
# 自增长与锁
- auto-increment counter 
- 自增长锁 auto-inc locking
- 自增长锁释放节点：完成自增长sql语句后释放，而不是整个事件结束后才释放；
- 5.1后自增长锁
    - 可配置互斥量轻量级锁与auto-inc locking锁模型
    - 

# 行锁的三种算法：record lock , gap lock , next-key lock
- next lock = gap lock + record lock
- next lock，默认采用的是前开后闭区间，即next的previous-key locking；
- next lock锁降级场景：当查询的索引含有唯一属性时，如PK,innoDB会对next-key锁降级到record lock,锁住行的主键Pk,提高并发；本质是：range类查询不降级，point类查询会降级锁；
- 锁与事务紧密关联；
- 锁超时问题：innodb lock timeout
# 关闭gap lock方法：
1-隔离级别：RC
2-参数innodb_locks_unsafe_for_binlog = 1
上述配置中，除了外键约束与唯一性检查依然需要gap lock ，其余均record lock;


# mysql事务下常见问题
- 脏读
- 幻读 phantom problem
- 不可重复读 ； 
    - 使用next-key lock + mvcc 技术解决不可重复读问题，即next-key锁住，其它事务读取时发现有锁时，读取mvcc版本链中的最近版本的数据；

# 锁升级：细粒度变粗粒度锁，行锁-页锁-表锁-库锁
- mysql管理锁的维度：一个事务+一个数据页+位图；mysql根据每个事务访问的每个page对锁进行管理，采用位图数据结构；
    - 因此不管一个事务一个页中的一行或多行，锁的开锁是一样的；
- mysql不存在锁升级的问题：
- 其它数据库锁升级原因：锁太多会占用内存，同时性能下降
- 其它数据库锁升级场景1：一条sql在一个对象上持有的锁数据超过默认5000时会升级锁；
- 其它数据库锁升级场景2：锁资源占用内存超过激活内存的40%时就会发生锁升级；


# 事务
- mysql事务读时常见的问题：脏读，不可重复读，幻读；
--- 问题的解决：隔离级别 + 锁 + 事务管理策略；
- 事务特性：ACID 。即原子性、一致性、隔离性、持久性；
- 事务隔离性使用锁+mvcc实现
- 事务原子性一致性持久性使用 redo、undo、
--- 事务特性的实现：锁、mvcc 、redo、undo日志回滚、分布式事务
- 事务分类：扁平事务（保存点）,嵌套事务，链式事务，分布式事务（分布式环境下运行的扁平事务）；
- redo与undo均与恢复有关
    - redo log 恢复崩溃时事物修改的数据，顺序读写
    redo记录了在磁盘上对应数据页的物理修改，比如在哪个位置上写入了什么数据；如spaceId,pageId等
    - redo 写入磁盘时调用fsync机制：`innodb_flush_log_at_trx_commit=1/0/2`;
    - undo log 恢复事务回滚到上一个数据版本，mvcc多版本并发控制；随机读写
    undo记录了记录了逻辑修改如：UPDATE demo_table SET value = 'New value' WHERE id = 1;
    - redo log 和 undo log 并不保存全量数据
- Redo Log：它只保存事务对数据页所做的物理修改，而不是保存整个数据页的内容。因此，redo log 的大小通常会受到物理修改的影响，而不是受到整个数据页大小的影响。

- Undo Log：它也不保存全量数据，而是保存了事务对数据的逻辑操作，通常是旧值、修改操作或者删除操作的逆操作。因此，undo log 的大小通常受到事务的影响，而不是受到整个数据表大小的影响。

# binlog 二进制日志
- 二进制日志
- 作用：point-in-time的恢复与主从复制；
- MySQL的"point in time"是指可以将数据库恢复到某个具体的时间点，以便恢复数据库中特定时间的数据状态

# Redo Log 和 Binlog 区别
- 都使用缓存，但它们的缓存和写入磁盘文件的时间节点有所不同。
- 刷盘节点不同：redo事务commit前不断多频flush，binlog在事务提交后一次性flush；
- 作用不同：redo是库崩后恢复数据使用确保事务的持久性，binlog用于数据备份、恢复和复制；
- 内容不同：redo存的物理修改操作，包括页的更改；undo存的是多条update sql语句；
- 内容大小不同：redo保存一条记录最终结果物理操作，binlog保存一条记录每次增改删逻辑操作流水；
- 顺序性：都是顺序读写操作。因为都是追加写入的方式
- 最小存储大小:redo是512字节，与磁盘扇区大小一样，都redo写入可以保证原子性，不需要double write技术；
redo log的写入是 sector size对齐, 那么redo log保证已经写入的redo log data 是原子更新的【待定】
- 执行模块不同：redo存在innoDB中，支持事务；binlog存在 mysqlserver中；
- 最小存储单位不同：Binlog 的最小存储单位是事件（Event）; Redo Log 的最小存储单位是块（Block）;
- undo是innodb引擎层生成的日志，保证事务的原子性，用于事务rollback与mvcc；
- redo是innodb引擎层生成的日志，保证事务的持久性，用于故障恢复；
- binlog是server层生成的日志，用于备份与复制；
- binlog格式: statement ,row ,mixed
redo log 其实记录的是此次事务「完成后」的数据状态，记录的是更新之后的值
redo log是以一种环形（circular）的方式组织的，但它并不是一个链表结构。
当最后一个文件写满后，再次写入会回绕到第一个文件，并覆盖旧的日志记录。这种结构确保了日志空间的高效利用，并允许系统在有限的磁盘空间下持续运作
# Redo log文件的环形结构特点：
- 固定大小
- 循环写入
- 顺序写入



# block块与磁盘原子写入单位
而通用磁盘的原子写的单位是 sector size, 一般是512Bytes, 即 文件系统与硬件磁盘的原子写入的保证是 sector size 的数据（当然有对齐的要求）
mysql的数据页默认是16k，可设置最小是4KB；linux系统文件系统最小4k；
Redo Log 的块大小通常与磁盘的最小写入单位（通常是一个扇区大小，512字节）相匹配；redo log的写入是 sector size对齐；

show global status like '%dblwr%';
SHOW VARIABLES LIKE 'innodb_page_size';

https://cloud.tencent.com/developer/article/2376836?areaId=106001


redo log组成
- log block body
- log block header
- log block tailer
redo log group
- 由多个redo log组成

# 日志文件写入磁盘时流程
- write方法，将redo log buffer中的日志从mysql server内存中写入操作系统的page cache中；page cache保存在`/proc/self/fd/3`;
- fsync方法，将log日志从page cache刷到磁盘中的file中；

# DEMO: 用java实现把 "abcde12345"字符只写入到page cache中，不刷到磁盘中,并比较page cache与磁盘内容
```java
// 用java实现把 "abcde12345"字符只写入到page cache中，不刷到磁盘中
public class PageCacheExample {
    public static void main(String[] args) {
        String data = "abcde12345";
        try (FileChannel channel = new FileOutputStream("example.txt").getChannel()) {
            ByteBuffer buffer = ByteBuffer.wrap(data.getBytes());
            channel.write(buffer); // 将数据写入到 page cache 中
            channel.force(false); // false不立即刷新到磁盘,channel.force(true); // 刷到磁盘
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
比较page cache中的日志与/example.txt文件中的日志内容
```shell
// 1-在命令行中执行 sync 命令，将 page cache 中的数据刷新到磁盘。
sync

// 2-使用 cmp 命令来比较 page cache 中的文件和磁盘中的文件，从而判断数据是否已经写入到磁盘。
// /proc/self/fd/3: 这是第二个文件的路径，它是 Linux 下的一个特殊文件，表示当前进程的文件描述符 3 所指向的文件。在这种情况下，它表示打开的文件。
cmp -l example.txt /proc/self/fd/3
```

# LSN:
- 重做日志累积写入问题
- checkpoint位置
- 页的版本

# undo log
- undo log segment写入过程中同样需要写入到redo log日志中以便恢复；
- 事务提交后：undo log并不会立即删除，而是由purge线程判断是否有其它事务在使用undolog中的mvcc版本链中的数据；
没有使用时，会由purge线程回收；

# undo log格式：
- insert undo log类型，undo_rec_type=TRX_UNO_DEL_MARK_REC
- update undo log类型,undo_rec_type=TRX_UNDO_UPD_EXIST_REC;

# 查询undo信息
```sql
DESC INNODB_TRX_ROLLBACK_SEGMENT；
select segment_id,space,page_no from innodb_trx_rollback_segment;
select * from information_schema.INNODB_TRX_UNDO\G
```

## undo update与delete步骤
- delete操作并不是直接删除，而是标记行记录为删除标识，待purge线程统一清理；
- update操作：先标记原主键记录为已删除，再插入一条新记录；最终由purge真正执行删除；
- purge最终完成delet与update操作，因为innoDB支持mvcc，可能存在其它事务引用版本链；

# mysql事务-5.6以前的事务实现
- 在开启binlog时，innoDB使用两阶段事务，并且使用prepare_commit_mutex锁，从而保证事务与binlog的一致性,
- 通过prepare_commit_mutex锁保证innoDB层事务提交与server层二进制日志写入的顺序性；
- 两阶段事务：prepare ,commit
# mysql事务-5.6后的事务实现
- 增加了Binary Log Group Commit，提高性能

# 多事务下redo log 与biglog事务的不一致性
多个事务情况下，同一事务redolog及它对应的事务的binlog不一致；
由于binlog写入的顺序和redo log提交结束的顺序不一致，导致binlog和redo log所记录的事务提交结束的顺序不一样，最终导致的结果就是主从数据不一致。在两阶段提交的流程基础上，还需要加一个锁来保证提交的原子性及顺序一致性；但用锁性能低，所以又有了LGC（Binary Log Group Commit）。目的：引入队列机制保证InnoDB commit顺序与binlog落盘顺序一致；

binlog和redo是由不同的子系统产生的，两个子系统怎么协调，以保证binlog和redo的数据一致性呢？在分布式系统中，MySQL通过分布式事务(innodb_support_xa=1，8.0默认使用)来解决两者的一致性问题，在事务提交时，redo先写prepare 日志，并做刷盘，然后写binlog，并刷盘，写成功后，再进行写redo commit日志。

所有mysql server中的缓存或日志刷到磁盘时，都会先写入到操作系统的page cache上，再fsync刷到磁盘；

# mysql XA事务解决方案；prepare/commit
第一阶段（prepare阶段）
- 有prepare_commit_mutex，并且write/fsync redo log到磁盘，设置为prepared状态，完成后就释放prepare_commit_mutex，binlog不作任何操作

第二个阶段（commit阶段），每一步单独线程处理；
1-Flush Stage（写入binlog缓存）
① 持有Lock_log mutex [leader持有，follower等待]
② 获取队列中的一组binlog(队列中的所有事务)
③ 写入binlog缓存
2-Sync Stage（将binlog落盘）
①释放Lock_log mutex，持有Lock_sync mutex[leader持有，follower等待]
②将一组binlog落盘（fsync动作，最耗时，假设sync_binlog为1）。
3-Commit Stage（InnoDB commit，清楚undo信息）
①释放Lock_sync mutex，持有Lock_commit mutex[leader持有，follower等待]
② 遍历队列中的事务，逐一进行InnoDB commit
③ 释放Lock_commit mutex

https://cloud.tencent.com/developer/article/1631999?from=15425

# 幂等数学表达式
f(f(x)）= f(x);


show variables like 'datadir'
show variables like 'innodb_undo%'


















