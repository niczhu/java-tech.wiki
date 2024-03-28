
XA是规范，遵守X/OPEN协议与CP理论
-事务协调者TM
-事务参与者AP
-事务资源RM

CAP是理论性的，BASE理论更偏向工业化能落地
BASE理论：对大规模分布式系统的实践总结，
BASE理论是对CAP理论的延伸，核心思想是即使无法做到强一致性（StrongConsistency，CAP的一致性就是强一致性），
但应用可以采用适合的方式达到最终一致性（Eventual Consitency）。

2pc是严格按XA的实现，强一致事务；
 -协调者单节点,只有协调者有超时机制
 -参与者无超时处理
 -preCommite,doCommit/rollback

3pc是XA的实现
 -协调者有超时，参与者也有超时处理
 -canCommit ,preCommite ,doCommit/rollback
 # 3pc优点
 - 单节点TM。
 - 超时问题。3PC协调者（Coordinator）和参与者（Partcipant）都有超时机制，2pc只有协调者有超时机制
 - 减少阻塞问题。事务提交时会锁定资源，当TM挂掉会一直锁定资源，参与者有了超时机制会自动提交，减少阻塞。
 
AT(Auto Transaction)模式 ，Seata中，AT（Automatic Transaction）是一种分布式事务模式
- AT自动地完成事务的分支注册、提交和回滚操作，无需开发者手动编写额外的分布式事务处理逻辑
 - 无侵入的分布式事务
 - Seata框架会自动生成事务的二阶段提交和回滚操作。
 - 在 AT 模式下，用户只需关注自己的“业务 SQL”，用户的 “业务 SQL” 作为一阶段，
	 Seata 框架会自动生成事务的二阶段提交和回滚操作。
 - 在一阶段，Seata 会拦截“业务 SQL”，首先解析 SQL 语义，找到“业务 SQL”要更新的业务数据，
	 在业务数据被更新前，将其保存成“before image”，然后执行“业务 SQL”更新业务数据，
	 在业务数据更新之后，再将其保存成“after image”，最后生成行锁。
	 以上操作全部在一个数据库事务内完成，这样保证了一阶段操作的原子性
 - 二阶段如果是提交的话，因为“业务 SQL”在一阶段已经提交至数据库， 
	 所以 Seata 框架只需将一阶段保存的快照数据和行锁删掉，完成数据清理即可
 - AT模式存在的不足就是 当操作的数据 是共享型数据，会存在脏写
 

刚性事务：xa, X/Open DTP
柔性事务：补偿型和通知型 ，tcc ,saga

TCC(Try、Confirm、Cancel)模式
 - TCC 模式，是指支持把 自定义 的分支事务纳入到全局事务的管理中
 - TCC方案其实是两阶段提交的一种改进。分成了Try、Confirm、Cancel三个操作
 - SEATA的TCC模式就是手工的AT模式
 - SEATA的TCC模式就是手工的AT模式，它允许你自定义两阶段的处理逻辑而不依赖AT模式的undo_log
 - TCC 模式无 AT 模式的全局行锁
 
Saga模式
 是SEATA提供的长事务解决方案，在Saga模式中，业务流程中每个参与者都提交本地事务，
 当出现某一个参与者失败则补偿前面已经成功的参与者，一阶段正向服务和二阶段补偿服务都由业务开发实现
 Saga是一个长活事务可被分解成可以交错运行的子事务集合。其中每个子事务都是一个保持数据库一致性的真实事务。
 

 XA是资源层面的分布式事务，强一致性，在两阶段提交的整个过程中，一直会持有资源的锁。 
 TCC是业务层面的分布式事务，最终一致性，不会一直持有资源的锁。

 锁与分布式事务区别：
 锁是对一个共享资源进行锁定
 事务是对一个业务流程或操作单元进行管理


ACID里的一致性指的是事务执行前后，数据库完整性，而CAP的一致性，指的是分布式节点的数据的一致性

XA的主要限制
必须要拿到所有数据源，而且数据源还要支持XA协议。目前MySQL中只有InnoDB存储引擎支持XA协议。
性能比较差，要把所有涉及到的数据都要锁定，是强一致性的，会产生长事务。

 # X/Open DTP(Distributed Transaction Process)模型里面，有三个角色：
 ​- AP: Application，应用程序
 ​- TM: Transaction Manager，事务管理器。接收AP的事务请求，对全局事务进行管理
​ - RM：Resource Manager，资源管理器。一般是数据库，也可以是其他的资源管理器，如消息队列(如JMS数据源)，文件系统等。

https://baijiahao.baidu.com/s?id=1712163514749816361&wfr=spider&for=pc
https://www.cnblogs.com/crazymakercircle/p/14375424.html