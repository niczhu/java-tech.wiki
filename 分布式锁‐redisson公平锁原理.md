# 分布式公平锁RedissonFairLock
- hash + zset结构 + lua + watchDog

## 分布式公平锁上锁lua脚本
```lua
-- 循环移除过期线程
while true do 
    -- 获取等待队列中的第一个线程ID
    local firstThreadId2 = redis.call('lindex', KEYS[2], 0);
    -- 如果队列为空，则退出循环
    if firstThreadId2 == false then 
        break;
    end;
    -- 获取第一个线程的超时时间
    local timeout = tonumber(redis.call('zscore', KEYS[3], firstThreadId2));
    -- 如果超时时间小于或等于当前时间，则移除该线程
    if timeout <= tonumber(ARGV[3]) then 
        -- 从超时集合和等待队列中移除该项
        redis.call('zrem', KEYS[3], firstThreadId2);
        redis.call('lpop', KEYS[2]);
    else 
        -- 如果没有过期，则退出循环
        break;
    end;
end;

-- 如果锁不存在，并且等待队列为空或当前线程是队列的第一个线程，则尝试获取锁
if (redis.call('exists', KEYS[1]) == 0) 
    and ((redis.call('exists', KEYS[2]) == 0) 
        or (redis.call('lindex', KEYS[2], 0) == ARGV[2])) then 
    -- 从队列中移除当前线程
    redis.call('lpop', KEYS[2]);
    -- 从超时集合中移除当前线程
    redis.call('zrem', KEYS[3], ARGV[2]);

    -- 为队列中所有等待的线程减少超时时间
    local keys = redis.call('zrange', KEYS[3], 0, -1);
    for i = 1, #keys, 1 do 
        redis.call('zincrby', KEYS[3], -tonumber(ARGV[4]), keys[i]);
    end;

    -- 设置锁，并为锁设置租约时间
    redis.call('hset', KEYS[1], ARGV[2], 1);
    redis.call('pexpire', KEYS[1], ARGV[1]);
    -- 返回nil，表示成功获取锁
    return nil;
end;

-- 如果当前线程已经持有锁，则增加重入次数，并更新锁的租约时间
if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then 
    redis.call('hincrby', KEYS[1], ARGV[2], 1);
    redis.call('pexpire', KEYS[1], ARGV[1]);
    -- 返回nil，表示成功重入锁
    return nil;
end;

-- 如果上述条件都不满足，则返回1，表示无法获取锁
return 1;

```
## 入参说明
KEYS[1]：锁的名称。在Java代码中，它通过getRawName()获取。
ARGV[1]：锁的租约时间，以毫秒为单位。在Java代码中，它是unit.toMillis(leaseTime)的结果。
KEYS[2]：线程等待队列的名称。在Java代码中，它通过threadsQueueName获取。
ARGV[2]：当前线程的锁名称。在Java代码中，它是getLockName(threadId)的结果。
KEYS[3]：超时集合的名称。在Java代码中，它通过timeoutSetName获取。
ARGV[3]：当前时间，通常是一个时间戳。在Java代码中，它是currentTime。
ARGV[4]：等待时间，以毫秒为单位。在Java代码中，它是wait。

-------------------
KEYS = Arrays.asList(getRawName(), threadsQueueName, timeoutSetName)
KEYS[1]：getRawName()，就是key的名称，也就是获取锁对象时设置的"fairLock"
KEYS[2]：threadsQueueName，获取锁等待队列名称，redisson_lock_queue:{fairLock}
KEYS[3]：timeoutSetName，等待队列中线程预计获取锁时间的 set 集合，按照时间戳存放，redisson_lock_timeout:{fairLock}
ARGV = unit.toMillis(leaseTime), getLockName(threadId), wait, currentTime

ARGV[1]：unit.toMillis(leaseTime)，锁过期时间，其实就是watchdog超时时间，默认 30*1000 ms
ARGV[2]：getLockName(threadId)，UUID:ThreadId，UUID来唯一标识一个客户端
ARGV[3]：wait，也就是threadWaitTime，默认 5*60000 ms
ARGV[4]：currentTime，当前时间戳
---------------------

## 为什么要减少等待队列中的线程的等待时间？
```lua
-- 为队列中所有等待的线程减少超时时间
local keys = redis.call('zrange', KEYS[3], 0, -1);
for i = 1, #keys, 1 do 
    redis.call('zincrby', KEYS[3], -tonumber(ARGV[4]), keys[i]);
end;
```
这里的关键点在于，等待获取锁的线程有一个最大等待时间，如果在这段时间内它们没有获取到锁，它们应该放弃等待。这样可以防止线程无限期地等待锁，这在分布式系统中是非常重要的，因为可能会因为网络问题或是锁持有者的故障导致锁无法释放。
当一个线程获取到锁时，它会从等待队列中移除自己，并减少其他所有等待线程的超时时间。这样做的目的是：
[保证公平性]：队列中的线程按照到达顺序等待获取锁，每个线程都有一个预定的超时时间。当线程A获取锁时，线程B和线程C等待的时间自然应该减少，因为线程A将持有锁一段时间。
[更新等待状态]：等待时间的减少反映了队列中线程的实际等待情况。如果一个线程获取锁并且持有它一段时间，其他线程的等待时间就应该相应减少，因为它们实际上已经等待了一段时间。
[避免死锁]：在分布式系统中，如果一个线程因为某些原因（比如崩溃或网络问题）无法释放锁，那么减少超时时间可以使其他线程在一段合理的时间后放弃等待，从而避免死锁。
总的来说，减少等待时间是对等待队列中线程状态的一种动态调整，以便它们可以根据当前锁的状态做出相应的决策。而增加锁的时间可能导致等待的线程不必要地等待更长的时间，甚至可能导致死锁。

