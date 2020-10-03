# 补充：UNIX 提供的五种 I/O 模型

一般一个输入操作通常包含以下两个阶段：


1. **等待数据准备好**
   1. 等待数据从网络中到达
   1. 当等待的分组到达时，将它复制到内核中的某个缓冲区
2. **将数据从内核复制到进程**
   1. 将数据从内核中某个缓冲区复制到应用进程缓冲区



<a name="ftFfg"></a>
## 1. 五种 I/O 模型


UNIX 下可用的 I/O 模型有以下 5 种：


- 阻塞式 I/O
- 非阻塞式 I/O
- I/O 多路复用（select、poll、epoll）
- 信号驱动式 I/O
- 异步 I/O（POSIX 的 aio_ 系列函数）



<a name="537bfb4a"></a>
### 1.1 阻塞式 I/O

![image.png](https://cdn.nlark.com/yuque/0/2020/png/572215/1601720490181-d1fdfbfc-c83a-4227-b84a-e6ab34070c6d.png#align=left&display=inline&height=323&margin=%5Bobject%20Object%5D&name=image.png&originHeight=646&originWidth=1184&size=216488&status=done&style=none&width=592)

<a name="BCM1F"></a>

### 1.2 非阻塞式 I/O

![image.png](https://cdn.nlark.com/yuque/0/2020/png/572215/1601720508996-5ddbacac-a0dd-4f54-893b-018ea3ab958b.png#align=left&display=inline&height=319&margin=%5Bobject%20Object%5D&name=image.png&originHeight=638&originWidth=1168&size=298295&status=done&style=none&width=584)


<a name="WLNer"></a>
### 1.3 I/O 多路复用
![image.png](https://cdn.nlark.com/yuque/0/2020/png/572215/1601720522652-591f690a-65f3-486d-86fe-be7bc029b793.png#align=left&display=inline&height=294&margin=%5Bobject%20Object%5D&name=image.png&originHeight=588&originWidth=1128&size=286725&status=done&style=none&width=564)

通过调用 select/poll/epoll/pselect 实现，应用进程会不会阻塞在真正的 I/O 系统调用上，而是阻塞在这些 4 个系统调用上。


相较于阻塞式 I/O，使用 select 需要两个而非单个系统调用，它的优势在于可以用较少的资源，等待多个描述符就绪。


<a name="K50UQ"></a>
### 1.4 信号驱动式 I/O
![image.png](https://cdn.nlark.com/yuque/0/2020/png/572215/1601720531330-d5b73e23-b657-4496-a8b9-aed8707820b7.png#align=left&display=inline&height=379&margin=%5Bobject%20Object%5D&name=image.png&originHeight=758&originWidth=1192&size=210454&status=done&style=none&width=596)


<a name="T36SX"></a>
### 1.5 异步 I/O
![image.png](https://cdn.nlark.com/yuque/0/2020/png/572215/1601720542118-5ef50afa-66cc-46ae-b16a-732ec83f41de.png#align=left&display=inline&height=370&margin=%5Bobject%20Object%5D&name=image.png&originHeight=740&originWidth=1176&size=213414&status=done&style=none&width=588)


这些异步函数的工作机制：

- 告知内核启动某个操作，并让内核在整个操作完成后再通知应用进程，这个完成包括了将数据从内核缓冲区复制到应用进程缓冲区的过程
- 与信号驱动式 I/O 的区别在于，**信号驱动式 I/O** 是由内核通知我们 **何时可以启动一个 I/O 操作**，而异步 I/O 是由内核通知我们 **I/O 操作何时完成**

**
<a name="y2Bo9"></a>
### 1.6 同步 I/O、异步 I/O 对比


POSIX 定义如下：


- 同步 I/O：导致请求进程阻塞，直到 I/O 操作完成
- 异步 I/O：不导致请求进程阻塞



也就是说，上面 5 种模型中，只有第 5 种异步 I/O 是异步 I/O 模型，其他 4 种的都是同步 I/O 模型，因为它们在进行真正的 I/O 操作（recvfrom）时，会阻塞进程。

<a name="1.7"></a>
### 1.7 关于 I/O 模型的比喻


生活场景：我们去饭店吃饭时，有以下几种打饭模式：


- 食堂排队打饭模式：排队在窗口，打好才走；
- 点单、等待被叫模式：等待被叫，好了自己去端；
- 包厢模式：点单后菜直接被端上桌。



类比：


- 饭店 -> 服务器
- 饭菜-> 数据
- 饭菜好了-> 数据就绪
- 端菜 /送菜 -> 数据读取



JDK I/O 模式类比：

| 排队打饭模式 | BIO（阻塞 I/O） | JDK1.4 之前 |
| --- | --- | --- |
| 点单、等待被叫模式 | NIO（非阻塞 I/O） | JDK1.4（2002年，java.nio包） |
| 包厢模式 | AIO（异步 I/O） | JDK1.7（2011年） |



阻塞与非阻塞类比：


- 菜没好，要不要死等 -> 数据就绪前要不要等待?
- 阻塞：没有数据传过来时，读会阻塞直到有数据;缓冲区满时，写操作也会阻塞。 非阻塞遇到这些情况，都是直接返回。



同步与异步类比：


- 菜好了，谁端 -> 数据就绪后，数据操作谁完成？
- 数据就绪后需要自己去读是同步，数据就绪直接读好再回调给程序是异步。



<a name="PAoad"></a>
## 2. UNIX 如何支持 I/O 多路复用


如何支持？肯定是有一些系统调用函数，既然是函数，我们关心其实就有3点：

1. 函数名是啥
   1. select
   1. poll
   1. epoll
2. 函数的入参
   1. 需要监听的描述符有哪些
   1. timeout
3. 函数的返回结果
   1. 有就绪描述符：就绪描述符的个数
   1. 超时：0
   1. 出错：-1



<a name="zoYZd"></a>
### 2.1 `select` 函数


<a name="IZrtO"></a>
#### 2.1.1 函数定义
```c
#include <sys/select.h>
#include <sys/time.h>

/**
 * maxfdp1: 待测试的描述符个数，它的值为最大描述符+1，比如需要监控0,4,5，那么maxfdp1的值应设置为6
 * readset: 把需要内核测试的描述符分为了三类：读,写,异常，如果对某一条件不感兴趣，可以传个null
 * writeset: 
 * exceptset: 
 * timeout: 告知内核等待任一指定描述符就绪可花的时间（毫秒）
 * @return: 有就绪描述符：就绪描述符的个数，超时：0，出错：-1
 */
int select(int maxfdp1, 
           fd_set *readset, fd_set *writeset, fd_set *exceptset, 
           const struct timeval *timeout);
```
> **Tips：**将 readset、writeset、exceptset 三个参数都传 null，即可实现比 Unix 的 sleep 函数更精确的定时器（sleep 只能支持到秒，这个可以支持微秒）

**
select 函数返回后，它会通过返回的 int 值，告诉你在指定的 timeout 内，有没有描述符已经就绪了，如果这个值大于 0，说明有描述符已经准备好了，select 会通过修改 readset/writeset/exceptset 所指向的描述符集，来告诉我们哪些描述符准备好了。未就绪的描述符在描述符集中的对应位置在返回时会被请为 0，所以每次重新调用 select 时，要记得把描述符集中我们关心的位置置为 1。


<a name="OKYpx"></a>
#### 2.1.2 maxfdp1 的作用


maxfdp1 这个参数的意义其实蛮奇怪的，这么奇怪其实是出于效率上的考虑的，**它的意义在于：告诉内核哪些描述符需要在进程和内核之间进行复制，通过不复制哪些总是为0的描述符来提高效率。**


这是因为，在 select 函数中，readset、writeset、exceptset这三个描述符集的大小是固定的（一般是 1024），它们都有表示大量描述符的空间，对于大多数程序而言，需要监控的描述符数量不会很多，通过 maxfdp1，我们指定了从 maxfdp1 至 1024 的描述符都不需要复制，从而达到提高效率的目的。


<a name="qq1Bd"></a>
#### 2.1.3 select 函数的问题


select 函数一个最大的缺陷是：它能监控的描述符个数是存在最大数量限制的，一般是 1024 个，虽然这个缺陷可以通过使用 poll 代替 select 来解决，但是这本质上还是一个性能问题，毕竟每次需要遍历一个长度超过 1024 的数组来获取就绪的描述符集还是比较慢的。


所以当需要监控的描述符集数量很大时，还是乖乖用 epoll 吧~


<a name="LDrRU"></a>
### 2.2 `poll` 函数


<a name="UoQUm"></a>
#### 2.2.1 函数定义
```c
#include <sys/poll.h>

/**
 * fdarray: 指向描述符表结构数组的第一个指针
 * nfds:	fdarray中的元素个数
 * timeout:	（毫秒）
 * @return: 有就绪描述符：就绪描述符的个数（revents成员值非0的描述符个数），超时：0，出错：-1
 */
int poll(struct pollfd *fdarray, unsigned long nfds, int timeout);
```
struct pollfd 定义：
```c
struct polldf {
	int 	fd;				/* descriptor to check */
    short	events;			/* events of interest on fd，指定测试的条件 */
    short	revents;		/* events that occurred on fd，该描述符的状态 */
}
```


<a name="jLguJ"></a>
#### 2.2.2 poll 是如何解决最大描述符个数限制的？


之前看有的文章说 poll 用的数据结构是链表，其实不是的，poll 是在调用的时候，让调用者自己指定描述符数组的大小，而不是系统默认设置为 1024。


<a name="6DZaY"></a>
### 2.3 `epoll` 函数


epoll，全名叫 eventpoll，是 select 和 poll 的增强版本。


<a name="bR59c"></a>
#### 2.3.1 系统函数定义
```c
/**
 * 用来创建一个epoll描述符。 
 *
 * 它需要传入一个size，给内核最初分配的空间大小一个建议，然后系统会在内核中分配一个空间来存放事件表，
 * 并返回一个epoll 描述符，用来操作这个事件表。
 */
int epoll_create(int size);
int epoll_create1(int flags);

/**
 * epoll的事件注册函数，用来增、删、改内核中的事件表。
 *
 * epfd: 	epoll_create()的返回值
 * op:   	表示动作，EPOLL_CTL_ADD（增），EPOLL_CTL_DEL（删），EPOLL_CTL_MOD（改）
 * fd:   	需要监听的fd
 * event: 	告诉内核需要监听什么事件
 */
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event); 

/**
 * 收集在epoll监控的事件中已经发生的事件，用处和Java里的Selector#select()差不多。
 * 
 * epfd: 		epoll_create()的返回值
 * events: 		分配好的epoll_event结构体数组，epoll将会把发生的事件赋值到
 *				events数组中，events不可以是空指针，内核只负责把数据复制到
 *				这个events数组中，不会去帮助我们在用户态中分配内存
 * maxevents: 	告诉内核这个events有多大，不能大于创建epoll_create()时的size
 * timeout: 	超时时间（毫秒，0会立即返回，-1将不确定，也有说法说是永久阻塞）
 * @return: 	调用成功，返回对应I/O上已准备好的文件描述符数目，返回0表示已超时
 */
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```
struct epoll_event 定义：
```c
struct epoll_event
{
    uint32_t     events;      /* Epoll events */
    epoll_data_t data;        /* User data variable */
};
typedef union epoll_data
{
    void        *ptr;
    int          fd;
    uint32_t     u32;
    uint64_t     u64;
} epoll_data_t;
```


<a name="PxrfC"></a>
#### 2.3.2 epoll 工作原理


- epoll 为每个文件描述符指定了一个回调函数，调用 epoll_ctl 时，就是注册了一个事件：在集合中放入文件描述符以及事件数据，并且加上一个回调函数。
- 一旦文件描述符上的对应事件发生，就会调用回调函数，这个函数会把这个文件描述符加入到就绪队列上。
- 此时，当你调用 epoll_wait 时，它只是在查看上面就绪队列上是否有内容，有的话就返回给你的程序，不需要像 select 和 poll 那样把所有在监视的文件描述符遍历一遍，只是看看就绪队列是否为空而已。



<a name="800629ad"></a>
#### 2.3.3 epoll 和 select 的区别


- epoll 监听的 fd 集合是常驻内核的，它有 3 个系统调用（epoll_create, epoll_ctl, epoll_wait），通过 epoll_wait 可以多次监听这个 fd 集合，只返回准备好那些 fd。
- select 只有一个系统调用，每次都要将监听的 fd 集合从用户态传到内核，有被监听的事件发生时，返回整个集合。
- 也就是说，epoll 返回的是可用的 fd 子集，而 select 返回的是全部 fd，具体哪些可用需要用户遍历判断。
- 但是，**epoll 的性能并不是一定高于 select 的**，当被监听的 fd 集合数量较少且 fd IO 很繁忙时，select 在性能上有优势。
   - 在高并发，但连接活跃度不是很高时，epoll 优于 select，如网站连接；
   - 在并发性不高（被监听的 fd 集合数量较少），但连接很活跃时（fd IO 很繁忙），select 优于 epoll，如游戏连接。





