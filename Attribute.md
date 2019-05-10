## Attribute

attribute是GNU的一种编译指令在声明的时候指定某种特性，能做多样化的错误检查和高级优化。在iOS的系统库里面会经常用到，例如:NS\_AVAILABLE\_IOS\(8\_0\)展开来就是\_\_attribute\_\_\(availability\(...\)\)。

#### 1、deprecated

用于在编译时会报过时警告（方法已经过时、方法太老）

```
- (void)method1:( NSString *)string __attribute__((deprecated("使用#method2")));
- (void)method12 DEPRECATED_ATTRIBUTE; //DEPRECATED_ATTRIBUTE是系统的宏->__attribute__((deprecated))
```

调用方法一时会警告，同时建议使用方法二

两个方法书写效果一致

#### 2、unavailable

告诉编译器方法不可用，如果使用了就会编译失败，提示错误。

```
@property (strong,nonatomic) id var1 NS_UNAVAILABLE;
- (void)method9 NS_UNAVAILABLE; //UNAVAILABLE_ATTRIBUTE ->__attribute__((unavailable))
- (void)method10 UNAVAILABLE_ATTRIBUTE;
- (void)method11 __attribute__((unavailable("不能用，不能用，不能用")));
```

#### 3、cleanup

主要作用于变量，当变量的作用域结束时，会调用指定的函数。

```
// 指定一个cleanup方法，注意入参是所修饰变量的地址，类型要一样
// 对于指向objc对象的指针(id *)，如果不强制声明__strong默认是__autoreleasing，造成类型不匹配
static void stringCleanUp(__strong NSString **string) {
    NSLog(@"%@", *string);
}
// 在某个方法中：
{
    __strong NSString *string __attribute__((cleanup(stringCleanUp))) = @"sunnyxx";
} // 当运行到这个作用域结束时，自动调用stringCleanUp
```

所谓作用域结束，包括大括号结束、return、goto、break、exception等各种情况。

当然，可以修饰的变量不止NSString，自定义Class或基本类型都是可以的：

```
// 自定义的Class
static void sarkCleanUp(__strong Sark **sark) {
    NSLog(@"%@", *sark);
}
__strong Sark *sark __attribute__((cleanup(sarkCleanUp))) = [Sark new];
// 基本类型
static void intCleanUp(NSInteger *integer) {
    NSLog(@"%d", *integer);
}
NSInteger integer __attribute__((cleanup(intCleanUp))) = 1;
```

假如一个作用域内有若干个cleanup的变量，他们的调用顺序是先入后出的栈式顺序；

而且，cleanup是先于这个对象的dealloc调用的。

既然\_\_attribute\_\_\(\(cleanup\(...\)\)\)可以用来修饰变量，block当然也是其中之一，写一个block的cleanup函数非常有趣：

    // void(^block)(void)的指针是void(^*block)(void)
    static void blockCleanUp(__strong void(^*block)(void)) {
        (*block)();
    }

    {
       // 加了个`unused`的attribute用来消除`unused variable`的warning
        __strong void(^block)(void) __attribute__((cleanup(blockCleanUp), unused)) = ^{
            NSLog(@"I'm dying...");
        };
    } // 这里输出"I'm dying..."

#### 4、availability

这个参数是指定变量（方法）的使用版本范围

```
NS_DEPRECATED_IOS(2_0, 3_0)
     
#define NS_DEPRECATED_IOS(_iosIntro, _iosDep, ...) CF_DEPRECATED_IOS(_iosIntro, _iosDep, __VA_ARGS__)

#define CF_DEPRECATED_IOS(_iosIntro, _iosDep, ...) __attribute__((availability(ios,introduced=_iosIntro,deprecated=_iosDep,message="" __VA_ARGS__)))

//__attribute__((availability(ios,introduced=2_0,deprecated=3_0,message="" __VA_ARGS__)))
```

availability属性是一个以逗号为分隔的参数列表，以平台的名称开始，包含一些放在附加信息里的一些里程碑式的声明。

introduced：第一次出现的版本。

deprecated：声明要废弃的版本，意味着用户要迁移为其他API

obsoleted： 声明移除的版本，意味着完全移除，再也不能使用它

unavailable：在这些平台都不可用

message 一些关于废弃和移除的信息

属性支持的平台：iOS , macosx\(我看了一下系统的宏，现在有swift关键字了\)

```
- (void)method4 NS_DEPRECATED_IOS(2_0, 3_0,"不推荐这个方法");
- (void)method5 CF_DEPRECATED_IOS(4_0, 5_0,"不推荐就不推荐");
- (void)method6 __attribute__((availability(ios,introduced=3_0,deprecated=7_0,message="3-7才推荐使用")));
- (void)method7 __attribute__((availability(ios,unavailable,message="iOS平台你用个屁啊")));
- (void)method8 __attribute__((availability(ios,introduced=3_0,deprecated=7_0,obsoleted=8_0,message="3-7才可以用，8平台上不能用")));
```

#### 5、overloadable

这个属性用在C的函数上实现像java一样方法重载。

```
__attribute__((overloadable)) void add(int num){
    NSLog(@"Add Int %i",num);
}

__attribute__((overloadable)) void add(NSString * num){
    NSLog(@"Add NSString %@",num);
}

__attribute__((overloadable)) void add(NSNumber * num){
    NSLog(@"Add NSNumber %@",num);
}
```

#### 6、 objc\_designated\_initializer

这个属性是指定内部实现的初始化方法。

```
- (instancetype)initNoDesignated ;
- (instancetype)initNoDesignated12 NS_DESIGNATED_INITIALIZER;
- (instancetype)initDesignated NS_DESIGNATED_INITIALIZER;
```

上面的NS\_DESIGNATED\_INITIALIZER展开就是：\_\_attribute\_\_\(\(objc\_designated\_initializer\)\)

当一个类存在方法带有NS\_DESIGNATED\_INITIALIZER属性时，它的NS\_DESIGNATED\_INITIALIZER方法必须调用super的NS\_DESIGNATED\_INITIALIZER方法。它的其他方法（非NS\_DESIGNATED\_INITIALIZER）只能调用self的方法初始化。

#### 7、objc\_subclassing\_restricted

这个顾名思义就是相当于java的final关键字了，意是说它不能有子类。用于类

```
__attribute__((objc_subclassing_restricted)) //Final类 ,java的final关键字
@interface CustomObject : NSObject  
```

#### 8、objc\_requires\_super

子类重写这个方法的时候，必须调用\[super xxx\]

```
 #define NS_REQUIRES_SUPER __attribute__((objc_requires_super))
 - (void)method2 __attribute__((objc_requires_super));
```

#### 9、objc\_boxable

Objective-C 中的 @\(...\) 语法糖可以将基本数据类型 box 成 NSNumber 对象，假如想 box 一个 struct 类型或是 union 类型成 NSValue 对象，可以使用这个属性：

```
typedef struct __attribute__((objc_boxable)) {
    CGFloat x, y, width, height;
} XXRect;
//这样一来，XXRect 就具备被 box 的能力：
CGRect rect1 = {1, 2, 3, 4};
NSValue *value1 = @(rect1); // <--- Compile Error
XXRect rect2 = {1, 2, 3, 4};
NSValue *value2 = @(rect2); // √
```

#### 10、constructor / destructor

顾名思义，构造器和析构器，加上这两个属性的函数会在分别在可执行文件（或 shared library）load 和 unload 时被调用，可以理解为在 main\(\) 函数调用前和 return 后执行：

```
__attribute__((constructor))
static void beforeMain(void) {
    NSLog(@"beforeMain");
}
__attribute__((destructor))
static void afterMain(void) {
    NSLog(@"afterMain");
}
int main(int argc, const char * argv[]) {
    NSLog(@"main");
    return 0;
}

// Console:
// "beforeMain" -> "main" -> "afterMain"
```

constructor 和 +load 都是在 main 函数执行前调用，但 +load 比 constructor 更加早一丢丢，因为 dyld（动态链接器，程序的最初起点）在加载 image（可以理解成 Mach-O 文件）时会先通知 objc runtime 去加载其中所有的类，每加载一个类时，它的 +load 随之调用，全部加载完成后，dyld 才会调用这个 image 中所有的 constructor 方法。

所以 constructor 是一个干坏事的绝佳时机：

所有 Class 都已经加载完成

main 函数还未执行

无需像 +load 还得挂载在一个 Class 中

参考：

[https://www.jianshu.com/p/0237c34158f0](https://www.jianshu.com/p/0237c34158f0)

[http://blog.sunnyxx.com/2014/09/15/objc-attribute-cleanup/](http://blog.sunnyxx.com/2014/09/15/objc-attribute-cleanup/)

[http://blog.sunnyxx.com/2016/05/14/clang-attributes/](http://blog.sunnyxx.com/2016/05/14/clang-attributes/)

