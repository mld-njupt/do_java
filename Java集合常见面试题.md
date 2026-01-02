# Java集合常见面试题

**java中的集合是由两大接口派生而来的，一个是Collection接口用于存放单一元素，一个是Map接口主要用于存放键值对。**

### 说说List、Set、Queue、Map？

- List，存储的元素是按插入顺序有序的，可重复的
- Set，存储的元素是不可重复的
- Queue，按照特定的排队规则确定先后顺序，可重复的
- Map，用于存储键值对

---

### ArrayList和数组的区别？

- ArrayList长度是可变的，创建时不用指定长度；数组长度是固定的，创建时要确定长度。

- ArrayList可以使用泛型来确保类型安全，数组不可以。
- ArrayList只能存储对象，存储基本数据类型要使用其包装类型，数组都可以。
- ArrayList支持插入删除，数组不支持动态添加删除元素的功能。

---

### ArrayList插入和删除元素的时间复杂度？

1. **对于插入**
   - 从头插入，每个元素需要向后移动一位，O(n)
   - 从尾部插入，O(1)，当容量达到上限的时候，需要执行一次O(n)操作将原数组复制到更大的数组中
   - 从中间插入，插入位置后的元素都要往后移动一位，平均移动n/2个元素，O(n)
2. **对于删除**
   - 从头删除，每个元素向前移一位O(n)
   - 从尾删除，O(1)
   - 从指定位置删除，删除位置后的元素往前移动一位，平均移动n/2个元素，O(n)

---

### LinkedList插入和删除元素的时间复杂度？

- 头部/尾部的插入/删除，只需修改头尾指针即可，时间复杂度O(1)
- 指定位置插入删除，先找到指定位置，可以从头或尾指针触发,平均需要遍历n/4个元素，时间复杂度为O(n)

---

### ArrayList与LinkedList区别？

- ArrayList和LinkedList都是线程不安全的
- ArrayList底层是Object数组，LinkedList底层是双向链表
- 头尾删除时间复杂度不同，ArrayList可能会扩容导致复杂度为O(n)，其余都是O(1)。指定位置插入删除都是O(n)
- LinkedList不支持随机访问，而ArrayList可以快速随机访问，通过元素序号获取对象
- ArrayList空间浪费主要体现在结尾会预留一定空间，而LinkedList每一个元素都消耗更多的空间保存前驱后继。

---

### 集合中的fail-fast和fail-safe是什么？

- 快速失败：通过维护一个modCount记录修改次数，迭代器就通过比对预期修改次数expectedModCount和modCount是否一直来判断是否存在并发操作，从而实现快速失败，由此保证再异常时执行非必要代码。
- 安全失败：是指在面对意外情况也能恢复并继续运行，他在遍历时不会直接操作原集合，而是复制出一份内存快照进行操作，基于这个快照修改完之后，修改底层array变量指向的引用地址。

---

### ArrayBlockingQueue和LinkedBlockingQueue有什么区别？

二者是Java中阻塞队列的实现，他们都是线程安全。

- ArrayBlockingQueue是基于数组实现，LinkedBlockingQueue基于链表实现
- ArrayBlockingQueue是有界队列创建时需指定容量大小。LinkedBlockingQueue创建时不指定容量大小，默认是Integer.MAX_VALUE，也就是无界的，但也可以指定队列大小。
- ArrayBlockingQueue生产消费使用一把锁，LinkedBlockingQueue是锁分离的
- ArrayBlockingQueue需要提前分配数组内容，而LinkeBlockingQueue则是动态分配链表节点内存。

---

### HashMap和HashTable的区别？

- 线程安全：HashMap线程不安全，HashTable线程安全，其中大部分方法都通过synchronized修饰。因此HashMap的执行效率更高，省去了加锁解锁的开销。
- 默认初始容量和扩容机制不同：HashTable默认容量为11，之后每次扩容变成原来的2n+1；HashTable的默认容量为16，之后每次扩容变成原来的2倍。若指定了初始值，则HashTable会使用你的初始值，而HashMap会将其扩充为2的幂次方大小。
- HashMap中支持Null key和value，Null key只能有一个；HashTable不支持。
- 底层数据结构：Jdk1.8之后HashMap解决冲突有了比较大的变化，当链表长度大于8时将链表转化为红黑树，在转化前会检查当前数组长度是否小于64若小于则会先选择数组扩容而不是转换为红黑树。HashTable没有这样的机制。
- 哈希函数的实现：HashTable直接采用键的hashCode的值，HashMap对哈希值进行了高位和低位的混合扰动处理以减少冲突。

---

### HashMap和TreeMap区别？

**主要就是TreeMap额外实现了NavigableMap接口和SortMap接口**

SortMap接口：实现SortMap接口使得Map中的元素按键排序，默认是升序排序。

NavigableMap接口中的方法：这些方法的时间复杂度都是O(n)

1. 定向搜索：可以搜索Map中的键小于等于、大于等于、严格小于、严格大于最接近指定键的键值对
2. 子集视图：可以高效的创建原集合的子集视图，无需复制整个集合，往视图添加不在范围内的键会报错。
3. 逆序视图：descendingMap方法返回逆序视图
4. 边界操作：可以快捷访问或者删除编辑键值对。

---

### HashMap的底层实现

JDK1.8 之前 `HashMap` 底层是 **数组和链表** 结合在一起使用也就是 **链表散列**。相比于之前的版本， JDK1.8 之后在解决哈希冲突时有了较大的变化，当链表长度大于阈值（默认为 8）（将链表转换成红黑树前会判断，如果当前数组的长度小于 64，那么会选择先进行数组扩容，而不是转换为红黑树）时，将链表转化为红黑树。

---

### HashMap的长度为什么是2的幂次方？

1. 可以使用位运算快速计算桶下标，用(n-1)&hash代替模运算来计算桶下标，这样可以提高性能。
2. 在扩容时，可以通过判断(hash&oldCap)快速决定元素是否需要移动，从而避免重新计算。

---

### HashMap多线程导致死循环问题？

Jdk1.7之前的HashMap在多线程环境下扩容可能存在死循环问题，这是由于一个桶中有多个元素需要进行扩容时，多个线程同时对链表操作，头插法可能导致形成一个环形链表，进而使得查询元素操作陷入死循环。

---

### ConcurrentHashMap 线程安全的具体实现方式/底层具体实现

在Jdk1.7及以前，采用分段锁，ConcurrentHashMap核心思想是将数据分成一段一段的存储，然后给每一段数据配一把锁，当一个线程占用锁访问其中一个数据段时，其他段的数据也能被其他线程访问。核核心结构就是ConcurrentHashMap维护一个Segment数组，Segment继承自ReentrantLock（可重入锁，并发级别为16，理论上支持16个线程同时写入。Put操作根据key的hash值找到对应的段，然后加锁，操作完成后释放锁。get操作无需加锁，英文HashEntry中的value时volatile的，保证了可见性。

Jdk1.8之后，放弃Segment概念，采用Node数组+链表+红黑树的数据结构。并发控制改为CAS和synchronized。Node数组会直接存储数据，链表和红黑树来解决哈希冲突。Put操作时，判断初始化，如果Node数组为空，则通过CAS操作进行初始化；计算位置，利用key的hash值计算出在数组中的位置：

1. 如果该位置为空，则使用CAS尝试将新节点插入到该位置，如果失败则自旋重试；
2. 该位置正处于扩充状态，发现该位置节点的hash值为-1，说明正在扩容，当前线程或帮忙一起进行扩容。
3. 改位置有数据，使用synchronized锁住该位置的头节点，进行链表或红黑树的插入逻辑。

由此可见，1.8之后并发度会更高，因为Node数组长度可以大于16。

---

### ConcurrentHashMap和HashTable的主要区别？

- 底层数据结构，HashTable是数组+链表。ConcurrentHashMap，Jdk1.7及以前是分段数组+链表； Jdk1.8及之后是数组+链表/红黑树
- 实现线程安全的方式，ConcurrentHashMap详见上文，HashTable是使用synchronized来保证线程安全，并且是同一把锁，效率低下。

