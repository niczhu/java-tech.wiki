# redisson分布锁源码
- 分布式非公平可重入锁
- 分布式公平锁

## 分布式可重入锁的lock方法底层原理
- 原理： lua + hash结构 +  while(true)竞争锁 + redis订阅通知唤醒锁 + watchDog处理超时或续约

```java
private void lock(long leaseTime, TimeUnit unit, boolean interruptibly) throws InterruptedException {
        // 当前加锁的线程Id
        long threadId = Thread.currentThread().getId();

        // 尝试获取锁,并返回已经存在锁的过期时间，如果为null，则说明自己加锁成功
        Long ttl = tryAcquire(-1, leaseTime, unit, threadId);

        // lock acquired
        // 说明加锁成功
        if (ttl == null) {
            return;
        }

        // 未抢到锁，Redis订阅事件，，在释放锁的时候，lua脚本中会进行发布事件
        RFuture<RedissonLockEntry> future = subscribe(threadId);

        if (interruptibly) {
            commandExecutor.syncSubscriptionInterrupted(future);
        } else {
            commandExecutor.syncSubscription(future);
        }
        // 如果没获取到锁，则进入循环获取；
        // 非公平锁竞争开始
        try {
            while (true) {
                // 再获取一次
                ttl = tryAcquire(-1, leaseTime, unit, threadId);
                // lock acquired
                if (ttl == null) {
                    break;
                }
                // waiting for message
                if (ttl >= 0) {
                    try {
                        // Semaphore.tryAcquire---指定时间内获取一个许可
                        // this.latch = new Semaphore(0);  所以，会阻塞
                        future.getNow().getLatch().tryAcquire(ttl, TimeUnit.MILLISECONDS);
                    } catch (InterruptedException e) {
                        if (interruptibly) {
                            throw e;
                        }
                        future.getNow().getLatch().tryAcquire(ttl, TimeUnit.MILLISECONDS);
                    }
                } else {
                    if (interruptibly) {
                        future.getNow().getLatch().acquire();
                    } else {
                        future.getNow().getLatch().acquireUninterruptibly();
                    }
                }
            }
        } finally {
            // 释放锁，此处也会释放 this.latch = new Semaphore(0)信号量，信号量从-1 变为0，可被其它线程竞争信号量
            // 尝试为一个实体取消订阅一个频道，过程中涉及到同步操作，使用异步信号量来保证线程安全。如果实体在释放后不再被任何线程持有，那么它将被从集合中移除，并执 
            // 行取消订阅的服务调用
            unsubscribe(future, threadId);
        }
    }

```

```java
// 源码，- org.redisson.RedissonLock#tryLockInnerAsync
   <T> RFuture<T> tryLockInnerAsync(long waitTime, long leaseTime, TimeUnit unit, long threadId, RedisStrictCommand<T> command) {
        return commandExecutor.syncedEval(getRawName(), LongCodec.INSTANCE, command,
                "if ((redis.call('exists', KEYS[1]) == 0) " +
                            "or (redis.call('hexists', KEYS[1], ARGV[2]) == 1)) then " +
                        "redis.call('hincrby', KEYS[1], ARGV[2], 1); " +       // 重入锁
                        "redis.call('pexpire', KEYS[1], ARGV[1]); " +
                        "return nil; " +
                    "end; " +
                    "return redis.call('pttl', KEYS[1]);",
                Collections.singletonList(getRawName()), unit.toMillis(leaseTime), getLockName(threadId));
    }
```
- KEYS[1] 为锁的key即RawName
- ARGV[2] 为锁的名称lockName ,生成规则= serviceManagerId+:+threadId

## lockName
```java
// lock的name生成规则 
 protected String getLockName(long threadId) {
        return getServiceManager().getId() + ":" + threadId;
 }
```
## unsubscribe释放锁，取消订阅
```java
// unsubscribe(future, threadId);源码解析
 public void unsubscribe(E entry, String entryName, String channelName) {
        // 创建一个ChannelName对象cn，使用提供的频道名称channelName。
        ChannelName cn = new ChannelName(channelName);

        调用某个服务service的getSemaphore方法，传入频道名称对象cn，获取对应的异步信号量semaphore。
        AsyncSemaphore semaphore = service.getSemaphore(cn);

        semaphore.acquire().thenAccept(c -> {
            if (entry.release() == 0) {      // 调用实体entry的release方法，并检查其返回值是否为0，如果是则表示该实体不再被任何线程持有。
                entries.remove(entryName);   // 如果entry实体不再被持有，则从某个集合entries中移除该实体名称对应的实体。
                service.unsubscribeLocked(cn)   // 调用service的unsubscribeLocked方法，传入频道名称对象cn进行取消订阅操作，并在操作完成后执行一个回调。
                        .whenComplete((r, e) -> {
                            semaphore.release();     // 在回调中释放之前获取的信号量
                        });
            } else {
                semaphore.release();        // 如果entry实体的release方法返回值不是0，即实体仍然被至少一个线程持有。
            }
        });
    }
//这段代码的作用是，尝试为一个实体取消订阅一个频道，过程中涉及到同步操作，使用异步信号量来保证线程安全。
//如果实体在释放后不再被任何线程持有，那么它将被从集合中移除，并执行取消订阅的服务调用。
//无论entry实体是否被移除，最终都会释放信号量
```

## 解锁
```java
  protected RFuture<Boolean> unlockInnerAsync(long threadId) {
        return evalWriteAsync(getRawName(), LongCodec.INSTANCE, RedisCommands.EVAL_BOOLEAN,
              "if (redis.call('hexists', KEYS[1], ARGV[3]) == 0) then " +
                        "return nil;" +
                    "end; " +
                    "local counter = redis.call('hincrby', KEYS[1], ARGV[3], -1); " +  // 重入锁计数减一
                    "if (counter > 0) then " +
                        "redis.call('pexpire', KEYS[1], ARGV[2]); " +
                        "return 0; " +
                    "else " +
                        "redis.call('del', KEYS[1]); " +
                        "redis.call(ARGV[4], KEYS[2], ARGV[1]); " +
                        "return 1; " +
                    "end; " +
                    "return nil;",
                Arrays.asList(getRawName(), getChannelName()),
                LockPubSub.UNLOCK_MESSAGE, internalLockLeaseTime, getLockName(threadId), getSubscribeService().getPublishCommand());
    }
```
- KEYS[1] 是 getName()，即 KEYS[1]=key，
- KEYS[2] 是 getChannelName()，即 KEYS[2]=redisson_lock__channel:{KEY[1]}，
- ARGV[1] 是 LockPubSub.unlockMessage，即ARGV[1]=0，
- ARGV[2] 是生存时间，
- ARGV[3] 是 getLockName(threadId)，即 ARGV[3]=serviceManagerId:threadId

##解锁逻辑
1判断是否存在 name 为 “xxx” 的key（RawName）；
2如果不存在，向 Channel 中广播一条消息，广播的内容是0，并返回1
3如果存在，进一步判断字段 LockName （serviceId+threadId） 是否存在
4若字段不存在，返回空，若字段存在，则字段值减1,重入锁计数减1
5若减完以后，字段值仍大于0，则返回0
6减完后，若字段值小于或等于0，则广播一条消息，广播内容是0，并返回1；
7广播0表示资源可用，即通知那些等待获取锁的线程现在可以获得锁了

# 业务逻辑异常中断锁的处理
- 1.如果业务逻辑执行一半时发生异常中断，确保锁能夜被释放通常有以下几种机制：
租约时间到期自动释放：在分布式锁的实现中，通常会有一个租约时间（lease time），当获取锁时，会设置一个过期时间。如果业务逻辑执行期间发生异常，锁会在租约时间结束后自动释放。这也是为什么在上述代码中有对 leaseTime 的处理逻辑。
- 2.异常处理机制：在代码执行过程中，可以通过 try-catch-finally 语句来捕获异常，并在 finally 块中释放锁，
## 看门狗机制
- 看门狗机制：
某些分布式锁实现（如Redisson）提供了看门狗（Watchdog）机制，它会在后台自动检测线程持有的锁。如果线程处于活动状态，看门狗会自动延长锁的租约时间。如果线程因异常中断而停止延长租约时间，锁将在租约时间结束后自动释放。
- 分布式锁库的内置机制：
一些分布式锁库（如ZooKeeper、etcd等）具有内置的机制来检测客户端的存活状态，如果客户端与锁服务之间的连接断开，锁会被自动释放。
# 锁续约源码
```java

 private void renewExpiration() {
        ExpirationEntry ee = EXPIRATION_RENEWAL_MAP.get(getEntryName());
        if (ee == null) {
            return;
        }
        
        Timeout task = getServiceManager().newTimeout(new TimerTask() {
            @Override
            public void run(Timeout timeout) throws Exception {
                ExpirationEntry ent = EXPIRATION_RENEWAL_MAP.get(getEntryName());
                if (ent == null) {
                    return;
                }
                Long threadId = ent.getFirstThreadId();
                if (threadId == null) {
                    return;
                }
                
                CompletionStage<Boolean> future = renewExpirationAsync(threadId);
                future.whenComplete((res, e) -> {
                    if (e != null) {
                        log.error("Can't update lock {} expiration", getRawName(), e);
                        EXPIRATION_RENEWAL_MAP.remove(getEntryName());
                        return;
                    }
                    
                    if (res) {
                        // reschedule itself
                        renewExpiration();
                    } else {
                        cancelExpirationRenewal(null);
                    }
                });
            }
        }, internalLockLeaseTime / 3, TimeUnit.MILLISECONDS);
        
        ee.setTimeout(task);
    }

protected CompletionStage<Boolean> renewExpirationAsync(long threadId) {
        return evalWriteAsync(getRawName(), LongCodec.INSTANCE, RedisCommands.EVAL_BOOLEAN,
                "if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then " +
                        "redis.call('pexpire', KEYS[1], ARGV[1]); " +
                        "return 1; " +
                        "end; " +
                        "return 0;",
                Collections.singletonList(getRawName()),
                internalLockLeaseTime, getLockName(threadId));
    }

```
## 续约-缓存需要续约的锁的数据结构
```java
private final Map<Long, Integer> threadIds = new LinkedHashMap<>();
```
- Key（Long 类型）：表示持有锁的线程ID。这是每个线程的唯一标识符，用于区分不同的线程。
- Value（Integer 类型）：表示相应线程ID持有同一个锁的计数。这个计数是一个整数，用于记录同一个线程获取了同一个锁多少次。

```java
// 续约锁map
private static final ConcurrentMap<String, ExpirationEntry> EXPIRATION_RENEWAL_MAP = new ConcurrentHashMap<>();
```
# 分布式公平锁 TODO:


# redis分布式锁的问题
## 当锁key所在的节点挂后，如何保证高可用？
- 锁所在的节点使用主从复制，主节点挂掉从节点顶上
- 多个节点同时保存同一把锁的副本，实现`quorum机制`。即 `multiLock`

## 是否能保证强一致性？
- redis集群采用的是`CAP`原理中的`AP`，只能保证弱一致性；可用其它存储系统做兜底


## lua脚本的原子性保证
Redis中的Lua脚本保证原子性是由Redis的单线程执行模型来实现的。当Redis执行一个Lua脚本时，它会将整个脚本作为一个单独的执行单元来处理，这意味着在执行Lua脚本的过程中，不会有其他命令插入执行。
Redis处理命令的方式是单线程的，它一次只执行一个命令或脚本。当一个Lua脚本在执行时，直到这个脚本执行完成，Redis才会执行下一个命令或脚本。因此，Lua脚本内的所有操作都会连续执行，没有任何其他命令可以在脚本的命令之间执行。
这个特性确保了Lua脚本执行的原子性，即使脚本包含了多个命令，这些命令要么都执行，要么都不执行，不存在部分执行的情况。这就像一个事务


