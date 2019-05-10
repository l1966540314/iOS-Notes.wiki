* 系统先读取App的可执行文件\(Mach-O文件\)，从里面获得dyld的路径，然后加载dyld,dyld去初始化运行环境。

Windows下的文件都是PE文件，同样在OS X和iOS中可执行文件是Mach-o格式的。

**Mach-O通常有三部分组成：**

头部 \(Header\): Mach-O文件的架构 比如Mac的 PPC, PPC64, IA-32, x86-64，ios的arm系列.

加载命令\(Load commands\): .

原始段数据（Raw segment data）:可以拥有多个段（segment），每个段可以拥有零个或多个区域（section）。每一个段（segment）都拥有一段虚拟地址映射到进程的地址空间。

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/120158-d0213e73381108c2.gif)

**Xcode本身包含了command-line tools,命令行工具本身包含了分析和编译Mach-O，相关如下：**

lipo /usr/bin/lipo 能够分析二进制文件的架构，可以拆分和合并二进制文件。

otool /usr/bin/otool 列出Mach-O文件的sections和segments信息，具体使用可以参考otool --help

pagestuff /usr/bin/pagestuff 展示每一个组成反射\(image\)的每个逻辑页面的内容，其中包含了sections的名字和每个page里的符号。这个工具不能在有多个架构的包含映射的二进制文件中运行。

symbol table的展示工具，/usr/bin/nm，允许你查看对象文件符号表的内容

**Mach-O 分析**

通常一个iOS App应用会安装在/var/mobile/Applications，系统的原生App会安装在/Applications目录下，大部分情况下，xxx.app/xxx文件并不是Mach-O格式文件，由于现在需要支持不同CPU架构的iOS设备，所以我们编译打包出来的执行文件是一个Universal Binary格式文件（通用二进制文件，也称胖二进制文件），实际上Universal Binary只不过将支持不同架构的Mach-O打包在一起，再在文件起始位置加上Fat Header来说明所包含的Mach-O文件支持的架构和偏移地址信息。

```c
file CTRIP_WIRELESS
CTRIP_WIRELESS: Mach-O universal binary with 2 architectures
CTRIP_WIRELESS (for architecture i386): Mach-O executable i386
CTRIP_WIRELESS (for architecture x86_64):   Mach-O 64-bit executable x86_64
```

上面显示程序支持i386和x86\_64架构，胖二进制文件定义在 /usr/include/mach-o/fat.h

```c
#include <stdint.h>
#include <mach/machine.h>
#include <architecture/byte_order.h>

#define FAT_MAGIC   0xcafebabe
#define FAT_CIGAM   0xbebafeca  /* NXSwapLong(FAT_MAGIC) */

struct fat_header {
    uint32_t    magic;      /* FAT_MAGIC */
    uint32_t    nfat_arch;  /* number of structs that follow */
};

struct fat_arch {
    cpu_type_t  cputype;    /* cpu specifier (int) */
    cpu_subtype_t   cpusubtype; /* machine specifier (int) */
    uint32_t    offset;     /* file offset to this object file */
    uint32_t    size;       /* size of this object file */
    uint32_t    align;      /* alignment as a power of 2 */
};
```

**结构体struct fat\_header：**

magic字段就是我们常说的魔数（例如通常判断png文件格式，还有快速求平方根的0x5f3759df），加载器通过这个魔数值来判断这是什么样的文件，胖二进制文件的魔数值是0xcafebabe；

nfat\_arch字段是指当前的胖二进制文件包含了多少个不同架构的Mach-O文件；

fat\_header后会跟着fat\_arch，有多少个不同架构的Mach-O文件，就有多少个fat\_arch，用于说明对应Mach-O文件大小、支持的CPU架构、偏移地址等；

头信息的结构可以在 /usr/include/mach-o/loader.h

```c
/*
 * The 32-bit mach header appears at the very beginning of the object file for
 * 32-bit architectures.
 */
struct mach_header {
    uint32_t    magic;      /* mach magic number identifier */
    cpu_type_t  cputype;    /* cpu specifier */
    cpu_subtype_t   cpusubtype; /* machine specifier */
    uint32_t    filetype;   /* type of file */
    uint32_t    ncmds;      /* number of load commands */
    uint32_t    sizeofcmds; /* the size of all the load commands */
    uint32_t    flags;      /* flags */
};
```

1.magic，可以看到文件中的内容最开始部分，是以 cafe babe开头的

对于一个 二进制文件 来讲，每个类型都可以在文件最初几个字节来标识出来，即“魔数”。不同类型的 二进制文件，都有自己独特的"魔数"。

OS X上，可执行文件的标识有这样几个魔数（不同的魔数代表不同的可执行文件类型）

是mach-o文件的魔数，0xfeedface代表的是32位，0xfeedfacf代表64位，cafebabe是跨处理器架构的通用格式，\#!代表的是脚本文件。

2.cputype和cupsubtype代表的是cpu的类型和其子类型，图上的例子是模拟器程序，cpu结构是x86\_64,如果直接查看ipa，可以看到cpu是arm，subtype是armv7，arm64等

3.接着是filetype，2，代表可执行的文件 \#define MH\_EXECUTE 0×2

4.ncmds 指的是加载命令\(load commands\)的数量，例子中一共65个，编号0-64

5.sizeofcmds 表示23个load commands的总字节大小， load commands区域是紧接着header区域的。

6.最后个flags，例子中是0×00200085，可以按文档分析之。

Mach-O具体参考：[https://www.jianshu.com/p/bcc7ba20f900](https://www.jianshu.com/p/bcc7ba20f900)

**dyld 加载 Mach-O**

dyld 是Apple 的动态链接器；在 xnu 内核为程序启动做好准备后，就会将 PC 控制权交给 dyld 负责剩下的工作 （dyld 是运行在 用户态的， 这里由 内核态 切到了用户态）。

每当有新的镜像加载之后，都会执行 load-images 方法进行回调，这里的回调是在整个ObjC runtime 初始化时 -objc-init 注册的 

有新的镜像被 map 到 runtime 时，调用 load-images 方法，并传入最新镜像的信息列表 infoList

调用 prepare-load-methods 对 load 方法的调用进行准备（将需要调用 load 方法的类添加到一个列表中\)

调用 -getObjc2NonlazyClassList 获取所有的类的列表之后，会通过 remapClass 获取类对应的指针，然后调用 schedule-class-load 递归地 将当前类和没有调用 + load 父类进入列表。

在执行 add-class-to-loadable-list\(cls\) 将当前类加入加载列表之前，会先把父类加入待加载的列表，保证父类在子类前调用 load 方法。

在将镜像加载到运行时、对 load 方法的准备就绪，执行 call-load-methods，开始调用 load 方法

其中 call-class-loads 会从一个待加载的类列表 loadable-classes 中寻找对应的类，然后找到 @selector\(load\) 的实现并执行。

load 函数调用

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/forumImage20161207173929050.png)

合法加测

解析Mach-O文件头信息，将segments 的具体信息 构建到image 的实例中

添加image 到管理容器

具体参考：[http://blog.tingyun.com/web/article/detail/1346](http://blog.tingyun.com/web/article/detail/1346)

* 开启缓存策略，加载程序相关依赖库\(其中也包含我们的可执行文件\)，并对这些库进行链接，最后调用每个依赖库的初始化方法，在这一步，runtime被初始化。
* 当所有依赖库的初始化后，轮到最后一位\(程序可执行文件\)进行初始化，在这时runtime会对项目中所有类进行类机构初始化，然后调用所有的load方法。最后dyld返回main函数地址，main函数被调用，我们便来到程序入口main函数。

整个事件由dyld主导，完成运行环境的初始化后，配合ImageLoader将二进制文件按格式加载到内存

动态链接依赖库，并由runtime负责加载成objc定义的结构，所有初始化工作结束后，dyld调用真正的main函数。

值得说明的是，这个过程远比写出来复杂，这里只提到了runtime这个分支，还有像GCD、XPC、等重头的系统库初始化分支没有提及\(当然这里还有缓存机制\)

总结:在main函数执行之前，系统做了茫茫多的加载和初始化工作，但是被很好隐藏了。

当所有前期初始化工作结束是，dyld会清理现场，将调用栈回归孤独的main函数，看上去像是程序的开始！

具体参考：[https://www.jianshu.com/p/5efe327ac7ea](https://www.jianshu.com/p/5efe327ac7ea)





