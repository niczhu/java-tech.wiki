# G1垃圾回收器中仍eden区增加，而survivor区一直为0
- Survivor区的大小一直为0，可能有以下几种情况：
- Eden区的对象在新生代GC后直接晋升到了老年代，没有被复制到Survivor区
- Survivor区的对象在新生代GC后被清理掉，或者晋升到了老年代

# g1中大对象判断标准
- G1中大对象不使用新生代空间，直接进入老生代，那么多大的对象能称为大对象？简单来说是region_size的一半

# -XX:G1HeapRegionSize设定每个Region的大小
- 判断是否是设置过堆分区大小，如果有则使用；没有，则根据初始内存和最大分配内存，获得平均值，并根据HR的个数得到分区的大小，和分区的下限比较，取两者的最大值
## 具体的Region大小和数量会在JVM启动时根据堆大小自动确定。这个过程大致如下：
- JVM首先会计算出堆大小和最小Region大小（1MB）的比值，得到最大可能的Region数量。且region个数不超过2048个！
- 然后，JVM会找到一个2的N次幂，使得这个值最接近但不超过最大可能的Region数量。
- 最后，JVM会用堆大小除以这个2的N次幂，得到每个Region的大小。这个大小也会被调整为2的N次幂

在JDK 8中，堆分区的最大数量限制是由G1的设计决定的，这个限制是 2048 个堆区域。这是因为在G1的设计中，使用了固定大小的位图（bitmap）来跟踪各个堆区域的状态，而这个位图的大小是固定的，足以表示最多 2048 个堆区域。
因此，即使你通过某种方式计算出来的堆分区大小会导致超过 2048 个堆区域，G1也会调整堆区域的大小，以确保不超过这个最大数量限制。

- 源码地址：https://github.com/openjdk/jdk/blob/69a11c7f7ea7c4195a8ee56391bdf04c75bd8156/src/hotspot/share/gc/g1/heapRegion.cpp#L65
```java
// hotspot/src/share/vm/gc_implementation/g1/heapRegion.cpp
void HeapRegion::setup_heap_region_size(...) {
  /*判断是否是设置过堆分区大小，如果有则使用；没有，则根据初始内存和最大分配内存，获得平均值，并根据HR的个数得到分区的大小，和分区的下限比较，取两者的最大值。*/
  uintx region_size = G1HeapRegionSize;
  if (FLAG_IS_DEFAULT(G1HeapRegionSize)) {
    size_t average_heap_size = (initial_heap_size + max_heap_size) / 2;
    region_size = MAX2(average_heap_size / HeapRegionBounds::target_number(),
                      (uintx) HeapRegionBounds::min_size());
  }
  // 对region_size按2的幂次对齐，并且保证其落在上下限范围内；
  //jdk向下取幂
  int region_size_log = log2_long((jlong) region_size);
  region_size = ((uintx)1 << region_size_log); // 计算2的refion_size_log次幂
  // 确保region_size落在[1MB，32MB]之间
  if (region_size < HeapRegionBounds::min_size()) {
    region_size = HeapRegionBounds::min_size();
  } else if (region_size > HeapRegionBounds::max_size()) {
    region_size = HeapRegionBounds::max_size();
  }
  // 根据region_size计算一些变量，如卡表大小
  region_size_log = log2_long((jlong) region_size);
  LogOfHRGrainBytes = region_size_log;
  LogOfHRGrainWords = LogOfHRGrainBytes - LogHeapWordSize;
  GrainBytes = (size_t)region_size;
  GrainWords = GrainBytes >> LogHeapWordSize;
  CardsPerRegion = GrainBytes >> CardTableModRefBS::card_shift;
}
```
查看G1中每个堆区域的大小和使用情况，可设置参数
-XX:+PrintGCDetails：这个参数可以打印详细的GC日志，包括每个堆区域的大小和使用情况。
-XX:+PrintGCDateStamps：这个参数可以在GC日志中添加时间戳。


# 计算region大小的示例
具体的Region大小和数量会在JVM启动时根据堆大小自动确定。这个过程大致如下：

JVM首先会计算出堆大小和最小Region大小（1MB）的比值，得到最大可能的Region数量。
然后，JVM会找到一个2的N次幂，使得这个值最接近但不超过最大可能的Region数量。
最后，JVM会用堆大小除以这个2的N次幂，得到每个Region的大小。这个大小也会被调整为2的N次幂。
在你的情况中，你的JVM的堆大小为2GB，也就是2048MB。我们可以用这个堆大小来计算Region的大小：

计算最大可能的Region数量：2048MB / 1MB = 2048。
找到一个2的N次幂，使得这个值最接近但不超过2048。这个值是1024。
计算每个Region的大小：2048MB / 1024 = 2MB。
所以，在你的JVM中，每个Region的大小应该是2MB


G1 GC 的行为：
G1 GC 在某些情况下可能会暂时使用额外的内存。例如，在并发标记周期中，G1 需要存储标记信息，这可能会导致内存使用量增加。
-XX:InitiatingHeapOccupancyPercent 参数设置的是触发并发标记周期的堆占用百分比，但实际内存使用可能会因为各种原因而超过 -Xmx 设置的值。


-Xms 和 -Xmx 参数仅控制堆内存的大小，而不包括元数据空间（Metaspace，如果使用的是 CMS 或 G1 GC）和其他非堆内存区域（如 Code Cache、Stacks 等）

# G1 GC的行为在某些情况下可能会导致内存使用量暂时超过 -Xmx 设置的最大堆内存限制。
以下是G1 GC可能使用额外内存的几种情况：
## 并发标记周期：
在并发标记阶段，G1 GC需要维护一个标记位图（Marking Bitmap），用于记录哪些对象是可达的。这个位图需要额外的内存空间。
-XX:InitiatingHeapOccupancyPercent 参数决定了G1何时开始一个并发标记周期。这个百分比是基于整个堆的大小，包括年轻代和老年代。当老年代的使用率达到这个百分比时，G1会触发并发标记。但是，这并不意味着标记阶段会立即开始，而是意味着JVM开始准备标记工作。
## 额外内存需求：

在并发标记周期中，除了标记位图之外，G1还需要额外的内存来存储其他数据结构，如SATB（Snapshot-At-The-Beginning）缓冲区，这些都是在标记阶段使用的。
在某些情况下，如果应用程序的内存需求非常高，G1可能会在标记周期中保留更多的内存以优化性能，这可能会导致总内存使用量超过 -Xmx。
## 记忆集（Remembered Sets）：

G1使用记忆集来跟踪跨代引用，这需要额外的内存。当堆内存使用量增加时，记忆集的大小也会增加。
以下是可能导致G1实际内存使用超过 -Xmx 的具体原因：

## 并发标记阶段的内存开销：

并发标记阶段是G1中内存开销最大的阶段。尽管它是并发进行的，不会导致应用停顿，但它可能会在标记期间暂时增加内存使用。
内存碎片：

- G1在回收时可能会遇到内存碎片问题，这可能导致它无法回收某些区域，从而使得总体内存使用量增加。
大对象分配：

- 如果应用程序分配了大量的巨型对象（Humongous Objects），这些对象直接分配在老年代，可能会迅速填满可用空间。
操作系统级别的内存分配：

- JVM可能会向操作系统请求更多的内存，用于各种内部结构和缓冲区，这可能会使得操作系统看到的内存使用量超过 -Xmx。


# 显示jvm进程中有多少个线程数
- 法一：ps -eLf | grep <pid> | wc -l 
- 法二： system.getProperty("stack.size") 
 # jvm线程类型
 - javathread
    - compiler thread
 - namedthread
    - vm
    - worker
    - cGC thread
 - watchthread

 # jvm中对象类型 6个
 - resource Obj 资源对象 ，FGC/c1/c2时使用
 - stack Obj 栈对象
 - Value Obj 值对象，堆对象进行嵌套时使用
 - AllStatic 静态对象
 - MetaspaceObj 元空间对象
 - CHeadObj 堆空间对象
 -
 # 栈帧
 - 线程运行中保存线程上下文数据
 - 垃圾回收中最重要的根


 # cms与G1回收器的区别
 G1（Garbage-First）和CMS（Concurrent Mark Sweep）是HotSpot JVM中的两种不同的垃圾收集器。它们在垃圾回收的目标、策略和性能特点上有所区别。以下是它们之间的一些主要区别：

1. **回收目标**:
   - **CMS**: 主要针对老年代（Old Generation）的垃圾回收。
   - **G1**: 是一款面向服务器的垃圾收集器，旨在替代CMS，它可以同时回收年轻代和老年代，并且旨在提供更可预测的停顿时间。

2. **回收策略**:
   - **CMS**: 使用标记-清除（Mark-Sweep）算法，它包括标记阶段（标记所有存活的对象）和清除阶段（清理未被标记的对象）。
   - **G1**: 使用标记-整理（Mark-Compact）算法，它将堆内存分割成多个大小相等的独立区域（Region），并根据各个Region的垃圾回收价值优先回收。

3. **停顿时间**:
   - **CMS**: 设计目标是减少应用程序暂停时间，尽可能减少对应用程序响应时间的影响。
   - **G1**: 旨在提供更可预测的停顿时间，通过设置一个目标停顿时间（例如200ms），G1会尝试在这个时间内完成垃圾回收。

4. **并发性**:
   - **CMS**: 是一款并发收集器，它的大部分工作都是与应用程序线程同时进行的。
   - **G1**: 也是一款并发收集器，但在某些阶段（如最终标记阶段）可能会暂停应用程序线程。

5. **内存碎片**:
   - **CMS**: 由于使用了标记-清除算法，可能会产生内存碎片，导致应用程序随着时间的推移性能下降。
   - **G1**: 由于使用了标记-整理算法，可以减少内存碎片问题。

6. **适用场景**:
   - **CMS**: 适用于对停顿时间要求较高的应用程序，如Web服务器或大型企业应用。
   - **G1**: 适用于需要大内存容量和低延迟的场合，如大型企业应用、大数据处理等。

7. **性能开销**:
   - **CMS**: 在并发阶段可能会占用更多的CPU资源。
   - **G1**: 由于需要维护Region的额外元数据，可能会增加内存开销。

8. **JVM参数**:
   - **CMS**: 使用参数 `-XX:+UseConcMarkSweepGC` 来启用。
   - **G1**: 使用参数 `-XX:+UseG1GC` 来启用。

随着JVM的发展，G1垃圾收集器逐渐成为更受欢迎的选择，因为它旨在提供更好的性能和更少的维护开销。然而，选择哪种垃圾收集器最终取决于应用程序的具体需求和性能目标。

# OOP - 普通对象指针（Ordinary Object Pointer）:
在JVM的内部表示中，每个Java对象都有一个对应的OOP。
OOP包含了对象的元数据，如对象的类、标记位（如是否处于锁定状态）、对象的哈希码等，以及指向对象数据的指针。
OOP是垃圾收集器在堆内存中追踪和操作对象的基础。
对象布局:
在JVM中，一个对象通常由对象头（包含OOP信息）、实例字段和对齐填充组成。
对象头可能包含诸如对象的类、对象的锁状态、对象的哈希码等信息。


# 对象分配
- 使用cms锁堆，为线程分配TLAB,而TLAB属于Eden区，Eden区是共享的，为了实现TLAB不加锁只对指定线程可用，使用了线程与TLAB映射关系。
- 从线程的TLAB分配空间,如果有空间则返回成功。没有空间则重新分配一个新的TLAB,再分配对象。
- 快速分配与慢速分配

# jvm参数
-XX:+PrintCommandLineFlags




