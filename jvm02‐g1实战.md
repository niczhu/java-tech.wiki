# jstack 打印jvm线程栈
```java
"C2 CompilerThread1" #20 daemon prio=9 os_prio=0 tid=0x00007f4139552800 nid=0x37a34 waiting on condition [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

   Locked ownable synchronizers:
	- None
```

这段 `jstack` 输出的线程堆栈信息描述了一个名为 "C2 CompilerThread1" 的线程的状态和它当前的活动。以下是详细解释：

1. **线程名称**:
   - `C2 CompilerThread1`: 这是JVM中的一个特殊线程，用于执行即时编译（JIT编译）的任务。C2是HotSpot JVM中的另一个编译器，通常用于Server模式，它比C1编译器提供更高的性能优化。

2. **线程ID和优先级**:
   - `#20`: 这是线程的唯一标识符，在JVM内部使用。
   - `daemon`: 表明这是一个守护线程，它不会阻止JVM的关闭。
   - `prio=9`: 线程的优先级，9是一个相对较高的优先级。

3. **操作系统优先级**:
   - `os_prio=0`: 这表示操作系统没有为这个线程设置特别的优先级。

4. **线程状态**:
   - `java.lang.Thread.State: RUNNABLE`: 这表明线程正处于可运行状态，等待操作系统调度执行。

5. **线程堆栈信息**:
   - `tid=0x00007f4139552800`: 线程的内部ID，通常是一个地址。
   - `nid=0x37a34`: 线程的操作系统级别的ID（在Linux上通常与PID相同）。
   - `[0x0000000000000000]`: 这可能意味着线程没有分配栈内存或者它的栈内存地址没有显示。这在系统线程中是常见的，因为它们可能使用特殊的内存管理。

6. **锁定同步器**:
   - `Locked ownable synchronizers: - None`: 这表明线程当前没有持有任何可拥有的同步器。这意味着它没有锁定任何资源，或者它不需要在JVM的同步机制中注册。

关于 "C2 CompilerThread1" 的几点说明：

- C2编译器线程是JVM的一部分，负责将热点代码（经常执行的代码）编译成更高效的本地代码。
- 这个线程是守护线程，因此它不会阻止JVM的关闭。
- `RUNNABLE` 状态意味着线程已经准备好运行，等待操作系统调度执行。
- 由于它是编译器线程，它可能会在后台进行大量工作，以提高应用程序的运行效率。



# 触发回收参数 InitiatingHeapOccupancyPercent 
https://github.com/openjdk/jdk8u/blob/master/hotspot/src/share/vm/gc_implementation/g1/g1CollectorPolicy.cpp

- `size_t cur_used_bytes = _g1->non_young_capacity_bytes()`;

```java
bool G1CollectorPolicy::need_to_start_conc_mark(const char* source, size_t alloc_word_size) {
  if (_g1->concurrent_mark()->cmThread()->during_cycle()) {
    return false;
  }

  size_t marking_initiating_used_threshold =
    (_g1->capacity() / 100) * InitiatingHeapOccupancyPercent;
  size_t cur_used_bytes = _g1->non_young_capacity_bytes();
  size_t alloc_byte_size = alloc_word_size * HeapWordSize;

  if ((cur_used_bytes + alloc_byte_size) > marking_initiating_used_threshold) {
    // ... biz process
  }
  ```