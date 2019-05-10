### GCD简介

GCD中两个核心概念：任务和队列。

**任务**：就是执行操作的意思，换句话说就是你在线程中执行的那段代码。在GCD中是放在block中的。

执行任务有两种方式：**同步执行**和**异步执行**。两者的主要区别是：是否具备开启新线程的能力。

* 同步执行（sync）：只能在当前线程中执行任务，不具备开启新线程的能

* 异步执行（async）：可以在新的线程中执行任务，具备开启新线程的能力

**队列**：这里的队列指任务队列，即用来存放任务的队列。队列是一种特殊的线性表，采用FIFO（先进先出）的原则，即新任务总是被插入到队列的末尾，而读取任务的时候总是从队列的头部开始读取。每读取一个任务，则从队列中释放一个任务。在GCD中有两种队列：**串行队列**和**并行队列**。

* 并行队列（Concurrent Dispatch Queue）：可以让多个任务并行（同时）执行（自动开启多个线程同时执行任务） 并行功能只有在异步（dispatch\_async）函数下才有效

* 串行队列（Serial Dispatch Queue）：让任务一个接着一个地执行（一个任务执行完毕后，再执行下一个任务）

### 队列的创建方法

`可以使用dispatch_queue_create来创建对象，需要传入两个参数，第一个参数表示队列的唯一标识符，用于DEBUG，可为空；第二个参数用来识别是串行队列还是并行队列。DISPATCH_QUEUE_SERIAL表示串行队列，DISPATCH_QUEUE_CONCURRENT表示并行队列。`

```cpp
// 串行队列的创建方法
dispatch_queue_t queue= dispatch_queue_create("test.queue", DISPATCH_QUEUE_SERIAL);
// 并行队列的创建方法
dispatch_queue_t queue= dispatch_queue_create("test.queue", DISPATCH_QUEUE_CONCURRENT);
```

`对于并行队列，还可以使用dispatch_get_global_queue来创建全局并行队列。GCD默认提供了全局的并行队列，需要传入两个参数。第一个参数表示队列优先级，一般用DISPATCH_QUEUE_PRIORITY_DEFAULT。第二个参数暂时没用，用0即可。`

### 任务的创建方法

```cpp
// 同步执行任务创建方法
dispatch_sync(queue, ^{
    NSLog(@"%@",[NSThread currentThread]);    // 这里放任务代码
});
// 异步执行任务创建方法
dispatch_async(queue, ^{
    NSLog(@"%@",[NSThread currentThread]);    // 这里放任务代码
});
```

虽然使用GCD只需两步，但是既然我们有两种队列，两种任务执行方式，那么我们就有了四种不同的组合方式。这四种不同的组合方式是：

* 并行队列 + 同步执行

* 并行队列 + 异步执行

* 串行队列 + 同步执行

* 串行队列 + 异步执行

* 主队列 + 同步执行

* 主队列 + 异步执行

|  | 并行队列 | 串行队列	 | 主队列 |
| :--- | :--- | :--- | :--- |
| 同步\(sync\) | 没有开启新线程，串行执行任务 | 没有开启新线程，串行执行任务 | 没有开启新线程，串行执行任务 |
| 异步\(async\) | 有开启新线程，并行执行任务 | 有开启新线程\(1条\)，串行执行任务 | 没有开启新线程，串行执行任务 |

  




