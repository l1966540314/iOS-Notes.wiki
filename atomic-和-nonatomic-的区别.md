### atomic 和 nonatomic 的区别

* atomic和nonatomic用来决定编译器生成的getter和setter是否为原子操作。

* atomic 和 nonatomic 的区别在于，系统自动生成的 getter/setter 方法不一样。

* `atomic`的属性，系统生成的 getter/setter 会保证 get、set 操作的完整性，不受其他线程影响。比如，线程 A 的 getter 方法运行到一半，线程 B 调用了 setter：那么线程 A 的 getter 还是能得到一个完好无损的对象。可并不能保证线程安全。会保证 CPU 能在别的线程来访问这个属性之前，先执行完当前流程。速度不快，因为要保证操作整体完成。所有这些不同线程上的操作都将依次顺序执行——也就是说，如果一个线程正在执行 getter/setter，其他线程就得等待。因此，属性读/写安全的。如果有另一个线程 D 同时在调release。那可能就会crash，因为 release 不受 getter/setter 操作的限制。也就是说，这个属性只能说是读/写安全的，但并不是线程安全的，因为别的线程还能进行读写之外的其他操作。

* nonatomic如有两个线程访问同一个属性，会出现无法预料的结果、线程不安全、更快

### 代码解析

nonatomic

```cpp
//@property(nonatomic, retain) UITextField *userName;
//下为代码分解
//系统生成的代码如下：
- (UITextField *) userName {
    return userName;
}
- (void) setUserName:(UITextField *)userName_ 
{ 
    [userName_ retain];
    [userName release];
    userName = userName_;
}
```

而 atomic 版本的要复杂一些：

```cpp
//@property(retain) UITextField *userName;
//系统生成的代码如下：

- (UITextField *) userName {
    UITextField *retval = nil;
    @synchronized(self) {
        retval = [[userName retain] autorelease];
    }
    return retval;
}

- (void) setUserName:(UITextField *)userName_ {
    @synchronized(self) {
      [userName release];
      userName = [userName_ retain];
    }
}
```

`@synchronized 的作用是创建一个互斥锁，保证此时没有其它线程对self对象进行修改。这个是objective-c的一个锁定令牌，防止self对象在同一时间内被其它线程访问，起到线程的保护作用。`

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/575661-20160608233432402-183327842.png)

