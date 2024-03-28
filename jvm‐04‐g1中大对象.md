-Djava.awt.headless=true -Djava.net.preferIPv4Stack=true -Ddeploy.app.name=jdos_kj_credit-portal -Ddeploy.app.id=30006587


在Java虚拟机（JVM）中，使用G1垃圾回收器时，要排查内存中的大对象，可以通过以下几种方法：

1. **使用JVM工具：**

   - **`jmap`命令：**
     使用`jmap`工具的`-histo:live`选项可以打印出当前堆内存中的对象直方图，显示每个类的实例数和内存占用。

     ```sh
     jmap -histo:live <PID>
     ```

     其中`<PID>`是Java进程的进程ID。

   - **VisualVM或JConsole：**
     这些图形工具提供了更友好的界面来查看内存中的对象，包括大对象的分布。

2. **使用G1特有的日志：**

   - **开启G1详细日志：**
     在JVM启动参数中添加以下选项，可以开启G1的详细日志，以便查看回收过程中的详细信息。

     ```sh
     -XX:+UnlockDiagnosticVMOptions -XX:+G1SummarizeConcMark -XX:G1SummarizeRSetStats=1 -XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:<path-to-gc-log>
     ```

   - **分析GC日志：**
     在GC日志中，可以查看G1垃圾回收的各个阶段，以及各个Region的内存使用情况。大对象通常会被分配到Humongous区域，分析日志可以找到相关线索。

3. **使用堆转储文件（Heap Dump）：**

   - **生成堆转储文件：**
     使用`jmap`工具生成堆转储文件。

     ```sh
     jmap -dump:format=b,file=<heap-dump-file> <PID>
     ```

   - **分析堆转储文件：**
     使用Eclipse Memory Analyzer (MAT)、VisualVM或JProfiler等工具分析堆转储文件。这些工具可以帮助你找到最大的对象以及它们的引用链。

4. **使用JVM启动参数：**

   - **设置大对象阈值：**
     G1垃圾回收器可以通过`-XX:G1HeapRegionSize`参数设置Region的大小，从而间接影响到大对象的定义。默认情况下，超过Region大小一半的对象被视为大对象。

   - **调整G1垃圾回收策略：**
     使用`-XX:G1MixedGCCountTarget`和`-XX:G1OldCSetRegionThresholdPercent`等参数可以调整G1的回收策略，有助于识别和处理大对象。

通过上述方法，你可以有效地排查JVM G1回收器内存中的大对象，并采取相应的优化措施。