[参考](https://juejin.cn/post/6875325172249788429)
# 前言
先上一张channel布局图，channel的底层实际上并不复杂，没有用到很高深的知识，主要是围绕着一个环形队列和两个链表展开。相信你看完本篇文章一定能掌握channel的实现。

![image](https://user-images.githubusercontent.com/17873337/158539724-ba7f09fd-6058-4e82-bf21-22830f8ec9a4.png)

# channel简介

channel是一个类型管道，通过它可以在groutine之间发送和接收消息
go语言层面提供的groutine之间的通讯方式

在日常开发中，对于channel的使用应该不陌生了，但是了解了基本的使用后，你是否对它的底层实现很好奇呢，为什么它就能实现并发的groutine之间通信呢？带着这个好奇，让我们研究一下channel底层的源码实现吧！

# channel使用
下面是channel的最简单的用法：
`_package main_`
`_import "fmt"_`

`_func main() {_`
  `_c := make(chan int)_`
  `_go func() {_`
    `_// 发送数据到channel_`
    `_c <- 1_`
  `_}()_`
  `_// 从channel取出数据_`
  `_x := <- c_`
  `_close(c)_`
  `_fmt.Println(x)_`
`_}_`

# channel源码入口
channel使用的make、<- 等符号，在源码中没有对应的实现，而是通过编译器将相关符号翻译为底层实现。 使用以下命令将go源码翻译为汇编

_`go tool compile -N -l -S main.go>hello.s`_

查看部分带有CALL指令的核心内容如下：
_`0x0043 00067 (main.go:42) CALL  runtime.makechan(SB)`_
_`0x006a 00106 (main.go:44) CALL  runtime.newproc(SB)`_
_`0x008b 00139 (main.go:47) CALL  runtime.chanrecv1(SB)`_
_`0x0032 00050 (main.go:45) CALL  runtime.chansend1(SB)`_
_`0x00a3 00163 (main.go:48) CALL  runtime.closechan(SB)`_

可以猜测对应关系：

make(chan int)对应：runtime.makechan函数
协程创建：runtime.newproc函数
ch <- 1 写数据语句对应：runtime.chansend1函数
x := <- ch 读数据语句对应：runtime.chanrecv1函数
close(c) 关闭通道语句对应：runtime.closechan函数

相关源码只需要到runtime包下，全局搜索就可以找到在文件runtime/chan.go下
_`func makechan(t *chantype, size int) *hchan {}`_
_`func chansend1(c *hchan, elem unsafe.Pointer) {}`_
_`func chanrecv1(c *hchan, elem unsafe.Pointer) {}`_
_`func closechan(c *hchan) {}`_

# 源码分析
上述三个函数都用到一个hchan类型的参数，它就是channel的核心数据结构，我们先分析hchan

在IDE中下断点调试时，也能看出chan的内部数据结构


位置：src/runtime/chan.go

# chan数据结构

channel内部数据结构是固定长度的双向循环列表
按顺利往里面写数据，写满之后又从0开始写
chan中的两个重要组件是buf和waitq，所有的行为和实现都是围绕着两个组件进行的

github上Go夜读提供的这个图片比较形象，直接引用过来。

_`type hchan struct {`_
  _`// 当前队列中总元素个数`_
  _`qcount   uint           // total data in the queue`_
  _`// 环形队列长度，即缓冲区大小（申明channel时指定的大小）`_
  _`dataqsiz uint           // size of the circular queue`_
  _`// 环形队列指针`_
  _`buf      unsafe.Pointer // points to an array of dataqsiz elements`_
  _`// buf中每个元素的大小`_
  _`elemsize uint16`_
  _`// 当前通道是否处于关闭状态，创建通道时该字段为0，关闭时字段为1`_
  _`closed   uint32`_
  _`// 元素类型，用于传值过程的赋值`_
  _`elemtype *_type // element type`_
  _`// 环形缓冲区中已发送位置索引`_
  _`sendx    uint   // send index`_
  _`// 环形缓冲区中已接收位置索引`_
  _`recvx    uint   // receive index`_
  _`// 等待读消息的groutine队列`_
  _`recvq    waitq  // list of recv waiters`_
  _`// 等待写消息的groutine队列`_
  _`sendq    waitq  // list of send waiters`_
  _`// 互斥锁，为每个读写操作锁定通道（发送和接收必须互斥）`_
  _`lock mutex`_
_`}`_

_`// 等待读写的队列数据结构，保证先进先出`_
_`type waitq struct {`_
  _`first *sudog`_
  _`last  *sudog`_
_`}`_

# 创建channel
概述：
创建channel时，可以往channel中放入不同类型的数据，不同类型数据占用的空间大小也是不一样的，这决定了hchan和hchan中的buf字段需要开辟多大的存储空间。在go的源码中对不同的情况做不同的处理。包括三种情况：

总体的原则是：总内存大小 = hchan需要的内存大小 + 元素需要的内存大小


队列为空或元素大小为0：只需要开辟的内存空间为hchan本身的大小
元素不是指针类型：需要开辟的内存空间=hchan本身大小+每个元素的大小*申请的队列长度
元素是指针类型：这种情况下buf需要单独开辟空间，buf占用内存大小为每个元素的大小*申请的队列长度

输入：

chantype：channel的类型
size：channel大小

输出：

创建好的hchan对象

核心流程：

各种参数校验
数据赋值
创建缓冲区存储空间（区分元素为空、元素有指针、元素无指针三种情况）

![image](https://user-images.githubusercontent.com/17873337/158540680-01662497-b4c8-485d-bd81-fdf5705d507b.png)

_`// 对应的源码为 c := make(chan int, size)`_
_`// c := make(chan int) 这种情况下，size = 0`_
_`func makechan(t *chantype, size int) *hchan {`_
  _`elem := t.elem`_

  _`// 总共需要的buff大小 = channel中创建的这种元素类型的大小（elem.size）* size`_
  _`mem, overflow := math.MulUintptr(elem.size, uintptr(size))`_

  _`var c *hchan`_
  _`// 下面是为buf创建并分配存储空间`_
  _`switch {`_
  _`case mem == 0:`_
    _`// size为0，或者每个元素占用的大小为0`_
    _`// 这时为buf分配大小时，只需要分配hchan结构体本身占用的大小即可`_
    _`// hchanSize是一个常量，表示空的hchan需要占用的字节大小`_
    _`// hchanSize = unsafe.Sizeof(hchan{}) + uintptr(-int(unsafe.Sizeof(hchan{}))&(maxAlign-1))`_
    _`c = (*hchan)(mallocgc(hchanSize, nil, true))`_
    _`// raceaddr内部实现为：return unsafe.Pointer(&c.buf)`_
    _`c.buf = c.raceaddr()`_
  _`case elem.ptrdata == 0:`_
    _`// 如果队列中不存在指针，那么每个元素都需要被存储并占用空间，占用大小为前面乘法算出来的mem`_
    _`// 同时还要加上hchan本身占用的空间大小，加起来就是整个hchan占用的空间大小`_
    _`c = (*hchan)(mallocgc(hchanSize+mem, nil, true))`_
    _`// 把buf指针指向空的hchan占用空间大小的末尾`_
    _`c.buf = add(unsafe.Pointer(c), hchanSize)`_
  _`default:`_
    _`// Elements contain pointers.`_
    _`// 如果chan中的元素是指针类型的数据，为buf单独开辟mem大小的空间，用来保存所有的数据`_
    _`c = new(hchan)`_
    _`c.buf = mallocgc(mem, elem, true)`_
  _`}`_
  _`// 设置chan的总大小`_
  _`c.elemsize = uint16(elem.size)`_
  _`// 元素类型`_
  _`c.elemtype = elem`_
  _`// 环形队列的大小，即用户创建时设置的大小`_
  _`c.dataqsiz = uint(size)`_
  _`return c`_
_`}`_

# 发送数据到channel
概述：
发送数据到channel时，直观的理解是将数据放到chan的环形队列中，不过go做了一些优化：先判断是否有等待接收数据的groutine，如果有，直接将数据发给Groutine，唤醒groutine，就不放入队列中了。当然还有另外一种情况就是：队列如果满了，那就只能放到队列中等待，直到有数据被取走才能发送。
输入：

chan对象
要发送的数据
是否阻塞
回调函数

输出：无
核心逻辑：

如果recvq不为空，从recvq中取出一个等待接收数据的Groutine，将数据发送给该Groutine
如果recvq为空，才将数据放入buf中
如果buf已满，则将要发送的数据和当前的Groutine打包成Sudog对象放入sendq，并将groutine置为等待状态

# 有等待接收数据的groutine
![image](https://user-images.githubusercontent.com/17873337/158540873-de824294-90aa-4ea6-96f3-87c5d45e8651.png)

# 无等待接收数据的groutine，环形队列未满
![image](https://user-images.githubusercontent.com/17873337/158541062-203f3ce4-1bea-432f-ba57-a56b07f622c2.png)

# 无等待接收数据的groutine，环形队列已满
![image](https://user-images.githubusercontent.com/17873337/158541195-8da5c227-3e65-463f-a9ef-9f810e9c48b3.png)

# 发送数据源码
_`// ep指向要发送数据的首地址`_
_`func chansend(c *hchan, ep unsafe.Pointer, block bool, callerpc uintptr) bool {`_

  _`// 先上锁`_
  _`lock(&c.lock)`_

  _`// 如果channel已经关闭，抛出错误`_
  _`// 下面这个错误经常会遇到，都是对channel使用不当报出来的`_
  _`if c.closed != 0 {`_
    _`unlock(&c.lock)`_
    _`panic(plainError("send on closed channel"))`_
  _`}`_

  _`// 从接收队列中取出元素，如果取到数据，就将数据传过去`_
  _`if sg := c.recvq.dequeue(); sg != nil {`_
    _`// 调用send方法，将值传过去`_
    _`send(c, sg, ep, func() { unlock(&c.lock) }, 3)`_
    _`return true`_
  _`}`_

  _`// 走到这里，说明没有等待接收数据的Groutine`_
  _`// 如果缓冲区没有满，直接将要发送的数据复制到缓冲区`_
  _`if c.qcount < c.dataqsiz {`_
    _`// c.sendx是已发送的索引位置，这个方法通过指针偏移找到索引位置`_
    _`// 相当于执行c.buf(c.sendx)`_
    _`qp := chanbuf(c, c.sendx)`_
    _`if raceenabled {`_
      _`raceacquire(qp)`_
      _`racerelease(qp)`_
    _`}`_

    _`// 复制数据，内部调用了memmove，是用汇编实现的`_
    _`// 通知接收方数据给你了，将接收方协程由等待状态改成可运行状态，`_
    _`// 将当前协程加入协程队列，等待被调度`_
    _`typedmemmove(c.elemtype, qp, ep)`_

    _`// 数据索引前移，如果到了末尾，又从0开始`_
    _`c.sendx++`_
    _`if c.sendx == c.dataqsiz {`_
      _`c.sendx = 0`_
    _`}`_

    _`// 元素个数加1，释放锁并返回`_
    _`c.qcount++`_
    _`unlock(&c.lock)`_
    _`return true`_
  _`}`_

  _`// 走到这里，说明缓冲区也写满了`_
  _`// 同步非阻塞的情况，直接返回`_
  _`if !block {`_
    _`unlock(&c.lock)`_
    _`return false`_
  _`}`_

  _`// 以下为同步阻塞的情况`_
  _`// 此时会将当前的Groutine以及要发送的数据放入到sendq队列中，并且切换出该Groutine`_
  _`gp := getg()`_
  _`mysg := acquireSudog()`_
  _`mysg.releasetime = 0`_
  _`if t0 != 0 {`_
    _`mysg.releasetime = -1`_
  _`}`_
  _`// No stack splits between assigning elem and enqueuing mysg`_
  _`// on gp.waiting where copystack can find it.`_
  _`mysg.elem = ep`_
  _`mysg.waitlink = nil`_
  _`mysg.g = gp`_
  _`mysg.isSelect = false`_
  _`mysg.c = c`_
  _`gp.waiting = mysg`_
  _`gp.param = nil`_

  _`// 将Groutine放入sendq队列`_
  _`c.sendq.enqueue(mysg)`_

  _`// Groutine转入 waiting 状态，gopark是调度相关的代码`_
  _`// 在用户看来，向channel发送数据的代码语句会阻塞`_
  _`gopark(chanparkcommit, unsafe.Pointer(&c.lock), waitReasonChanSend, traceEvGoBlockSend, 2)`_
  _`KeepAlive(ep)`_

  _`// G被唤醒`_
  _`if mysg != gp.waiting {`_
    _`throw("G waiting list is corrupted")`_
  _`}`_
  _`gp.waiting = nil`_
  _`gp.activeStackChans = false`_
  _`if gp.param == nil {`_
    _`if c.closed == 0 {`_
      _`throw("chansend: spurious wakeup")`_
    _`}`_
    _`panic(plainError("send on closed channel"))`_
  _`}`_
  _`gp.param = nil`_
  _`if mysg.releasetime > 0 {`_
    _`blockevent(mysg.releasetime-t0, 2)`_
  _`}`_
  _`mysg.c = nil`_

  _`// G被唤醒，状态改成可执行状态，从这里开始继续执行`_
  _`releaseSudog(mysg)`_
  _`return true`_
_`}`_

# send函数
_`// 要发送的数据ep，被拷贝到接收者sg中，之后sg被唤醒继续执行`_
_`func send(c *hchan, sg *sudog, ep unsafe.Pointer, unlockf func(), skip int) {`_

  _`// 拷贝数据`_
  _`if sg.elem != nil {`_
    _`sendDirect(c.elemtype, sg, ep)`_
    _`sg.elem = nil`_
  _`}`_
  _`gp := sg.g`_
  _`unlockf()`_
  _`gp.param = unsafe.Pointer(sg)`_
  _`if sg.releasetime != 0 {`_
    _`sg.releasetime = cputicks()`_
  _`}`_
  _`// 放入调度队列，等待被调度`_
  _`goready(gp, skip+1)`_
_`}`_

# 读取数据
概述：
从channel读取数据的流程和发送的类似，基本是发送操作的逆操作。
从channel读取数据时，不是直接去环形队列中去数据，而是先判断是否有等待发送数据的groutine，如果有，直接将groutine出队列，取出数据返回，并唤醒groutine。如果没有等待发送数据的groutine，再从环形队列中取数据。
输入：

chan对象
接收数据的指针
是否阻塞

输出：是否接收成功
核心逻辑：

如果有等待发送数据的groutine，从sendq中取出一个等待发送数据的Groutine，取出数据
如果没有等待的groutine，且环形队列中有数据，从队列中取出数据
如果没有等待的groutine，且环形队列中也没有数据，则阻塞该Groutine，并将groutine打包为sudogo加入到recevq等待队列中

# sendq中有等待的groutine读取数据
概述：
从channel读取数据的流程和发送的类似，基本是发送操作的逆操作。
从channel读取数据时，不是直接去环形队列中去数据，而是先判断是否有等待发送数据的groutine，如果有，直接将groutine出队列，取出数据返回，并唤醒groutine。如果没有等待发送数据的groutine，再从环形队列中取数据。
输入：

chan对象
接收数据的指针
是否阻塞

输出：是否接收成功
核心逻辑：

如果有等待发送数据的groutine，从sendq中取出一个等待发送数据的Groutine，取出数据
如果没有等待的groutine，且环形队列中有数据，从队列中取出数据
如果没有等待的groutine，且环形队列中也没有数据，则阻塞该Groutine，并将groutine打包为sudogo加入到recevq等待队列中

# sendq中有等待的groutine
![image](https://user-images.githubusercontent.com/17873337/158541647-830bceb1-11f0-48c8-9e07-cbb2aaaa1e5d.png)

# sendq中无等待的groutine，队列不为空
![image](https://user-images.githubusercontent.com/17873337/158541751-0c5bf28e-1d5f-40f0-bce8-77fdc556242e.png)

# sendq中无等待的groutine，队列为空
![image](https://user-images.githubusercontent.com/17873337/158541858-9fcf1648-8465-4458-86b8-f88d3bb9887b.png)

# 读取数据源码
_`func chanrecv(c *hchan, ep unsafe.Pointer, block bool) (selected, received bool) {`_

  _`// 上锁`_
  _`lock(&c.lock)`_
  _`// 优先从发送队列中取数据，如果有等待发送数据的groutine,直接从发送数据的协程中取出数据`_
  _`if sg := c.sendq.dequeue(); sg != nil {`_
    _`recv(c, sg, ep, func() { unlock(&c.lock) }, 3)`_
    _`return true, true`_
  _`}`_

  _`// chan环形队列中如果有有数据`_
  _`if c.qcount > 0 {`_
    _`// 从接收数据的索引出取出数据`_
    _`// 等价于 c.buf[c.recvx]`_
    _`qp := chanbuf(c, c.recvx)`_
    _`if raceenabled {`_
      _`raceacquire(qp)`_
      _`racerelease(qp)`_
    _`}`_
    _`// 将数据拷贝到接收数据的协程`_
    _`if ep != nil {`_
      _`typedmemmove(c.elemtype, ep, qp)`_
    _`}`_
    _`typedmemclr(c.elemtype, qp)`_
    _`// 接收数据的索引前移`_
    _`c.recvx++`_
    _`// 环形队列，如果到了末尾，再从0开始`_
    _`if c.recvx == c.dataqsiz {`_
      _`c.recvx = 0`_
    _`}`_
    _`// 发送数据的索引移动位置`_
    _`c.qcount--`_
    _`unlock(&c.lock)`_
    _`return true, true`_
  _`}`_

  _`// 同步非阻塞，协程直接返回`_
  _`if !block {`_
    _`unlock(&c.lock)`_
    _`return false, false`_
  _`}`_

  _`// 同步阻塞`_
  _`// 如果代码走到这，说明没有任何数据可以获取到，阻塞住协程，并加入channel的接收队列中`_
  _`gp := getg()`_
  _`mysg := acquireSudog()`_
  _`mysg.releasetime = 0`_
  _`if t0 != 0 {`_
    _`mysg.releasetime = -1`_
  _`}`_
  _`// No stack splits between assigning elem and enqueuing mysg`_
  _`// on gp.waiting where copystack can find it.`_
  _`mysg.elem = ep`_
  _`mysg.waitlink = nil`_
  _`gp.waiting = mysg`_
  _`mysg.g = gp`_
  _`mysg.isSelect = false`_
  _`mysg.c = c`_
  _`gp.param = nil`_

  _`// 添加到接收队列中`_
  _`c.recvq.enqueue(mysg)`_
  _`// 调度`_
  _`gopark(chanparkcommit, unsafe.Pointer(&c.lock), waitReasonChanReceive, traceEvGoBlockRecv, 2)`_

  _`// someone woke us up`_
  _`if mysg != gp.waiting {`_
    _`throw("G waiting list is corrupted")`_
  _`}`_
  _`gp.waiting = nil`_
  _`gp.activeStackChans = false`_
  _`if mysg.releasetime > 0 {`_
    _`blockevent(mysg.releasetime-t0, 2)`_
  _`}`_
  _`closed := gp.param == nil`_
  _`gp.param = nil`_
  _`mysg.c = nil`_

  _`// G被唤醒，从这里继续执行`_
  _`releaseSudog(mysg)`_
  _`return true, !closed`_
_`}`_


# 关闭channel
输入：channel

输出：无

核心流程：

设置关闭状态
唤醒所有等待读取chanel的协程
所有等待写入channel的协程，抛出异常
_`func closechan(c *hchan) {`_
  _`// channel为空，抛出异常`_
  _`if c == nil {`_
    _`panic(plainError("close of nil channel"))`_
  _`}`_

  _`// 上锁`_
  _`lock(&c.lock)`_

  _`// 如果channel已经被关闭，抛出异常`_
  _`if c.closed != 0 {`_
    _`unlock(&c.lock)`_
    _`panic(plainError("close of closed channel"))`_
  _`}`_

  _`// 设置关闭状态的值`_
  _`c.closed = 1`_

  _`// 申明一个存放g的list，把所有的groutine放进来`_
  _`// 目的是尽快释放锁，因为队列中可能还有数据需要处理，可能用到锁`_
  _`var glist gList`_

  _`// release all readers`_
  _`// 唤醒所有等待读取chanel数据的协程`_
  _`for {`_
    _`sg := c.recvq.dequeue()`_
    _`// 等待队列处理完毕，退出`_
    _`if sg == nil {`_
      _`break`_
    _`}`_
    _`if sg.elem != nil {`_
      _`typedmemclr(c.elemtype, sg.elem)`_
      _`sg.elem = nil`_
    _`}`_
    _`if sg.releasetime != 0 {`_
      _`sg.releasetime = cputicks()`_
    _`}`_
    _`gp := sg.g`_
    _`gp.param = nil`_
    _`if raceenabled {`_
      _`raceacquireg(gp, c.raceaddr())`_
    _`}`_
    _`// 加入临时队列`_
    _`glist.push(gp)`_
  _`}`_

  _`// release all writers (they will panic)`_
  _`// 处理所有要发送数据的协程，抛出异常`_
  _`for {`_
    _`sg := c.sendq.dequeue()`_
    _`if sg == nil {`_
      _`break`_
    _`}`_
    _`sg.elem = nil`_
    _`if sg.releasetime != 0 {`_
      _`sg.releasetime = cputicks()`_
    _`}`_
    _`gp := sg.g`_
    _`gp.param = nil`_
    _`if raceenabled {`_
      _`raceacquireg(gp, c.raceaddr())`_
    _`}`_
    _`// 加入临时队列`_
    _`glist.push(gp)`_
  _`}`_
  _`unlock(&c.lock)`_

  _`// Ready all Gs now that we've dropped the channel lock.`_
  _`// 处理临时队列中所有的groutine`_
  _`for !glist.empty() {`_
    _`gp := glist.pop()`_
    _`gp.schedlink = 0`_

    _`// 放入调度队列，等待被调度`_
    _`goready(gp, 3)`_
  _`}`_
_`}`_

# 总结
初次使用channel时，感觉很复杂也很神奇，带着这份好奇去研究底层的源码实现，看完之后才发现，它其实没有那么复杂，底层实现逻辑很清晰。本文通过图文并茂的方式整理了底层的逻辑，包括创建channel，发送数据，接收数据等。当然，里面还涉及到调度等知识，后面专门再整理一篇文章加以分析。
