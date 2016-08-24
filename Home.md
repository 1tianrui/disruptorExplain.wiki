####Disruptor

模式:  生产者消费者 

数据结构：

队列的目的是生产者和消费者数据交互的场所

所以该存储结构通常是满的或者是空的(生产者速度快 or 消费者速度快)

竞争点(共享的数据):

头指针，尾指针，数据量

这三个变量通常在一个缓冲行，所以一个失效会导致另两个失效


没有竞争=没有锁=非常快。

所有访问者都记录自己的序号的实现方式，允许多个生产者与多个消费者共享相同的数据结构。

在每个对象中都能跟踪序列号（ring buffer，claim Strategy，生产者和消费者），加上神奇的cache line padding，就意味着没有为伪共享和非预期的竞争。

环形buffer 没有首指针

循环覆盖

连续存储,缓存友好

避免重叠，对ringBuffer读写操作


从CPU到	大约需要的 CPU 周期	大约需要的时间

主存		                                  约60-80纳秒

QPI 总线传输                     		约20ns

L3 cache	约40-45 cycles,	约15ns

L2 cache	约10 cycles,	约3ns

L1 cache	约3-4 cycles,	约1ns

寄存器	1 cycle	

缓冲行：通常是64个字节

伪共享:两个变量存储在同一个缓冲行，两个线程并发修改，一个修改会导致另一个缓存失效，另一个重新拉取后修改又会导致第一个失效

内存屏障:可见性&执行顺序

volatile


(需要填充缓冲行，需要了解内存变量排序)
对于HotSpot JVM，所有对象都有两个字长的对象头。第一个字是由24位哈希码和8位标志位（如锁的状态或作为锁对象）组成的Mark Word。第二个字是对象所属类的引用。如果是数组对象还需要一个额外的字来存储数组的长度。每个对象的起始地址都对齐于8字节以提高性能。因此当封装对象的时候为了高效率，对象字段声明的顺序会被重排序成下列基于字节大小的顺序：

doubles (8) 和 longs (8)
ints (4) 和 floats (4)
shorts (2) 和 chars (2)
booleans (1) 和 bytes (1)
references (4/8)
<子类字段重复上述顺序>


ringBuffer 10个槽  ，随便定义的数字


消费者通过 ConsumerBarrier对象(这个对象由RingBuffer创建，并代表消费者与RingBuffer交互)

消费者需要知道它要访问的序列号
consumerBarrier.waitFor()
waitStrategy()

消费者对节点的唯一操作是读而不是写，因此不需要加锁(会被覆盖么)


写操作:不重叠，如何通知消费者，生产者一端批处理，多个生产者协调

RingBuffer 提供了一个ProducerBarrier对象来让生产者写入RingBuffer

写入的过程涉及两阶段提交：

1.申请下一个节点

2.写完commit

producerBarrier.nextEntry()获得对象


ConsumerTrackingProducerBarrier保存消费者列表，确认读到哪里避免重合
Disruptor由消费者通知处理到了哪一个序列号,而不是RingBuffer

自旋等待


写入流程:
申请序列号，写入，commit,ProducerBarrier等待RingBuffer游标追上当前位置(序列号前一个)，然后通过ProduecerBarrier更新序列号，ProducerBarrier通知消费者有新内容(ConsumerBarrier的 waitStrategy)


ProducerBarrier批量写入(有这个场景)

ProducerBarrier通过C laimStrategy获取游标


源码阅读

Sequence（同步）

>追踪ring buffer porgress,，事件处理器


内存屏障指令仅仅直接控制Cpu和其缓存之间的关系.

内存屏障种类

loadload 屏障
序列: load 1 loadload  laod 2
确保load1要读入的数据要能在被load2和后续读入操作之前读入


loadStore屏障
序列 load1 loadstore store2
确保laod1de 数据在被store2或者后续指令刷新前获取

storelaoad屏障

序列: store1  storeload load2

确保store1的数据在被load2和后续load指令读取之前其他处理器可见

RingBuffer重要的变量:

当前处理到最小Entry的序列号

事件处理者最近申请的一个序列号(最大)


SequenceBarrier 追踪事件发布者的cursor，各自独立的事件处理者的sequence

sequence 是一个序列号

sequencer   保存生产者和消费者的序列号，协调生产者和消费者

SingleProducerSequencer 对应着一个事件发布者


Sequencer代表生产者，并由他创造barrrier代表消费者(并持有生产者的引用)



RingBuffer 入口

创建(单个或者多个)生产者和消费者

事件发布

SingleProducerSequencer.next()

获取下一个待发布的序列号

put()
>1.数据放入buffer

>2.发布序列号----->Sequencer.publish

>       1.发布序列号

>        2. notify



事件处理
BatchEventProcessor

