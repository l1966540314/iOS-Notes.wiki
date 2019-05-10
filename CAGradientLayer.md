```c
@property(nullable, copy) NSArray *colors;
//此数组存放需要渐变的颜色的CGColorRef对象。可以做成动画。
@property(nullable, copy) NSArray*locations;
//一个可选的NSNumber对象的数组，定义每个对象的位置在范围0,1中，渐变作为一个值停止。值必须单调递增。如果给定一个nil数组，则假设在0,1范围内均匀分布。可以做成动画。
@property CGPoint startPoint;
@property CGPoint endPoint;
//当绘制到图层的时候，渐变的起始点和结束点,范围都在0~1之间
@property(copy) NSString *type;
渐变梯度,目前只有一种kCAGradientLayerAxial
```

`layer坐标系统`

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/2309286-a32e86c494878031.png)

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/180840433795365.png)

```c
- (void)viewDidLoad
{
    [super viewDidLoad];

    CAGradientLayer *colorLayer = [CAGradientLayer layer];
    colorLayer.frame    = (CGRect){CGPointZero, CGSizeMake(200, 200)};
    colorLayer.position = self.view.center;
    [self.view.layer addSublayer:colorLayer];

    // 颜色分配
    colorLayer.colors = @[(__bridge id)[UIColor redColor].CGColor,
                          (__bridge id)[UIColor greenColor].CGColor,
                          (__bridge id)[UIColor blueColor].CGColor];
    
    // 颜色分割线
    colorLayer.locations  = @[@(0.25), @(0.5), @(0.75)];
    
    // 起始点
    colorLayer.startPoint = CGPointMake(0, 0);
    
    // 结束点
    colorLayer.endPoint   = CGPointMake(1, 0);
}
```

[https://www.jianshu.com/p/c01ddf130aea](https://www.jianshu.com/p/c01ddf130aea)

