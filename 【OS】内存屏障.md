我们编写的源代码需要经过编译器转换成机器指令，最后由 CPU 执行这些指令。编译器作为一个“翻译官”，并不会老老实实地逐条翻译，而是会对我们的代码按照自己的“想法”进行调整和重组。CPU 作为一个执行部件，对交给它的指令也不会规规矩矩的逐条执行，而是会重新排序之后执行。

这么“不尊重”我们的代码顺序，它们有权利这么做吗？它们有，因为它们高举的是“为效率优化”的大旗，一切都是为了你编写的代码能更快地执行，就像小时候某些家长常说的“都是为了你好”。

为了我好我就一定能好么，那可不一定，因为他们虽然经验丰富，但毕竟没有我自己对自己的了解那么深。编译器和 CPU 固然厉害，但它们都有个局限：无法理解代码执行的上下文联系。它们都只能假定一段代码是在单线程的环境下运行，因此它们做出的优化在面对多核多线程的环境时，反而优化出意料之外的结果。

例如：



// thread 1

while(!ok);

do(x);



// thread 2

x = 42;

ok = 1;



ok初始化为0，线程1等待ok被设置为1后执行do函数。假如线程2对内存的写操作乱序执行 ，也就是x赋值晚于ok赋值完成，那么do函数接受的实参很有可能出乎开发者的意料，不为42。



**编译器 和CPU 都可能引起内存乱序访问 ：**

**编译时，编译器优化进行指令重排而导致内存乱序访问；**

**运行时，多CPU间交互引入内存乱序访问。**


因此引入内存屏障来避免上述问题的出现。内存屏障能让CPU或者编译器在内存访问上有序 。一个内存屏障之前的内存访问操作必定先于其之后的完成。内存屏障包括两类：编译器屏障 和CPU内存屏障 。


**Compiler Barriers**

对编译器的优化我们可以使用 compiler barrier，比如大家熟知的 "volatile"，就可以让编译器生成的代码，每次都从内存重新读取变量的值，而不是用寄存器中暂存的值。因为在多线程环境中，不会被当前线程修改的变量，可能会被其他的线程修改，从内存读才可靠。

Linux 中设置 compiler barrier 的函数是 barrier()，它对应 gcc 的实现是这样的（定义在include/linux/compiler-gcc.h）：

_/* The "volatile" is due to gcc bugs */#define barrier() __asm__ __volatile__("": : :"memory")_

这是一个内嵌汇编，里是一个空的指令，空的指令怎么发挥作用？

它其实利用了末尾 clobber list 里的 "memory"，clober list 是 gcc 和 gas (GNU Assembler) 的接口，用于 gas 通知 gcc 它对寄存器和 memory 的修改情况。

这里的 "memory" 就是告知 gcc，在汇编代码中，我修改了内存中的内容，之前的 C 代码块和之后的 C 代码块看到的内存是不一样的，对内存的访问不能依赖于嵌入汇编之前的 C 代码块中寄存器的内容，所以乖乖地重新从内存读数据吧。



**Memory Barriers**

CPU 的 reorder 优化会导致指令的内存访问顺序与我们程序设定的顺序 (program order) 不一致，如果我们不希望 CPU 对一段指令进行 reorder，就需要使用 memory barrier。

以 ARM 为例，加上 memory barrier 的效果是这样的：

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/168b248b-0246-4ca1-8595-f4d3da61b29b)


正如它的名字所言，"barrier" 就像一个栅栏一样，隔开了在它前面和后面的指令。对于在它前面的指令，只要没有违反当前 CPU 的 memory order 的规则，该可以调换还是可以调换，对于在它后面的指令，同样如此。但是，"barrier" 后面的指令无论如何也别想跑到 "barrier" 前面的指令那里去“掺和一脚”。

Memory barriers 在约束 CPU 行为的同时，也约束了编译器的行为，CPU 都不敢 reorder，编译器就更别想了，可以理解为 memory barrier 里隐含了 compiler barrier 的语义。

看起来 ARM 这种“天马行空”的风格是很需要 memory barrier 来约束一下的，ARM 中设置 memory barrier的指令是 [DMB/DSB/ISB](https://link.zhihu.com/?target=https%3A//community.arm.com/developer/ip-products/processors/b/processors-ip-blog/posts/memory-access-ordering-part-3---memory-access-ordering-in-the-arm-architecture)。

以 Inner Shareable (IS) 为例，使用 "DSB" 指令加上 "ISH"，可防止所有 load 指令和 store 指令的 reorder（full memory reorder）。如果只想防止 "L-L" 和 "L-S" 之间的 reorder（read memory barrier），应该使用 "ISHLD"。如果只想防止 "S-S" 之间的乱序（write memory barrier），则应该使用 "ISHST"。ARM用上 "ISHLD+ISHST" 的效果，就等同于 x86 默认的 order 强度。

![image](https://github.com/SmallRunPig/WiKi/assets/138548373/a7de0d49-f2b5-4de7-bf4d-31c20d890b9e)


x86 中用于设置 "full memory barrier" 的指令是 fence，根据 x86 默认的 order 强度，按理只需要防止 "S-L" 这种情况的 reorder 才需要。但前面讲过，x86 的 order 强度是可以调整的，所以它还是提供了设置 "write memory barrier" 的 sfence 指令和设置 "read memory barrier" 的 lfence 指令。如果我们不确定现在的 order强度，为了保险起见，应该都假定是 weaker 一些的。

看起来 ARM 用于设置 memory barrier 的指令体系比 x86 还复杂一些，要知道，x86 可是 CISC 架构的，而ARM 是 RISC 架构（虽然不像 MIPS 那么纯粹），但这里 ARM 比 x86 还 "complex"。因为 ARM 是 weak order 嘛，它需要加的 memory barrier 自然比 strong order 的 x86 要多。order 强度不够，只能靠 barrier 来补偿。

Linux 中提供设置 full/write/read memory barrier 的 API 有两套，一套是 mb(), wmb() 和 rwb()，以 v5.4 内核为例，其基于 ARM64 的实现位于 "arch/arm64/include/asm/barrier.h"，使用的是 "dsb" 指令：

_#define mb()_

_dsb(sy)#define rmb()_

_dsb(ld)#define wmb()_

_dsb(st)#define dsb(opt)	asm volatile("dsb " #opt : : : "memory")_

基于 x86-64 的实现位于 "arch/x86/include/asm/barrier.h"：

_#define mb()	asm volatile("mfence":::"memory")_

_#define rmb()	asm volatile("lfence":::"memory")_

_#define wmb()	asm volatile("sfence" ::: "memory")_

另一套是 smp_mb(), smp_wmb() 和 smp_rwb()。在 UP 系统中，它们会退化为 compiler barrier，在 SMP 系统中，若为 x86-64，则基本等同于 mb() 家族（参考 v4.15 的这个 [commit](https://link.zhihu.com/?target=https%3A//github.com/torvalds/linux/commit/450cbdd0125cfa5d7bbf9e2a6b6961cc48d29730)）：

_#ifdef CONFIG_SMP#define smp_mb()	__smp_mb()_

_#else #define smp_mb()	barrier()#endif#define __smp_mb() asm volatile("lock; addl ,-4(%%rsp)" ::: "memory", "cc")_

若为 ARM64，则实现为 "dmb" 指令，与 mb() 系列略有差异。

mb() 被称为 mandatory barrier，其优势是可以防止 normal memory 和 MMIO (device memory) 之间的访问顺序 reorder，但它对 UP 和 SMP 都有额外的开销，所以（如果你确信自己有这种驾驭能力的话），在使用 smp_mb() 就可以达到目的时，应避免使用 mb()。



**应用场景**


**1.Cache一致性**


内存屏障解决的只是顺序一致性的问题，不解决Cache一致性的问题，但在某种程度保证了Cache强一致性的问题。

参考：https://cloud.tencent.com/developer/news/386937



**2.同步机制**

Mutex锁（隐式包含了内存屏障）等



**3.无锁数据结构**

Linux kfifo、 无锁循环队列等



参考来源：
https://developer.aliyun.com/article/87949

https://zhuanlan.zhihu.com/p/96001570

https://cloud.tencent.com/developer/news/386937