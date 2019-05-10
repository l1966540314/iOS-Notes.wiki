### 描述Runtime

runtime（简称运行时），是一套 纯C\(C和汇编写的\) 的API。而 OC 就是运行时机制，也就是在运行时候的一些机制，其中最主要的是消息机制。  
`#import<objc/message.h>`

对于 C 语言,函数的调用在编译的时候会决定调用哪个函数。

OC的函数调用成为消息发送，属于动态调用过程。在编译的时候并不能决定真正调用哪个函数，只有在真正运行的时候才会根据函数的名称找到对应的函数来调用。

当向一个对象发送消息时，objc\_msgSend方法根据对象的isa指针找到对象的类，然后在类的调度表（dispatch table）中查找selector。如果无法找到selector，objc\_msgSend通过指向父类的指针找到父类，并在父类的调度表（dispatch table）中查找selector，以此类推直到NSObject类。一旦查找到selector，objc\_msgSend方法根据调度表的内存地址调用该实现。 通过这种方式，message与方法的真正实现在执行阶段才绑定。

为了保证消息发送与执行的效率，系统会将全部selector和使用过的方法的内存地址缓存起来。每个类都有一个独立的缓存，缓存包含有当前类自己的 selector以及继承自父类的selector。查找调度表（dispatch table）前，消息发送系统首先检查receiver对象的缓存。

事实证明：在编译阶段，OC 可以调用任何函数，即使这个函数并未实现，只要声明过就不会报错，只有当运行的时候才会报错，这是因为OC是运行时动态调用的。而 C 语言调用未实现的函数就会报错。

##### 消息机制方法调用流程

对象方法：\(保存到类对象的方法列表\) ，类方法：\(保存到元类\(Meta Class\)中方法列表\)。

1.OC 在向一个对象发送消息时，runtime库会根据对象的isa指针找到该对象对应的类或其父类中查找方法。

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/20160425212717306.jpg)

2.注册方法编号（这里用方法编号的好处，可以快速查找）。

3.根据方法编号去查找对应方法。

4.找到只是最终函数实现地址，根据地址去方法区调用对应函数。

runtime 常见作用:动态交换两个方法的实现、动态添加属性、实现字典转模型的自动转换、发送消息、动态添加方法、拦截并替换方法、实现 NSCoding 的自动归档和解档

##### 发送消息

OC的`runtime`通过`objc_msgSend`函数将一个面向对象的消息传递转为了面向过程的函数调用。

消息转发: unrecognized selector的最后三次机会

`+(BOOL)resolveInstanceMethod:(SEL)name`

`- (id)forwardingTargetForSelector:(SEL)aSelector;`

`- (void)forwardInvocation: (NSInvocation*)invocation;`

```c
#import <objc/message.h>
- (void)changeColor:(UIColor *)colorOne colorTwo:(UIColor *)colorTwo colorThree:(UIColor *)colorThree colorFour:(UIColor *)colorFour{
    static NSUInteger count = 0;
    NSUInteger k = count %4 ;
    switch (k) {
        case 0:
            self.view.backgroundColor = colorOne;
            break;
        case 1:
            self.view.backgroundColor = colorTwo;
            break;
        case 2:
            self.view.backgroundColor = colorThree;
            break;
        case 3:
            self.view.backgroundColor = colorFour;
            break;
        default:
            break;
    }
    count ++;
}

- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{
    SEL change = @selector(changeColor:colorTwo:colorThree:colorFour:);
    UIColor *colorOne = [UIColor blueColor];
    UIColor *colorTwo = [UIColor greenColor];
    UIColor *colorThree = [UIColor redColor];
    UIColor *colorFour = [UIColor yellowColor];
    //  这里到底有几个参数你就放几个id,当然你也可以直接指定类型
    ((void(*)(id,SEL, id,id,id,id))objc_msgSend)(self,change , colorOne, colorTwo,colorThree,colorFour);
}
```

##### 动态交换两个方法的实现

```c
#import <objc/runtime.h>
#import <objc/message.h>
+(void)load
{
    Method m2 = class_getInstanceMethod([self class], @selector(changeBlackColor:colorTwo:colorThree:colorFour:));
    Method m1 = class_getInstanceMethod([self class], @selector(changeColor:colorTwo:colorThree:colorFour:));
    method_exchangeImplementations(m2, m1);
}
- (void)changeColor:(UIColor *)colorOne colorTwo:(UIColor *)colorTwo colorThree:(UIColor *)colorThree colorFour:(UIColor *)colorFour{

}
- (void)changeBlackColor:(UIColor *)blackOne colorTwo:(UIColor *)blackTwo colorThree:(UIColor *)blackThree colorFour:(UIColor *)blackFour
{
    static NSUInteger count = 0;
    NSUInteger k = count %4 ;
    switch (k) {
        case 0:
            self.view.backgroundColor = blackOne;
            break;
        case 1:
            self.view.backgroundColor = blackTwo;
            break;
        case 2:
            self.view.backgroundColor = blackThree;
            break;
        case 3:
            self.view.backgroundColor = blackFour;
            break;
        default:
            break;
    }
    count ++;
}
- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{
    UIColor *colorOne = [UIColor blueColor];
    UIColor *colorTwo = [UIColor greenColor];
    UIColor *colorThree = [UIColor redColor];
    UIColor *colorFour = [UIColor yellowColor];
    //const SEL exchangeColor = @selector(changeColor:colorTwo:colorThree:colorFour:);
    //((void(*)(id,SEL,id,id,id,id))objc_msgSend)(self,exchangeColor,colorOne,colorTwo,colorThree,colorFour);
    [self changeColor:colorOne colorTwo:colorTwo colorThree:colorThree colorFour:colorFour];
}
```

##### 动态添加属性

```c
#import <Foundation/Foundation.h>

@interface NSObject (Property)


/**
 * 1:@property分类:只会生成get,set方法声明,不会生成实现,需要自己手动去生成实现方法，也不会生成下划线成员属性，可以用static定义下划线的成员变量在手动实现的get方法中返回，也可以用runtime实现动态添加属性
   2:因为在分类中定义的属性不会生成下划线的成员变量，所以可以省略不写策略方式，只写定义就可以了@property NSString *name;
 */
@property NSString *name;

@end
/*********************************************分割线*********************************************************/
#import "NSObject+Property.h"
#import <objc/message.h>
/**
 *    1:runtime动态添加属性： 1：为系统的类写分类，并属性定义变量，可以不写策略，并手动实现set和get方法
    2：在set方法中可以利用runtime实现动态添加属性
    objc_setAssociatedObject(self, @"name", name, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
    object:给哪个对象添加属性
    key:属性名称
    value:属性值
    policy:保存策略

    2：在set方法中可以将该值取出来：objc_getAssociatedObject(self, @"name");

 */
@implementation NSObject (Property)

//static NSString *_name;

- (void)setName:(NSString *)name
{
    // 让这个字符串与当前对象产生联系

//    _name = name;
    // object:给哪个对象添加属性
    // key:属性名称
    // value:属性值
    // policy:保存策略
    objc_setAssociatedObject(self, @"name", name, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
}

- (NSString *)name
{
    return objc_getAssociatedObject(self, @"name");
}

@end
```

```c
OBJC_EXPORT id objc_getAssociatedObject(id object, const void *key) 
id object ：当前的属性是关联在那个对象上的，和set 保持一致
const void * key : 静态关键key 要获取的值就是根据关联对象可以关键key 获取对应的数据

OBJC_EXPORT void objc_setAssociatedObject(id object, const void *key, id value, objc_AssociationPolicy policy)
id object ： 源对象 -指定我们需要绑定的对象，e.g ,给一个字符串添加一个内容
const void * key ： 设置一个静态常亮，也就是Key 值，通过这个我们可以找到我们关联对象的那个数据值
id value 这个是我们打点调用属性的时候会自动调用set方法进行传值
objc_AssociationPolicy policy ： 这个是关联策略，这几个管理策略，我们看下都有什么，

typedef OBJC_ENUM(uintptr_t, objc_AssociationPolicy) {

// 第一个关联策略是基于基本类型的，也就是我们常用的assign 属性
    OBJC_ASSOCIATION_ASSIGN = 0,           /**< Specifies a weak reference to the associated object. */
//关联策略是基于对象类型的，如我们正常的是retain nonatomic （非原子操作）类型 ，retain  ： 保留一个引用指针，内存地址不修改，指向同一块内存地址
    OBJC_ASSOCIATION_RETAIN_NONATOMIC = 1, /**< Specifies a strong reference to the associated object. 
                                            *   The association is not made atomically. */
//这个相当于属性中对一些对象或者字符串进行的copy 这个是拷贝一个新对象，内存地址不在一起，还是使用的非原子类型，非原子类型我们也称之为线程不安全的操作，但是对于OC里面的数据操作，我们尽量避开原子操作，原子操作是线程安全的，会影响我们对数据的写入操作
    OBJC_ASSOCIATION_COPY_NONATOMIC = 3,   /**< Specifies that the associated object is copied. 
                                            *   The association is not made atomically. */
// 简单的指针引用， retain 操作
    OBJC_ASSOCIATION_RETAIN = 01401,       /**< Specifies a strong reference to the associated object.
                                            *   The association is made atomically. */
//把简单的对象拷贝到一个新的内存地址
    OBJC_ASSOCIATION_COPY = 01403          /**< Specifies that the associated object is copied.
                                            *   The association is made atomically. */
};
```

##### 获取并打印该类的成员变量、属性和方法

```c
- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
    // 获取成员变量
    unsigned int ivarCount = 0;
    Ivar *ivars = class_copyIvarList([Person class], &ivarCount);
    for (int i = 0; i < ivarCount; i++) {
        Ivar ivar = ivars[i];
        NSLog(@"第%d个成员变量：%s",i,ivar_getName(ivar));
    }
    free(ivars);
    // 获取属性
    unsigned int propertyCount = 0;
    objc_property_t *propertyList = class_copyPropertyList([Person class], &propertyCount);
    for (int i = 0; i < propertyCount; i++) {
        objc_property_t property = propertyList[i];
        NSLog(@"第%d个属性：%s",i,property_getName(property));
    }


    // 获取方法列表
    unsigned int methodCount = 0;
    Method *methods = class_copyMethodList([Person class], &methodCount);
    for (int i = 0; i < methodCount; i++) {
        Method method = methods[i];

        NSLog(@"第%d个方法：%s",i, sel_getName(method_getName(method)));
    }

}
```

##### 分类为什么不生成setter和getter

正常创建类

@property \(nonatomic, copy\) NSString \* name;

属性`name`生成了对应的`_propertyName`的实例变量以及`setter`和`getter`

@dynamic age;

缺少了`_age`变量以及对应的`setAge:`和`age`方法

手动实现`setter/getter`

未生成`_age`实例变量

`@property`的公式：

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/123.jpeg)

分类中添加`weigh`和`height`属性

`weigh`和`height`未生成实例变量以及对应的`setter/getter`，与`@dynamic`修饰的`age`表现一致

使用`@synthesize`自动合成`setter/getter`方法时编译报错

手动实现`setter/getter`

与`@dynamic age`后重写其`setter/getter`表现一致

runtime动态绑定属性来实现`setter/getter`

动态绑定前后`ivar`没有发生任何变化

* 分类属性相当于`@dynamic property`

* 缺少`ivar`的情况下无法使用`@synthesize`自动合成属性

* 在类完成加载后无法继续添加ivar

`objc_class`的结构体定义如下：

```c
struct objc_class : objc_object {
    Class superclass;
    const char *name;
    uint32_t version;
    uint32_t info;
    uint32_t instance_size;
    struct old_ivar_list *ivars;
    struct old_method_list **methodLists;
    Cache cache;
    struct old_protocol_list *protocols;
    // CLS_EXT only
    const uint8_t *ivar_layout;
    struct old_class_ext *ext;
}
```

这里面有个重要的属性`ivar_layout`，顾名思义存放的是变量的位置属性，与之对应的还有一个`weakIvarLayout`变量，不过在默认结构中没有出现。这两个属性用来记录`ivar`哪些是`strong`或者`weak`，而这个记录操作在`runtime`阶段已经被确定好。正由于如此，这极有可能是`ivar`无法在类被加载后继续添加的原因之一。

分类结构：

```c
struct category_t {
    const char *name;    ///  类名
    classref_t cls;  ///  类指针
    struct method_list_t *instanceMethods;  ///  实例方法
    struct method_list_t *classMethods;  ///  类方法
    struct protocol_list_t *protocols;  ///  扩展的协议
    struct property_list_t *instanceProperties;  ///  扩展属性

    method_list_t *methodsForMeta(bool isMeta) { ... }
    property_list_t *propertiesForMeta(bool isMeta) { ... }
};
```

分类结构本身是不存在`ivar`的容器的，因此缺少了自动合成属性的条件。

首先，iOS的分类在`runtime`实现的结构体中并不存在`Ivar`类型的容器，缺少了自动合成`setter`以及`getter`的必要条件，因此在分类中声明的属性默认为`@dynamic`修饰。

其次，OC本身是一门原型语言，对象和类原型很像。类对象执行`alloc`方法就像是原型模式中的`copy`操作一样，类保存了`copy`所需的实例信息，这些信息内存信息在`runtime`加载时就被固定了，没有扩充`Ivar`的条件。

最后，在`runtime`中存在一个类型为`AssociationHashMap`的哈希映射表保存着对象动态添加的属性，每个对象以自身地址为`key`维护着一个绑定属性表，我们动态添加的属性就都存储在这个表里，这也是动态添加`property`能成功的基础。

[https://www.jianshu.com/p/dcc3284b65bf](https://www.jianshu.com/p/dcc3284b65bf)

##### 字典转模型的自动转换

```c
+ (instancetype)PH_modelWithDict:(NSDictionary *)dict
{
    // 创建对应类的对象
    id objc = [[self alloc] init];

    // runtime:遍历模型中所有成员属性,去字典中查找
    // 属性定义在哪,定义在类,类里面有个属性列表(数组)

    // 遍历模型所有成员属性
    // ivar:成员属性
    // class_copyIvarList:把成员属性列表复制一份给你
    // Ivar *:指向Ivar指针
    // Ivar *:指向一个成员变量数组
    // class:获取哪个类的成员属性列表
    // count:成员属性总数

    unsigned int count = 0;
    Ivar *ivarList = class_copyIvarList(self, &count);
    for (int i = 0; i < count; i++) {
        // 获取成员属性
        Ivar ivar = ivarList[i];
        // 获取成员名
        NSString *propertyName = [NSString stringWithUTF8String:ivar_getName(ivar)];
        //成员属性类型
        NSString *propertyType = [NSString stringWithUTF8String:ivar_getTypeEncoding(ivar)];
        //获取key
        NSString *key = [propertyName substringFromIndex:1];
        //获取字典的value
        id value = dict[key];
        // 给模型的属性赋值
        // value:字典的值
        // key:属性名

// user:NSDictionary
        //** '二级转换'**
          // 值是字典,成员属性的类型不是字典,才需要转换成模型

        if ([value isKindOfClass:[NSDictionary class]] && ![propertyType containsString:@"NS"]) {
            // 需要字典转换成模型
            // 转换成哪个类型

            // @"@\"User\"" User
            NSRange range = [propertyType rangeOfString:@"\""];
            propertyType = [propertyType substringFromIndex:range.location + range.length];
            // User\"";

            range = [propertyType rangeOfString:@"\""];
            propertyType = [propertyType substringFromIndex:range.location];
            // 字符串截取

            // 获取需要转换类的类对象
            Class modelClass = NSClassFromString(propertyType);
            if (modelClass) {
                value = [modelClass PH_modelWithDict:value];
            }

        }

<!-- 三级转换：NSArray中也是字典，把数组中的字典转换成模型.-->
        // 判断值是否是数组
        if ([value isKindOfClass:[NSArray class]]) {
            //判断对应类有没有实现字典数组转模型数组的协议
            if ([self respondsToSelector:@selector(PH_arrayContainModelClass)]) {

                // 转换成id类型，就能调用任何对象的方法
                id idSelf = self;

                // 获取数组中字典对应的模型
                NSString *type =  [idSelf PH_arrayContainModelClass][key];

                // 生成模型
                Class classModel = NSClassFromString(type);
                NSMutableArray *arrM = [NSMutableArray array];

                // 遍历字典数组，生成模型数组
                for (NSDictionary *dict in value) {
                    // 字典转模型
                    id model = [classModel PH_modelWithDict:dict];
                    [arrM addObject:model];
                }
                // 把模型数组赋值给value
                value = arrM;
            }
        }


        if (value) {
            // kvc赋值：不能传空
            [objc setValue:value forKey:key];
        }
        NSLog(@"%@",key);
        NSLog(@"%@,%@",propertyName,propertyType);
    }

    return objc;
}
/*
KVC的setValue:forKey:方法赋值的原理：
首先会去模型中查找有没有对应key的setter方法,有就直接调用set方法方法赋值.
上一步没有的话,去模型中查找有没有和key同名的属性,有的话赋值给与key同名的属性.
上一步还没有的话,去属性中查找有没有和key同名的带下划线的属性,有的话直接赋值.
如果再没有,那就直接调用对象的 setValue:forUndefinedKey:直接报错
*/
```

分类中实现

```c
#import <objc/runtime.h>
#import <objc/message.h>
- (instancetype)initWithDictionary:(NSDictionary *)dictionary {
  if (self = [super init]) {
    for (NSString *key in dictionary.allKeys) {
      id value = [dictionary objectForKey:key];

      if ([key isEqualToString:@"testModel"]) {
        TestModel *testModel = [[TestModel alloc] initWithDictionary:value];
        value = testModel;
        self.testModel = testModel;

        continue;
      }

      SEL setter = [self propertySetterWithKey:key];
      if (setter != nil) {
        ((void (*)(id, SEL, id))objc_msgSend)(self, setter, value);
      }
    }
  }

  return self;
}

- (NSDictionary *)toDictionary {
  unsigned int outCount = 0;
  objc_property_t *properties = class_copyPropertyList([self class], &outCount);

  if (outCount != 0) {
    NSMutableDictionary *dict = [[NSMutableDictionary alloc] initWithCapacity:outCount];

    for (unsigned int i = 0; i < outCount; ++i) {
      objc_property_t property = properties[i];
      const void *propertyName = property_getName(property);
      NSString *key = [NSString stringWithUTF8String:propertyName];

      // 继承于NSObject的类都会有这几个在NSObject中的属性
      if ([key isEqualToString:@"description"]
          || [key isEqualToString:@"debugDescription"]
          || [key isEqualToString:@"hash"]
          || [key isEqualToString:@"superclass"]) {
        continue;
      }

      // 我们只是测试，不做通用封装，因此这里不额外写方法做通用处理，只是写死测试一下效果
      if ([key isEqualToString:@"testModel"]) {
        if ([self respondsToSelector:@selector(toDictionary)]) {
          id testModel = [self.testModel toDictionary];
          if (testModel != nil) {
            [dict setObject:testModel forKey:key];
          }
          continue;
        }
      }

      SEL getter = [self propertyGetterWithKey:key];
      if (getter != nil) {
        // 获取方法的签名
        NSMethodSignature *signature = [self methodSignatureForSelector:getter];

        // 根据方法签名获取NSInvocation对象
        NSInvocation *invocation = [NSInvocation invocationWithMethodSignature:signature];
        // 设置target
        [invocation setTarget:self];
        // 设置selector
        [invocation setSelector:getter];

        // 方法调用
        [invocation invoke];

        // 接收返回的值
        __unsafe_unretained NSObject *propertyValue = nil;
        [invocation getReturnValue:&propertyValue];

        //        id propertyValue = [self performSelector:getter];

        if (propertyValue == nil) {
          if ([self respondsToSelector:@selector(defaultValueForEmptyProperty)]) {
            NSDictionary *defaultValueDict = [self defaultValueForEmptyProperty];

            id defaultValue = [defaultValueDict objectForKey:key];
            propertyValue = defaultValue;
          }
        }

        if (propertyValue != nil) {
          [dict setObject:propertyValue forKey:key];
        }
      }
    }

    free(properties);

    return dict;
  }

  free(properties);
  return nil;
}

- (SEL)propertyGetterWithKey:(NSString *)key {
  if (key != nil) {
    SEL getter = NSSelectorFromString(key);

    if ([self respondsToSelector:getter]) {
      return getter;
    }
  }

  return nil;
}

- (SEL)propertySetterWithKey:(NSString *)key {
  NSString *propertySetter = key.capitalizedString;
  propertySetter = [NSString stringWithFormat:@"set%@:", propertySetter];

  // 生成setter方法
  SEL setter = NSSelectorFromString(propertySetter);

  if ([self respondsToSelector:setter]) {
    return setter;
  }

  return nil;
}
```

动态添加方法

```c
//调用

Person *pers=[[Person alloc]init];

[pers performSelector:@selector(eat)];

// void(*)()

// 默认方法都有两个隐式参数，

void weSleep(id self,SEL sel)

{

    NSLog(@"%@ %@",self,NSStringFromSelector(sel));

}
+ (BOOL)resolveInstanceMethod:(SEL)sel

{

    if (sel == @selector(eat)) {

        // 动态添加eat方法

        // 第一个参数：给哪个类添加方法

        // 第二个参数：添加方法的方法编号

        // 第三个参数：添加方法的函数实现（函数地址）

        // 第四个参数：函数的类型，(返回值+参数类型) v:void @:对象->self :表示SEL->_cmd

        class_addMethod(self, @selector(eat), weSleep, "v@:");

    }

    return [super resolveInstanceMethod:sel];

}
```

##### 拦截并替换方法

```c
+ (void)load  
{  
    static dispatch_once_t onceToken;  
    dispatch_once(&onceToken, ^{  

        Method origMethod = class_getInstanceMethod([self class], @selector(sendAction:to:forEvent:));  
        SEL origsel = @selector(sendAction:to:forEvent:);  
        Method swizMethod = class_getInstanceMethod([self class], @selector(LJControl_sendAction:to:forEvent:));  
        SEL swizsel = @selector(LJControl_sendAction:to:forEvent:);  
        BOOL addMehtod = class_addMethod([self class], origsel, method_getImplementation(swizMethod), method_getTypeEncoding(swizMethod));  
        if (addMehtod)  
        {  
            class_replaceMethod([self class], swizsel, method_getImplementation(origMethod), method_getTypeEncoding(origMethod));  
        }  

        else  
        {  
            method_exchangeImplementations(origMethod, swizMethod);  
        }  
    });  
}  

 //原方法的指针位置指向交换后的LJControl_sendAction方法。下面的是拦截方法  

- (void)LJControl_sendAction:(SEL)action to:(id)target forEvent:(UIEvent *)event  
{  
    NSLog(@"%s", __func__);  
    //交换后的方法指针指向的是原方法的指针，就是下面的这个函数。因为上面的方法已经交换过了，所以下面的是点击事件方法  

    [self LJControl_sendAction:action to:target forEvent:event];  
}  

@end
```

自动归档解档

```c
- (id)initWithCoder:(NSCoder *)aDecoder  
{  

    if (self = [super init]) {  
        Class c = self.class;  
        // 截取类和父类的成员变量  
        while (c && c != [NSObject class]) {  
            unsigned int count = 0;  
            Ivar *ivars = class_copyIvarList(c, &count);  
            for (int i = 0; i < count; i++) {  

                NSString *key = [NSString stringWithUTF8String:ivar_getName(ivars[i])];  

                id value = [aDecoder decodeObjectForKey:key];  

                [self setValue:value forKey:key];  

            }  
            // 获得c的父类  
            c = [c superclass];  
            free(ivar);  
        }  


    }  
    return self;  
}  

- (void)encodeWithCoder:(NSCoder *)aCoder  
{  


    Class c = self.class;  
    // 截取类和父类的成员变量  
    while (c && c != [NSObject class]) {  
        unsigned int count = 0;  

        Ivar *ivars = class_copyIvarList(c, &count);  

        for (int i = 0; i < count; i++) {  
            Ivar ivar = ivars[i];  
            NSString *key = [NSString stringWithUTF8String:ivar_getName(ivar)];  

            id value = [self valueForKey:key];  

            [aCoder encodeObject:value forKey:key];  
        }  
        c = [c superclass];  
        // 释放内存  
        free(ivar);  
    }  

}
```

##### 底层的表现形式

```c
// class的结构
struct _class_t {
    struct _class_t *isa; // isa指针
    struct _class_t *superclass; // 父类
    void *cache;
    void *vtable;
    struct _class_ro_t *ro; // class的其他信息
};
// class包含的信息
struct _class_ro_t {
    unsigned int flags;
    unsigned int instanceStart;
    unsigned int instanceSize;
    unsigned int reserved;
    const unsigned char *ivarLayout;
    const char *name; // 类名
    const struct _method_list_t *baseMethods; // 方法列表
    const struct _objc_protocol_list *baseProtocols; // 协议列表
    const struct _ivar_list_t *ivars; // ivar列表
    const unsigned char *weakIvarLayout;
    const struct _prop_list_t *properties; // 属性列表
};
// Person(class)
struct _class_t OBJC_CLASS_$_Person  = {
    .isa = &OBJC_METACLASS_$_Person, // 指向Person-metaclass
    .superclass = &OBJC_CLASS_$_NSObject, // 指向NSObject-class
    .cache = &_objc_empty_cache,
    0, // unused, was (void *)&_objc_empty_vtable,
    &_OBJC_CLASS_RO_$_Person, // 包含了实例方法, ivar信息等
};
// Person(metaclass)
struct _class_t OBJC_METACLASS_$_Person = {
    .isa = &OBJC_METACLASS_$_NSObject, // 指向NSObject-metaclass
    .superclass = &OBJC_METACLASS_$_NSObject, // 指向NSObject-metaclass
    .cache = &_objc_empty_cache,
    0, // unused, was (void *)&_objc_empty_vtable,
    &_OBJC_METACLASS_RO_$_Person, // 包含了类方法
};
```

##### isa指针

isa指针非常重要, 对象需要通过isa指针找到它的类, 类需要通过isa找到它的元类. 这在调用实例方法和类方法的时候起到重要的作用.

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/7cc829d3gw1f7ij4er0euj20gs0h8tav.jpg)

实例对象在调用方法时, 首先通过isa指针找到它所属的类, 然后在类的缓存\(cache\)里找该方法的IMP, 如果没有, 则去类的方法列表中查找, 然后找到则调用该方法, 找不到则报错.

类对象调用方法则如出一辙, 通过isa指针找到元类, 然后就跟上述一致了. 这里涉及的发送消息机制下面会详细讲..

下面展示一些运行时动态获取对象和类的属性的C语言方法

类和类名 :

```c
// 返回对象的类
Class object_getClass ( id obj );
// 设置对象的类
Class object_setClass ( id obj, Class cls );
// 获取类的父类
Class class_getSuperclass ( Class cls );
// 创建一个新类和元类
Class objc_allocateClassPair ( Class superclass, const char *name, size_t extraBytes );
// 在应用中注册由objc_allocateClassPair创建的类
void objc_registerClassPair ( Class cls );
// 销毁一个类及其相关联的类
void objc_disposeClassPair ( Class cls );
// 获取类的类名
const char * class_getName ( Class cls );
// 返回给定对象的类名
const char * object_getClassName ( id obj );
```

ivar和属性 :

```c
// 添加方法
BOOL class_addMethod ( Class cls, SEL name, IMP imp, const char *types );
// 获取实例方法
Method class_getInstanceMethod ( Class cls, SEL name );
// 获取类方法
Method class_getClassMethod ( Class cls, SEL name );
// 获取所有方法的数组
Method * class_copyMethodList ( Class cls, unsigned int *outCount );
// 替代方法的实现
IMP class_replaceMethod ( Class cls, SEL name, IMP imp, const char *types );
// 交换两个方法的实现(Method Swizzling)
void method_exchangeImplementations(Method m1, Method m2)
```

消息发送和转发机制

在OC中, 如果向某对象发送消息, 那就会使用动态绑定机制来决定需要调用的方法. OC的方法在底层都是普通的C语言函数, 所以对象收到消息后究竟要调用什么函数完全由运行时决定, 甚至可以在运行时改变执行的方法.

objc\_msgSend的具体流程如下

1. 通过isa指针找到所属类  
2. 查找类的cache列表, 如果没有则下一步  
3. 查找类的”方法列表”  
4. 如果能找到与选择子名称相符的方法, 就跳至其实现代码  
5. 找不到, 就沿着继承体系继续向上查找  
6. 如果能找到与选择子名称相符的方法, 就跳至其实现代码  
7. 找不到, 执行”消息转发”.

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/7cc829d3gw1f7ij47r946j20j50bqabp.jpg)

消息转发

上面我们提到, 如果到最后都找不到, 就会来到消息转发

* 动态方法解析 : 先问接收者所属的类, 你看能不能动态添加个方法来处理这个”未知的选择子”? 如果能, 则消息转发结束.
* 备胎\(后备接收者\) : 请接收者看看有没有其他对象能处理这条消息? 如果有, 则把消息转给那个对象, 消息转发结束.
* 消息签名 : 这里会要求你返回一个消息签名, 如果返回nil, 则消息转发结束.
* 完整的消息转发 : 备胎都搞不定了, 那就只能把该消息相关的所有细节都封装到一个  
  NSInvocation

  对象, 再问接收者一次, 快想办法把这个搞定了. 到了这个地步如果还无法处理, 消息转发机制也无能为力了.

动态方法解析 :

对象在收到无法解读的消息后, 首先调用其所属类的这个类方法 :

+\(BOOL\)resolveInstanceMethod:\(SEL\)selector// selector : 那个未知的选择子// 返回YES则结束消息转发// 返回NO则进入备胎

假如尚未实现的方法不是实例方法而是类方法, 则会调用另一个方法resolveClassMethod:

备胎 :

动态方法解析失败, 则调用这个方法

-\(id\)forwardingTargetForSelector:\(SEL\)selector// selector : 那个未知的选择子// 返回一个能响应该未知选择子的备胎对象

通过备胎这个方法, 可以用”组合”来模拟出”多重继承”.

消息签名 :

备胎搞不定, 这个方法就准备要被包装成一个NSInvocation对象, 在这里要先返回一个方法签名

-\(NSMethodSignature \*\)methodSignatureForSelector:\(SEL\)aSelector// NSMethodSignature : 该selector对应的方法签名

完整的消息转发 :

给接收者最后一次机会把这个方法处理了, 搞不定就直接程序崩溃!

-\(void\)forwardInvocation:\(NSInvocation \*\)invocation// invocation : 封装了与那条尚未处理的消息相关的所有细节的对象

在这里能做的比较现实的事就是 : 在触发消息前, 先以某种方式改变消息内容, 比如追加另外一个参数, 或是改变选择子等等. 实现此方法时, 如果发现某调用操作不应该由本类处理, 可以调用超类的同名方法. 则继承体系中的每个类都有机会处理该请求, 直到NSObject. 如果NSObject搞不定, 则还会调用**doesNotRecognizeSelector:**来抛出异常, 此时你就会在控制台看到那熟悉的**unrecognized selector sent to instance**..

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/7cc829d3gw1f7ij45evjpj20gc09jdgh.jpg)

交换两个已经写好的方法

```c
// 取得方法
Method class_getInstanceMethod(Class aClass, SEL aSelector)
// 交换实现
void method_exchangeImplementations(Method m1, Method m2)
```

KVO原理

某个类被第一次观察的时,系统会在运行期动态的创建一个该类的子类,然后在子类中重写被观察属性的setter方法,在子类中的重写的setter方法中实现真正的通知机制,子类除了重写setter方法外还重写了class方法其欺骗调用者子类就是原本的父类\(内部其实是将父类的isa指针指向子类\),父类就成为了派生类的对象,所以该对象对setter方法的调用,就会调用被重写子类的setter方法,激活通知机制,除此之外子类还重写了dealloc方法来释放资源

[http://ios.jobbole.com/88645/](http://ios.jobbole.com/88645/)

在iOS的Runtime中,Method通过selector和IMP两个属性,实现了快速查询方法及实现,相对提高了性能,又保持了灵活性

IMP指针是指向实现函数的指针,通过SEL取得IMP,objc\_msgSend来执行实现方法

Method类型是一个objc\_method结构体指针,objc\_method有三个成员

typedef struct objc\_method Method;

struct objc\_method{

SEL method\_name;  //方法的名称

char \*method\_typesE;//参数和返回类型的描述字串

IMP  method\_imp;   //方法具体实现的指针

}

// 函数调用，但是不接收返回值类型为结构体

method\_invoke

// 函数调用，但是接收返回值类型为结构体

method\_invoke\_stret

// 获取函数名

method\_getName

// 获取函数实现IMP

method\_getImplementation

// 获取函数type encoding ,其结果是一串值

method\_getTypeEncoding

// 复制返回值类型

method\_copyReturnType

// 复制参数类型

method\_copyArgumentType

// 获取返回值类型

method\_getReturnType

// 获取参数个数

method\_getNumberOfArguments

// 获取函数参数类型

method\_getArgumentType

// 获取函数描述

method\_getDescription

// 设置函数实现IMP

method\_setImplementation

// 交换函数的实现IMP

method\_exchangeImplementations

Selector（选择器）

选择器是用来选择一个方法来为一个对象 执行的名称，或是在编译源代码时替换该名称的 唯一标识符的名称。一个选择器本身不做任何事情。它简单地识别了一种方法。唯一使选择器的方法名称不同于普通字符串，编译器确保选择器是独特的。使一个选择器有用的是（在运行时）它就像一个 动态函数指针，对于一个给定的名称，自动指向一个方法的实现，适用于任何一个它所使用的类。

假设你有一个run方法选择器和类Dog、Student。选择器可以使用每一个类的一个实例来调用它的运行方法，即使每个类的实现可能是不同的。

### **Block相关**

##### \_\_block 关键字实现原理

```c
__block int a = 0;
   NSLog(@"定义前：%p", &a);         //栈区
   void (^foo)(void) = ^{
       a = 1;
       NSLog(@"block内部：%p", &a);    //堆区
   };
   NSLog(@"定义后：%p", &a);         //堆区
   foo();
```

“定义后”和“block内部”两者的内存地址是一样的，我们都知道 block 内部的变量会被 copy 到堆区

Block不允许修改外部变量的值，这里所说的外部变量的值，指的是栈中指针的内存地址

##### iOS中有三种block

NSConcreteGlobalBlock;//在全局中定义的

NSConcreteStackBlock; //在局部定义的

NSConcreteMallocBlock;//分配在堆中

原代码

```c
int main(int argc, char * argv[]) {
void (^block)(void) = ^{    
  NSLog(@"1");
};
```

编译代码

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/1457073231381613.png)

```c
static void _main_block_func_0(struct _main_block_impl_0 *__cself) {
 NSLog((NSString *)&__NSConstantStringImpl__var_
folders_yq_s_hjnhd12x79wq1ldg1jdr_w0000gn_T_main_50d1d6_mi_0);
}
```

可以看到，这里对应我们代码中的block中的实现，所以可以知道，block使用的匿名函数，实际上被当作一个函数来处理。不过传入的是：一个\_main\_block\_impl\_0类型的结构体，里面有一个block\_impl的结构体，和一个\_main\_block\_desc\_0的结构体。跟着是他们的构造函数。来简单看一下这个\_main\_block\_impl\_0结构体吧：

`isa指向这个block的类型。这里说明这个block是NSConcreteStackBlock类型的。`

`flag是标志，可以看到，默认构造为0；`

`还有一个FuncPtr，也就是指向函数地址的指针。`

`还有一个__main_block_desc_0的结构体，`

`在下面可以看到这个结构体的初始化，`

`一个是reserverd默认为0，`

`一个是block_size。是这个impl的size。`

`所以，这个_main_block_impl_0，我们可以理解为就是一个block实例，里面的成员变量有要执行的函数的指针，和isa（和所有的oc对象一样），还有一个size。`

现在看一下main函数里面的内容

```c
 void (*name)(void) = ((void (*)())&__main_block_impl_0((void 
*)__main_block_func_0, &__main_block_desc_0_DATA));
```

这里执行的操作就是：初始化一个block实例，交给我们这么name名字变量，也就是用name这个指针指向这个block实例，执行的时候，直接找到这个block中的指向函数地址的指针。

通过以上可以了解：block的实质，就是一个对象，包含了一个指向函数首地址的指针，和一些与自己相关的成员变量。

##### **接着看一下block访问外部变量是怎么回事，这也是我们最关心的问题。**

```c
int a = 10;
int b = 20;
void (^block)() = ^ {
   NSLog(@"%d--%d",a,b);
};
block ();
```

首先在\_main\_block\_impl\_0的定义中看到，block中用到的变量被作为成员变量追加到了结构体中，

```
_main_block_impl_0(void *fp, struct _main_block_desc_0 *desc, 
int _a, int _b, int flags=0) : a(_a), b(_b) {
impl.isa = &_NSConcreteStackBlock;
impl.Flags = flags;
impl.FuncPtr = fp;
Desc = desc;
}
```

在初始化的时候，也需要把a和b的值传入。

```
void (**block)() = ((void (*)())&_main_block_impl_0((void *)
_main_block_func_0, &_main_block_desc_0_DATA, a, b));
```

这里看到，在初始化的时候，把a，b值传入来初始化一个\_main\_block\_impl\_0结构体。这里需要注意，传入的是a和b的值，所以我们要在结构体中改变a和b是无效的。并且编译会报错，如果要在block中改变里面的值。有以下几种方法

1，静态变量，全局变量

```
int global_val  = 1;
static int static_global_val = 2;
int main(int argc, char * argv[]) {
static int static_val = 3;
void (^block)() = ^ {
    global_val = 10;
    static_global_val = 20;
    static_val = 30;
};
NSLog(@"%d-%d-%d",global_val,static_global_val,static_val);
block ();
NSLog(@"%d-%d-%d",global_val,static_global_val,static_val);
}
```

因为这个\_main\_block\_func\_0能直接访问静态变量，所以可以直接访问这个变量的值，也可以改变，不用担心在调用这个函数的时候，全局变量访问不到，导致错误。所以这里面在调用全局变量的时候，就是很普通的调用全局变量，没有什么不同。

局部静态变量则传的是一个指针进来。因为不用担心它在函数结束时或者其他什么地方被释放，所以可以放心的访问这个值。

```
void (*block)() = ((void (*)())&__main_block_impl_0((void *)
_main_block_func_0, &__main_block_desc_0_DATA, &static_val));
```

2,第二种方法是给参数加\_\_block属性

```
int main(int argc, char * argv[]) {
__block int block_val = 3;
void (^block)() = ^ {        
 block_val = 30;
};
NSLog(@"%d",block_val);
block ();
NSLog(@"%d",block_val);
NSLog(@"%@",block);
}
```

可以看到里面比其他多了一个这样的结构体\_Block\_byref\_block\_val\_0  
里面有：  
\_isa初始化为0，  
\_\_forwarding;//持有该实例自身的的指针  
int flags;为0  
int s\_\_Block\_byref\_block\_val\_0ize;size  
int block\_val;//存放这个变量的值  
原来是把一个局部变量，封装成了一个结构体  
赋值的时候直接给这个结构体中的这个值赋值  
\(block\_val-&gt;\_\_forwarding-&gt;block\_val\) = 30;

所以，在访问这个变量的时候，其实在访问这个结构体的这个变量。

设置在栈上的block，当“name这个名字变量”作用域结束时，block变量也会废弃。  
所以，iOS提供了将block结构体和\_block变量，复制到堆上的方法。即使block的name变量结束，那么堆上的block还可以继续访问。  
而此时，\_block变量结构体中的\_forwarding变量可以实现，无论在堆上还是在栈上。都可以正确访问\_block变量。可以理解，当把\_block变量复制到堆上的时候，\_forwarding就指向堆里中的自己。所以无论是访问栈中自己，还是堆中的自己，最终访问都是堆中的这个值。

一个Block对\_block的内存管理方式与 ARC机制完全相同。  
而\_main\_block\_desc 中的copy和dispose就是这个 \_\_block的retain和release操作。

那什么block在时候会复制到堆呢？

掉用block的copy方法。

1. block作为函数返回值返回时。

2. block调用外面的\_strong的id的类时，或用\_block时。

3. 方法中，用usingblock或者GCD中的API时。

[http://www.cocoachina.com/ios/20160307/15441.html](http://www.cocoachina.com/ios/20160307/15441.html)

### NSClassFromString加载静态库中的类什么情况是nil

如果要从静态库中实例化一个Class，需要在bulid settings中的Other Linker Flags中添加"-ObjC"标识。

### id和NSObject\*的区别

1. 我们来看看id的定义，它就是一个指针，它可以指向的类型不仅限于NSObjec。

```c
typedef struct objc_class *Class; 
typedef struct objc_object { 
    Class isa; 
} *id;
```

1. NSObject\*就是 NSObject类型的指针了，它范围较小。

3.NSObject包含了一些其他的方法，需要实现NSObject协议，可以用NSObject来表示id，但是不能用id来表示NSObject

4.id关键字在编译的时候不会被检查，而NSObject在编译的时候被被检查是否含有一些错误的方法

### Property修饰符

属性（property）提供了一种安全、便捷的方式来与这些属性\(attribute\)交互，而不需要手动编写一系列的访问方法，如果需要的话可以自定义getter和setter方法来覆盖编译器自动生成的相关方法。

自动合成getter和setter方法。当声明一个属性\(property\)的时候编译器默认情况下会自动生成相关的getter和setter方法

更好的声明一组方法。因为访问方法的命名约定，可以很清晰的看出getter和setter的用处。

属性\(property\)关键词能够传递出相关行为的额外信息。属性提供了一些可能会使用的特性来进行声明，包括assign\(vscopy\),weak,strong,atomic\(vsnonatomic\),readwrite,readonly等。

### iOS内存分配与分区

App程序启动，系统会把开启的那个App程序从Flash或ROM里面拷贝到内存（RAM），然后从内存里面执行代码。

另一个原因是CPU不能直接从内存卡里面读取指令（需要Flash驱动等等）。

**栈区（stack）：**

* 存放的局部变量、先进后出、一旦出了作用域就会被销毁；函数跳转地址，现场保护等；

* 程序猿不需要管理栈区变量的内存；

-栈区地址从高到低分配；

**堆区（heap）：**

堆区的内存分配使用的是alloc；

需要程序猿管理内存；

ARC的内存的管理，是编译器再便宜的时候自动添加 retain、release、autorelease；

堆区的地址是从低到高分配

**全局区／静态区（static）：**

包括两个部分：未初始化过 、初始化过；

也就是说，（全局区／静态区）在内存中是放在一起的，初始化的全局变量和静态变量在一块区域， 未初始化的全局变量和未初始化的静态变量在相邻的另一块区域；

eg：int a;未初始化的。int a = 10;已初始化的。

**常量区：**常量字符串就是放在这里；

**代码区**： 存放App代码；

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/1156719-1d0de5ca1edc35af.png)

在iOS中，堆区的内存是应用程序共享的，堆中的内存分配是系统负责的；

系统使用一个链表来维护所有已经分配的内存空间（系统仅仅纪录，并不管理具体的内容）；

变量使用结束后，需要释放内存，OC中是根据引用计数＝＝0，就说明没有任何变量使用该空间，那么系统将直接收回；

当一个app启动后，代码区，常量区，全局区大小已固定，因此指向这些区的指针不会产生崩溃性的错误。而堆区和栈区是时时刻刻变化的（堆的创建销毁，栈的弹入弹出），所以当使用一个指针指向这两个区里面的内存时，一定要注意内存是否已经被释放，否则会产生程序崩溃（也即是野指针报错）。

