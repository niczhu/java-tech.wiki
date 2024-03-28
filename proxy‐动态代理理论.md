# cglib与jdk的动态代理在创建对象时与运行代码时性能对比？
在创建对象时和运行代码时，CGlib和JDK动态代理的性能表现有差异，以下是它们在这两个方面的一般比较：

对象创建时的性能：

JDK动态代理：在对象创建时，JDK动态代理通过反射机制动态地创建代理类实例。这个过程涉及到类的加载和验证，以及代理实例的创建，会有一定的性能开销，但相对较小。
CGlib：在对象创建时，CGlib使用ASM字节码技术动态地生成目标类的子类，并创建实例。这个过程涉及到字节码的生成和类的加载，通常会比JDK动态代理的反射机制慢一些，因为字节码生成是更重的操作。
结论：在对象创建时，JDK动态代理通常比CGlib稍快。

运行代码时的性能：

JDK动态代理：运行时，JDK动态代理的调用通过反射机制转发给InvocationHandler，反射调用通常比直接的方法调用慢，因为它需要在运行时解析方法调用信息。
CGlib：运行时，CGlib生成的子类直接覆盖了目标类的方法，其调用并不依赖于反射，而是直接的方法调用，因此在运行时通常会比JDK动态代理快。
结论：在运行代码时，CGlib通常比JDK动态代理稍快。

# synchronized锁，objectMoniter锁，
对像头包括：mark word + classClass Metadata Pointer
监视器对象：ObjectMonitor
当对象处于轻量级锁状态时，Mark Word中会存储指向栈帧中的锁记录（Lock Record）的指针，这个锁记录包含了持有锁的线程的指针。当对象升级为重量级锁时，Mark Word会指向一个位于堆中的监视器对象（ObjectMonitor），这个监视器对象负责实现重量级锁的所有功能，包括线程的阻塞与唤醒、锁的获取与释放等。

# synchronized膨胀时markwork与objectMonitor变化细节
`synchronized` 锁在膨胀过程中，会从轻量级锁（Lightweight Lock）升级为重量级锁（Heavyweight Lock），这个过程中涉及到Mark Word和ObjectMonitor的属性与关联的变化。以下是详细的流程：
### 1. 轻量级锁状态（Lightweight Lock）
当线程第一次尝试获取锁时，JVM会使用CAS操作尝试将Mark Word中的锁标志位从01（无锁状态）更新为00（轻量级锁状态），并将线程ID记录在Mark Word中。

#### Mark Word变化：
- 锁标志位：从01变为00
- 线程ID：记录尝试获取锁的线程ID

### 2. 锁膨胀（Lock膨胀）
如果锁竞争激烈，即有其他线程同时尝试获取相同的锁，轻量级锁会膨胀为重量级锁。

#### 流程：
- **尝试获取锁的线程**：线程发现Mark Word中的锁标志位已经是00（轻量级锁），表示锁已被占用，此时会尝试自旋等待锁释放。
- **锁竞争加剧**：如果自旋次数超过预设的阈值（默认是10次，但会根据实际情况动态调整），或者轻量级锁重入次数过多，轻量级锁会升级为重量级锁。
- **创建ObjectMonitor**：JVM会为该对象创建一个ObjectMonitor对象，并将Mark Word更新为指向这个ObjectMonitor的指针。

#### Mark Word变化：
- 锁标志位：从00变为10
- 指针：指向新创建的ObjectMonitor对象

#### ObjectMonitor属性与关联：
- **Owner**：指向持有锁的线程。
- **WaitSet**：等待队列，存储等待锁的线程。
- **EntryList**：进入队列，存储尝试获取锁的线程。
- **Recursions**：锁的重入次数。

### 3. 重量级锁状态（Heavyweight Lock）
此时，任何尝试获取锁的线程都会被阻塞，并被加入到ObjectMonitor的WaitSet或EntryList中。
- 当持有锁的线程释放锁时，ObjectMonitor会从WaitSet中选择一个线程唤醒，并将其设置为新的锁持有者。
- 如果锁被多次重入，ObjectMonitor中的Recursions计数会增加。

### 4. 锁释放
当持有锁的线程完成同步代码块后，会执行以下操作：
- 将ObjectMonitor的Owner设置为null。
- 将Mark Word中的锁标志位更新回01（无锁状态），并清除指向ObjectMonitor的指针。
- 如果有其他线程在等待锁，ObjectMonitor会从WaitSet中选择一个线程唤醒。
这个过程确保了锁的升级和降级能够有效地处理并发情况，同时保持线程安全。重量级锁的使用会带来更多的系统开销，因为它涉及到操作系统的互斥量（Mutex），但它在锁竞争激烈的情况下提供了必要的同步保证。