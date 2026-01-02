# Java并发常见面试题

### 什么是线程和进程

进程是程序的一次执行过程，是系统运行程序的基本单位，因此程序是动态的。java中启动main函数，就是启动了一个JVM进程，而main函数所在线程就是这个进程中的一个线程也称为主线程。

线程是比进程更小的执行单位，一个进程在其执行中可以产生多个线程。与进程不同的是，多个线程共享进程**堆和方法区资源**，但是每个线程有自己的**程序计数器、虚拟机栈和本地方法栈**。系统在各个线程间做切换工作，负担比进程小得多。

线程是进程划分的更小的运行单位，线程与进程最大的不同在于，各进程是相互独立的，而各线程则不一定，应为同一进程中的线程极有可能互相影响。线程执行开销小，但不利于资源的管理和保护，而进程正相反。

程序计数器记录了线程下一条要执行的字节码的地址，私有主要是为了**线程切换后知道该线程上次执行到哪里了**。

虚拟机栈主要保存的是局部变量表、操作数栈、常量池引用等服务于java方法，本地方法栈和虚拟机栈非常相似，但他服务于Native方法**保证线程中的局部变量不被别的线程访问到**，虚拟机栈和本地方法栈是线程私有的。

堆和方法区是所有线程共享的资源，堆主要存放新创建的对象，而方法区主要存放已被加载的类信息、常量、静态变量等

```sql
┌────────────────────────────────┐
│        Java 栈（线程私有）        │
│                                │
│  ┌──────────────────────────┐  │
│  │        栈帧 Frame         │  │
│  │  ┌────────────────────┐  │  │
│  │  │ 局部变量表 LocalVar │  │  │
│  │  ├────────────────────┤  │  │
│  │  │ 操作数栈 Operand    │  │  │
│  │  ├────────────────────┤  │  │
│  │  │ 返回地址 ReturnAddr │  │  │
│  │  ├────────────────────┤  │  │
│  │  │ 动态链接 Link Info  │  │  │
│  │  └────────────────────┘  │  │
│  └──────────────────────────┘  │
│                                │
│              ↑                 │
│        调用链 Call Chain        │
└────────────────────────────────┘

```

---

### 说说线程的生命周期和状态?

java线程中的六大状态

- NEW 初始状态，线程创建出来但没有被调用start()
- RUNNABLE 运行状态，线程被调用start()
- TERMINATED 终止状态，表示线程执行完毕
- WAITING 等待状态，表示该线程需要等待其他线程做一些特定动作（通知或中断）
- TIME_WAITING 超时等待状态，可以在指定时间后自行返回而不是像WAITING那样一直等待
- BLOCKED 阻塞状态，需要等待锁释放

1. 线程调用wait()方法后，会进入WAITING状态，需要等待其他线程的通知才能够返回运行状态
2. TIMED_WAITING状态在等待状态上添加了超时限制，比如sleep(long time)、wait(long time)进入超时等待状态，当时间到达后，会自行返回运行状态
3. 当线程进入synchronized方法或者wait被notify重新进入synchronized方法或者`wait(timeout)` 超时后重新进入synchronized方法尝试获取锁，但是锁被其他线程占有，会进入阻塞状态
4. 线程在执行完之后，进入终止状态

---

### 谈谈wait()和sleep

1. wait会释放锁，sleep不会
2. wait常用于进程间通信，sleep常用于暂停执行
3. wait后需要其他线程调用同一个对象上的notify、notifyAll方法唤醒，但sleep不需要，当然也可以使用wait(timeout)自动苏醒
4. wait方法定义在Object类上，Sleep定义在Thread类上

---

### 可以直接调用Thread类的run方法吗

直接执行run方法，会将run方法当成一个普通方法在调用该方法的线程去执行，这并不是多线程工作

---

### 为什么要使用多线程

1. 从计算机底层来说，线程可以看作轻量版进程，多线程的切换和调度的开销远小于进程，多核cpu时代意味着可以多个线程同时执行，这减少了线程上下文切换的开销。就算是单核时代，多线程也可以解决单线程在使用IO设备时，整个进程被阻塞。
2. 从当代互联网趋势来说：现在系统动不动就要求百万级千万级的并发量，而多线程并发编程正是开发高并发系统的基础，利用好多线程机制可以大大提高系统整体并发率。

---

### 单核 CPU 上运行多个线程效率一定会高吗？

不一定，如果都是CPU密集型线程（需要占用大量的cpu资源），不同的进行线程切换反而带来的额外的开销，降低了效率。如果是IO密集型线程，多线程可以利用CPU等待IO的时的空闲时间。

---

### 什么是线程安全

线程安全指的是一份数据无论一个时刻有多少线程同时访问，都能保证这份数据的一致性正确性。

---

### 死锁

#### 什么是死锁？

死锁就是同一个时刻多个线程同时阻塞，他们中的一个或多个都在等待某个资源的释放，由于线程被无限期的阻塞，阴恻程序不可能正常终止。

#### 如何检测死锁？

- 使用jmap、jstack命令查看JVM线程栈和堆的内存情况。
- 采用VisualVM、JConsole等工具进行排查。

#### 如何预防和避免死锁？

预防：

- 死锁的四个必要条件：互斥、请求并保持、不可剥夺、循环等待
- 破坏请求并保持，一次性申请全部资源。
- 破坏不可剥夺，占有部分资源线程申请不到其他资源时主动释放。
- 破坏循环等待，靠按序申请资源，释放资源则反序释放。

避免死锁：

- 就是在资源分配时，借助于算法（比如银行家算法）对资源分配进行计算评估，使其进入安全状态。

---

### Volatile关键字

java内存模型（JMM）规定了每个线程只能操作自己的工作内存，里面是共享变量的副本，但这会导致可见性问题。volatile关键字可以保证变量的可见性，用其声明变量，这就指示jvm这个变量时共享且不稳定的，每次使用它都需要从主内存中进行读取。volatile不可以保证原子性，synchronized可以保证可见性和原子性。

#### 单例模式了解吗？来给我手写一下！给我解释一下双重检验锁方式实现单例模式的原理呗！

volatile还有个重要作用就是禁止指令重排序。

单例模式：某个类在系统内只有一个实例，并且提供一个全局访问点，典型场景：配置中心、线程池、连接池

```java
// 饿汉式
public class Single{
    private static final Single INSTANCE=new Single();
    private Signle(){};
    public static Single getInstance(){
        return INSTANCE;
    }
}
// 懒汉式
public class Single{
    private static Single instance;
    private Single(){};
    public static Single getInstance(){
        if(instance==null){
            instance=new Single();
            return instance;
        }
        return instance;
    }
}
// 给get方法加锁
public class Single{
    private static Single instance;
    private Single(){};
    public stati synchronized Single getInstance(){
        if(instance==null){
            instance=new Single();
            return instance;
        }
        return instance;
    }
}
// 双重检查锁
public class Single{
    private static volatile Single instance;
    private Single(){};
    public static Single getInstance(){
        if(instance==null){ // 第一次 if（无锁）：提升性能，避免频繁加锁
            synchronized(Single.class){
                if(instance==null){
                    // 第二次 if（锁内）：防止多个线程同时初始化对象
                    instance=new Single();
            		return instance;
                }
            }
        }
        return instance;
    }
}
```

初始化一个实例对象可以分成三步：1.申请内存 2.初始化类对象 3.将地址赋值给instance变量。如果不是用volatile禁止指令重排，那么这三布可能变成132，那么当线程A在进行初始化对象时，有线程B来读取实例，他会发现instance不等于null直接返回了，此时他读取到的是**没有完全初始化** 的对象。

---

### 乐观锁与悲观锁

悲观锁认为冲突一定发生，因此在访问共享资源时一定加锁导致其他线程阻塞，java中的synchronized和ReentrantLock 属于悲观锁机制。乐观锁则认为冲突不一定发生，只有在修改提交时检查对应资源是否被其它线程修改了，乐观锁实现的两种方式版本号法和CAS法，`Atomic`系列类就是典型的乐观锁实现。

#### 版本号法

一般在数据库表中加一个版本号字段，每次在执行写操作提交时，再进行一次读操作，判断此时版本号与初始读入的版本号是否一致，如果一致提交写操作同时将版本号+1，如果不一致则重试。

#### CAS（Compare And Swap）算法

CAS操作是一个原子操作底层依赖一条CPU原子指令。CAS涉及三个操作数，V（要更新的变量值var），E（预期值Expected），N（拟写入的新值New）。当且仅当V=E时，CAS通过原子方式用新值N来更新V的值。如果不等，说明已经有其它线程更新了V，当前线程放弃更新。

#### CAS的常见问题?

- ABA问题，因为CAS失败后会不断循环重试，那么可能就会有问题。例如线程T1读到变量值A；T2将变量值改为B后，又改回A；T1一直在做CAS：期望A当前也是A，于是CAS成功。ABA 问题的解决思路是在变量前面追加上**版本号或者时间戳**。

- 循环时间开销大，CAS经常采用自选操作来进行重试，如果一直重试不成功，会给CPU带来不小的开销。解决方案通常时CAS自旋配合自适应暂停。

----

### synchronized关键字

#### synchronized是什么有什么用

synchronized是java中的关键字，翻译为中文是同步的意思，主要解决的是多个线程之间访问资源的同步性，他可以保证被其修饰的方法或者代码块任意时刻只能有一个线程执行。

#### 如何使用synchronized？

修饰实例方法（锁实例）,给当前对象实例加锁，进入同步代码要获得当前对象实例的锁

```java
synchronized void method(){}
```

修饰静态方法（锁当前类），给当前类加锁，会作用与类的所有实例对象，进入同步代码要获得当前class的锁

```java
synchronized static void method(){}
```

修饰代码块（指定对象/类）

```java
synchronized(this){}
```

#### synchronized底层原理了解吗？

1. synchronized修饰代码块的情况：依赖于monitorenter和monitorexit指令，当执行monitorenter是会尝试回去对象监视器Monitor的持有权也就是锁。如果所得计数器为0，获取锁后将计数器设为1。对象所得持有者线程才可以执行monitorexit释放锁，执行monitorexit之后，将锁的计数器设为0。如果获取对象锁失败，那么当前线程就要阻塞等待，直到锁被另一个线程释放
2. synchronized修饰方法的情况：依赖于ACC_SYNCHRONIZED标识，JVM通过该标识来判别一个方法是否为同步方法，从而执行相应的同步调用。如果是实例方法，JVM会尝试获取实例对象的锁，如果是静态方法，JVM会尝试获取当前class的方法。
3. 二者本质都是对对象监视器Monitor的获取

#### synchronized与volatile的区别

- volatile性能比synchronized要好，是因为 volatile 不会阻塞线程、不会触发线程上下文切换。

- volatile保证了可见性，解决的是多线程下共享变量的可见性问题，synchronized既保证了可见性又保证了原子性，主要解决多线程下访问资源的同步性。

- volatile只能作用于变量，synchronized可以作用与方法与代码块

---

### 可重入锁实现逻辑

可重入锁允许同一线程在已经获取锁的情况下再次获取该锁而不会发生死锁。其核心实现思想是：**在锁中记录占有线程并维护一个可重入计数器**。当可重入计数器大于0，则锁被占有，需要判断占有锁的线程和请求获取锁的线程是否为同一个。当线程释放锁时，可重入计数器减 1；只有当计数器减至 0 时，才真正释放锁并清除占有线程信息，使其他线程能够竞争该锁。

---

### RenntrantLock

#### RenntranLock是什么？

RenntranLock是一个可重入且独占式锁，和synchronized关键字类似，不过RenntranLock更灵活更强大，增加了轮询、中断、超时、公平锁和非公平锁的等高级功能。

#### RenntranLock的底层原理

`RenntranLock`有一个`Sync`内部类，Sync继承自AQS，添加锁和释放锁大部分操作都是再`Sync`中实现的，Sync有公平锁和非公平锁两个子类。Renntranlock默认使用非公平锁，也可以通过构造器显示指定使用公平锁。

**AQS的核心思想是**，如果请求的共享资源空闲，那么就将共享资源设置为有效的工作线程，并且将共享资源设为锁定状态，如果请求的共享资源被占用，那么这个线程就会被加入AQS优化后的CLH锁队列中。CLH变体队列是一个双向链表，每个节点包含当前节点waitStatus、线程引用（thread）、prev、next，它相较于CLH队列优化的地方：不会一直自旋去获取前驱节点是否释放锁来判断是否唤醒当前节点，而是采用自旋加阻塞的方式，会先尝试自旋获取锁，如果失败再进行阻塞等待，因此变体队列是双向链表而不是单向链表，方便当队列里前边的线程释放锁之后对后边的线程进行唤醒。AQS 使用 **int 成员变量 `state` 表示同步状态。**以可重入的互斥锁 `ReentrantLock` 为例，它的内部维护了一个 `state` 变量，用来表示锁的占用状态。

**`waitStatus`**四个值的含义

1. CANCELLED=1 表示线程已经取消获取锁
2. SIGNAL=-1，表示后继节点需要当前节点唤醒
3. CONDITION=-2，表示节点在等待Condition，当其他线程调用Condition的Signal方法，节点会从Condition队列转到AQS主队列
4. PROPAGATE=-3，用于共享模式，共享模式下，可能会出现线程在队列中无法被唤醒的情况，因此引入PROPAGATE解决这个问题。AQS共享模式下，可以允许一次同时唤醒多个线程，因此需要保证唤醒链路可以持续传播，为避免某些情况下节点唤醒后没有正确唤醒后续线程，AQS引入PROPAGATE状态，用于标记必须继续向后传播。
5. 0，加入队列的新节点的初始状态

#### synchronized和ReentrantLock的区别？

两者都是可重入锁，可重入锁就是获取到该锁的线程想要再次获取锁，当这个锁没被释放时候，还可以获取，如果是不可重入锁的话，就会造成死锁。

synchronized依赖于JVM实现的，Reentrantlock是JDK层面实现的。

ReentrantLock增加了等待可中断机制、可实现公平锁、通知机制更强大、支持超时获取锁失败了不会一直等待。

#### 可中断锁和不可中断锁有什么区别？

可中断锁：获取锁的过程可以被中断，不需要一直等到获取到锁才能进行其他逻辑处理。

不可中断锁：一旦线程获取了，就只能等到拿到锁之后才能进行其他逻辑处理。

----

### ThreadLocal

#### ThreadLocal有什么用？

ThreadLocal 用来为每个线程提供独立的变量副本，实现线程隔离，不用加锁，避免多线程访问共享变量时的竞争问题。

#### ThreadLocal 原理了解吗？

每个线程有一个自己的`threadLocals`属性，该属性存放的是一个`ThreadLocalMap`类型的实例对象，`ThreadLocalMap`是`ThreadLocal`类下的静态子类。`ThreadLocalMap`存放的是一个Entry数组，Entry里key对立某个`ThreadLocal`的弱引用，value对应着这个`ThreadLocal`的值。然后每次get/set的时候，先会通过`Thread.currentThread()`，会通过`getMap`获取当前线程的`ThreadLocalMap`，若当前`ThreadLocalMap`为空，就会调用`createMap`创建这个map，也就是给当前线程的`threadLocals`初始化并赋值，若当前`ThreadLocalMap`不为空，就会以`ThreadLocal`为key做对应的get/set操作。

#### ThreadLocal为什么会导致内存泄漏？

1. 每个线程都有自己的`ThreadLocalMap`，里面的Entry用弱引用保存`ThreadLocal`作为key，用强引用保存value。
2. 当业务代码不在持有`ThreadLocal`的强引用时，key所指向的`ThreadLocal`会被`GC`回收，但value人通过`Thread->ThreadLocalMap->Entry->Value`的强引用链存在
3. 这些key已经是null的Entry不会被`GC`自动回收，之后再`ThreadLocalMap`后续的set/get操作中被懒惰清理。
4. 如果线程是线程池里的长生命周期线程，且没有再触发这些Entry的清理，就会导致这些value长期再内存中，形成逻辑上的内存泄漏。
5. 推荐在try-finally中调用remove方法。

#### 如何跨线程传递ThreadLocal的值？

由于TheadLocal里面的值是存放在每个Thread内部的，而父子线程属于不同的Thead的，因此异步场景下，父子线程的ThreadLocal值无法传递。解决方案：

1. InheritableThreadLocal，他会在创建子线程的时候，继承父线程中的ThreadLocal的值，但无法支持线程池场景下的传递
2. TransmittableThreadLocal，继承并加强了InheritableThreadLocal类，可以在线程池的场景下支持ThreadLocal值的传递。

---

### 线程池

#### 什么是线程池？

线程池就是管理一系列线程，当有任务要处理时，就从线程池里获取线程来处理，处理完后线程不会被理解销毁，而是等待下一个任务。

#### 为什么要用线程池？

1. 第一是性能，线程的销毁和创建的成本很高，线程池通过线程复用避免了频繁创建线程的开销
2. 第二是资源控制，线程是一个比较“重”的资源，如果不加限制地创建线程，很容易导致线程数量过多，出现严重的上下文切换甚至`OOM`
3. 第三是统一管理和扩展，线程池里内置了任务队列、拒绝策略、线程工厂等机制，可以方便的做线程命名、监控统计、统一异常处理，也便于按业务定制不同的并发策略。
4. 另外在Java里，一般会使用`ThreadPoolExecutor`显示指定参数，而不是用`Executors`提供的快捷方法，避免无界队列和无界线程数在高并发场景下带来的内存风险。`FixedThreadPool` 和 `SingleThreadExecutor`:使用的是阻塞队列 `LinkedBlockingQueue`，任务队列最大长度为 `Integer.MAX_VALUE`，可以看作是无界的，可能堆积大量的请求，从而导致 OOM。`CachedThreadPool`:使用的是同步队列 `SynchronousQueue`, 允许创建的线程数量为 `Integer.MAX_VALUE` ，如果任务数量过多且执行速度较慢，可能会创建大量的线程，从而导致 OOM。`ScheduledThreadPool` 和 `SingleThreadScheduledExecutor`:使用的无界的延迟阻塞队列`DelayedWorkQueue`，任务队列最大长度为 `Integer.MAX_VALUE`,可能堆积大量的请求，从而导致 OOM

#### 线程池的常见参数有哪些？

1. `int corePoolSize` 线程池核心线程数量，任务队列未达到队列容量是，最大可以同时运行的线程数量。
2. `int maximumPoolSize` 线程池最大线程数量，任务队列中存放的任务达到队列容量的时候，当前可以同时运行的线程数量变为最大线程数。
3. `long keepAliveTime` 当线程池中线程数量大于核心线程数量时，多余线程存活时间
4. `TimeUnit unit` 时间单位
5. `BlockingQueue<Runnable> workQueue`任务队列，用于存储等待执行的任务的队列
6. `ThreadFactory threadFactory,`工厂方法，用于创建线程
7. `RejectedExecutionHandler handler` 拒绝策略，当提交的任务过多而不能及时处理时，我们可以定制策略来处理任务

#### 如何设计线程池参数？

**几个概念：**

- **`OPS`，每秒查询数**
- 稳定性：不崩/不OOM/不把数据库打死
- 响应时间：单个任务从提交到响应的时间
- 吞吐量：单位时间处理的请求数量

第一步我会先判断任务类型，区分是CPU密集型还是I/O密集型，CPU密集型，我会将核心线程数设置为CPU核数，最大线程数一般和CPU核数相同或者稍微大一点，因为CPU密集型任务主要就是CPU进行计算，避免过多带来的上下文切换；I/O密集型我会将核心线程数设为2~4*CPU核数，因为这样可以在部分线程被IO阻塞时继续利用CPU，最大线程数通常设置为核心线程数的两倍。

第二步我会结合预期的`QPS`和单个任务耗时大致估算需要的并发量，结合这个并发数作为线程数加队列容量的队列用有界队列来缓存请求，防止任务无限堆积把内存打爆。对于延迟比较敏感的业务（下单、支付），我会倾向用更多的线程、更短的队列，超出能力就快速拒绝。而已吞吐为主的异步任务（异步日志），则可以适当增大队列，让任务排队慢慢处理。

第三步补充上合适的`keepAliveTime`、自定义`ThreadFactory`给线程取不同的名字来区分不同业务，已经符合业务需求的拒绝策略，比对对核心业务可抛异常报警，非核心业务可以用`CallerRunsPolicy`做削峰处理。

#### 线程池的核心线程会被回收吗？

`ThreadPoolExecutor`默认不会回收核心线程，即使它们已经空闲，这是为了减少创建线程的开销，因为核心线程通常是要长期保持活跃。但是如果线程池使用用周期性使用的场景，且频率不高，可以考虑将`allowCoreThreadTimeout(boolean value)`方法参数设为true，这样就会回收空闲。

设置了核心线程存活时间的核心线程空闲时会处于`WAITING`状态，等待获取任务，如果等待时间超过了核心线程存活时间则会变为`TERMINATED`状态，没设置的会一直出去`WAITING`状态。

#### 线程池的拒绝策略有哪些？

`ThreadPoolExecutor.AbortPolicy`抛去`RejectedExecutionException`来拒绝新任务的处理

`ThreadPoolExecutor.CallerRunsPolicy`调用执行者自己的线程执行任务，如果线程已关闭就丢弃该任务。这种策略会降低新任务的提交速度，影响程序整体性能。

`ThreadPoolExecutor.DiscardPolicy`不处理新任务，直接丢。

`ThreadPoolExecutor.DiscardOldestPolicy`丢弃最早未处理的任务请求。

#### 线程池处理任务的流程了解吗？

当前运行的线程数小于核心线程数，则创建一个线程处理任务，大于等于时且等待队列没满，则将任务加入到等待队列中，如果等待队列已满且当前运行线程数小于最大线程数则创建线程处理任务，否则执行拒绝策略。

#### 线程池中的线程异常后，销毁还是复用？

使用execute提交的线程，如果这个异常没有在任务内捕获，线程会终止，线程池创建新线程替代，如果使用submit提交的线程，异常被封装在`Future`类这种，线程继续复用。

#### 如何给线程池命名？

1. 私用guava库的ThreadFactoryBuilder方法

2. 自己实现ThreadFactory

   ```java
   public final class NamingThreadFactory implements ThreadFactory{
       private final AtomicInteger threadNum = new AtomicInteger();
       private final String name;
       public NamingThreadFactory(String name){
           this.name=name;
       }
       @Override
       public Thead newThread(Runnable r){
           Thread t=new Thread(r);
           t.setName(name+'['+threadNum.incrementAndGet+']');
           return t;
       }
   }
   ```

---

### Future

#### Future是啥？

`Future<V>`：一个泛型接口，表示“一个将来才能拿到的计算结果”。有5个方法，get、get(timeout,unit)、cancel、isCancelled、isDone。

`Future`的局限性：

1. 编程模型是阻塞get，要么主动轮询isDone，或者调用get阻塞。不够链式，不容易写成链式异步调用
2. 不支持结果回调/组合，比如想实现任务A结束后接着跑任务B，再合任务C合并
3. 异常处理笨重，必须调用get

#### CompletableFuture 介绍

`CompletableFuture`实现了Future的接口，还实现了`CompletionStage`接口，从而不仅有Future的功能，还提供管理异步任务编排组合、函数式编程。

#### 一个任务需要依赖两外两个任务执行完之后在执行，怎么设计？

```java
CompletableFuture<Void> completableFuture1 = CompletableFuture.runAsync(()->{
            System.out.println("t1");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        });
        CompletableFuture<Void> completableFuture2 = CompletableFuture.runAsync(()->{
            System.out.println("t2");
            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {}
        });
        CompletableFuture<Void> completableFuture = CompletableFuture.allOf(completableFuture1, completableFuture2);
        completableFuture.thenRunAsync(()->{
            System.out.println("t3");
        });
Thread.sleep(3000);
```

#### 使用CompletableFuture的时候为什么要自定义线程池？

CompletableFuture默认使用全局共享的ForkJoinPool.commonPool()做为执行器，所有未指定的异步任务都会使用该线程池，但同时提交大量任务时，可能会导致资源竞争或线程饥饿，进而影响系统性能。

使用自定义线程池有几点好处：

1. 隔离性，不同任务分配独立的线程池
2. 资源控制，根据不同的任务类型调整线程池
3. 异常处理，通过自定义的ThreadFactory更好的处理线程中的异常情况

