CAShapeLayer 是一个继承自 CALayer 的一个子Layer。

CAShapeLayer 有一个特别好用的属性，`path`。我们可以里用`UIBezierPath`&`CAShapeLayer`的`.path`属性，画出我们任意希望显示的图形。并且搭配 CAShapeLayer 的`strokeBegin`&`strokeEnd`属性。

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/2701794-d96d2a6c57592968.png)

```c
/**
 1. CAShaperLayer : CALayer.
 2. CALayer 是可以做动画的，所以 CAShapeLayer 也可以做动画。
 3. CAShapeLayer 是 CALayer ，不是 UIView 所以，不能接受事件。
 */
- (void)cashapeLayer {

    CAShapeLayer *shapeLayer = [[CAShapeLayer alloc] init];
    shapeLayer.frame = CGRectMake(0, 64, 200, 200);
    // 和背景色不冲突？
    shapeLayer.backgroundColor = [UIColor orangeColor].CGColor;

    // 设置描边颜色
    shapeLayer.strokeColor = [UIColor blackColor].CGColor;
    // 设置填充颜色
    shapeLayer.fillColor = [UIColor greenColor].CGColor;
    // 发现，这两个属性并没什么乱用。
    // 类似于描边、填充等属性，必须作用在路径上。

    [self.view.layer addSublayer:shapeLayer];
}
```

CAShapeLayer 搭配 UIBezierPath 使用，才是最适合的做法。我们可以使用 UIBezierPath 绘制出自己需要的图形，并设置到 CAShapeLayer 上，来达到绘制 CAShapeLayer 的目的。

```c
/**
 使用路径绘制 CAShape
 因为用到了 贝塞尔曲线，所以就可以使用核心绘图的一些参数。
 比如，线宽、描边、填充等。
 */
- (void)shapeLayerUserPath {
    CAShapeLayer *shapeLayer = [[CAShapeLayer alloc] init];
    // 创建路径
    UIBezierPath *path = [UIBezierPath bezierPath];
    [path moveToPoint:CGPointMake(10, 80)];
    [path addLineToPoint:CGPointMake(100, 80)];
    [path addLineToPoint:CGPointMake(100, 180)];
    [path addLineToPoint:CGPointMake(10, 180)];
    [path addLineToPoint:CGPointMake(10, 80)];
    // [path closePath]; // 闭合路径
    // 设置 CAShapeLayer 的绘制路径
    shapeLayer.path = path.CGPath;

    // 有路径了，就可以设置填充颜色，线的样式，描边颜色等。
    shapeLayer.strokeColor = [UIColor purpleColor].CGColor;
    // CAShapeLayer 如果是闭合路径，那么默认的填充颜色是黑色。
    // shapeLayer.fillColor = [UIColor orangeColor].CGColor;
    shapeLayer.fillColor = [UIColor whiteColor].CGColor;
    shapeLayer.lineWidth = 10; // 线宽
    shapeLayer.lineJoin = @"round"; // 线头样式
    shapeLayer.lineCap = @"round"; // 折现结合处样式

    [self.view.layer addSublayer:shapeLayer];
}
```

```c
+ (instancetype)bezierPath;

// 根据一个Rect画一个矩形曲线
+ (instancetype)bezierPathWithRect:(CGRect)rect;

/**
 *  根据一个Rect画一个椭圆曲线  Rect为正方形时画的是一个圆
 *  @param rect CGRect一个矩形
 */
+ (instancetype)bezierPathWithOvalInRect:(CGRect)rect;

/**
 *  根据一个Rect画一个圆角矩形曲线   当Rect为正方形时且Radius等于边长一半时画的是一个圆
 *  @param rect         CGRect一个矩形
 *  @param cornerRadius 圆角半径
 */
+ (instancetype)bezierPathWithRoundedRect:(CGRect)rect cornerRadius:(CGFloat)cornerRadius; // rounds all corners with the same horizontal and vertical radius

typedef NS_OPTIONS(NSUInteger, UIRectCorner) {

    UIRectCornerTopLeft     = 1 << 0,

    UIRectCornerTopRight    = 1 << 1,

    UIRectCornerBottomLeft  = 1 << 2,

    UIRectCornerBottomRight = 1 << 3,

    UIRectCornerAllCorners  = ~0UL

};
/**
 *  根据一个Rect针对四角中的某个或多个角设置圆角
 *
 *  @param rect        CGRect一个矩形
 *  @param corners     允许指定矩形的部分角为圆角，而其余的角为直角，取值来自枚举 
 *  @param cornerRadii  指定了圆角的半径，这个参数的取值是 CGSize 类型，也就意味着这里需要给出的是椭圆的半径。
 */
+ (instancetype)bezierPathWithRoundedRect:(CGRect)rect byRoundingCorners:(UIRectCorner)corners cornerRadii:(CGSize)cornerRadii;

/**
 *  以某个中心点画弧线
 *  @param center     指定了圆弧所在正圆的圆心点坐标
 *  @param radius     指定了圆弧所在正圆的半径
 *  @param startAngle 指定了起始弧度位置  注意: 起始与结束这里是弧度 
 *  @param endAngle   指定了结束弧度位置  
 *  @param clockwise  指定了绘制方向，以时钟方向为判断基准   看下图
 */
+ (instancetype)bezierPathWithArcCenter:(CGPoint)center radius:(CGFloat)radius startAngle:(CGFloat)startAngle endAngle:(CGFloat)endAngle clockwise:(BOOL)clockwise;

/**
 *  根据CGPath创建并返回一个新的UIBezierPath对象
 *  @param CGPath CGPathRef
 */
+ (instancetype)bezierPathWithCGPath:(CGPathRef)CGPath;

- (instancetype)init NS_DESIGNATED_INITIALIZER;
- (nullable instancetype)initWithCoder:(NSCoder *)aDecoder NS_DESIGNATED_INITIALIZER;

// Returns an immutable CGPathRef which is only valid until the UIBezierPath is further mutated.
// Setting the path will create an immutable copy of the provided CGPathRef, so any further mutations on a provided CGMutablePathRef will be ignored.
@property(nonatomic) CGPathRef CGPath;
- (CGPathRef)CGPath NS_RETURNS_INNER_POINTER CF_RETURNS_NOT_RETAINED;

// Path construction

/**
 *  设置第一个起始点到接收器
 *  @param point 起点坐标
 */
- (void)moveToPoint:(CGPoint)point;

/**
 *  附加一条直线到接收器的路径
 *  @param point 要到达的坐标
 */
- (void)addLineToPoint:(CGPoint)point;

/**
 *  该方法就是画三次贝塞尔曲线的关键方法，以三个点画一段曲线，一般和moveToPoint:配合使用。其实端点为moveToPoint:设置，终止端点位为endPoint；。控制点1的坐标controlPoint1，这个参数可以调整。控制点2的坐标是controlPoint2。
 *
 *  @param endPoint      终点坐标
 *  @param controlPoint1 控制点1
 *  @param controlPoint2 控制点2  看下图
 */
- (void)addCurveToPoint:(CGPoint)endPoint controlPoint1:(CGPoint)controlPoint1 controlPoint2:(CGPoint)controlPoint2;

/**
 *  画二次贝塞尔曲线，是通过调用此方法来实现的。一般和moveToPoint:配合使用。endPoint终端点，controlPoint控制点，对于二次贝塞尔曲线，只有一个控制点
 *  @param endPoint     终点坐标
 *  @param controlPoint 控制点  看下图
 */
- (void)addQuadCurveToPoint:(CGPoint)endPoint controlPoint:(CGPoint)controlPoint;

/**
 *  添加一个弧线 与bezierPathWithArcCenter:radius:startAngle:endAngle:clockwise:区别是bezierPathWithArcCenter它是初始化一个弧线,addArcWithCenter是添加一个弧线,共同点就是参数都一样
 *  @param center     指定了圆弧所在正圆的圆心点坐标
 *  @param radius     指定了圆弧所在正圆的半径
 *  @param startAngle 指定了起始弧度位置
 *  @param endAngle   指定了结束弧度位置
 *  @param clockwise  指定了绘制方向，以时钟方向为判断基准
 */
- (void)addArcWithCenter:(CGPoint)center radius:(CGFloat)radius startAngle:(CGFloat)startAngle endAngle:(CGFloat)endAngle clockwise:(BOOL)clockwise NS_AVAILABLE_IOS(4_0);

/**
 *  闭合线使用这个方法起始点与终点将相连
 */
- (void)closePath;
```

`+ (instancetype)bezierPathWithArcCenter:(CGPoint)center radius:(CGFloat)radius startAngle:(CGFloat)startAngle endAngle:(CGFloat)endAngle clockwise:(BOOL)clockwise;`

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/20160504181755630.png)

`- (void)addCurveToPoint:(CGPoint)endPoint controlPoint1:(CGPoint)controlPoint1 controlPoint2:(CGPoint)controlPoint2;`

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/20160504181631612.png)

`- (void)addQuadCurveToPoint:(CGPoint)endPoint controlPoint:(CGPoint)controlPoint;`

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/20160504181640742.png)

```c
/**

 *  移除所有坐标点

 */

- (void)removeAllPoints;



// Appending paths

// 添加一个paths UIBezierPath

- (void)appendPath:(UIBezierPath *)bezierPath;



// Modified paths

// 创建并返回一个与当前路径相反的新的贝塞尔路径对象

- (UIBezierPath *)bezierPathByReversingPath NS_AVAILABLE_IOS(6_0);



// Transforming paths

// 用指定的仿射变换矩阵变换路径的所有点

- (void)applyTransform:(CGAffineTransform)transform;



// Path info

// 该值指示路径是否有任何有效的元素。

@property(readonly,getter=isEmpty)BOOL empty;

// 路径包括的矩形

@property(nonatomic,readonly)CGRect bounds;

// 图形路径中的当前点

@property(nonatomic,readonly)CGPoint currentPoint;

// 接收器是否包含指定的点

- (BOOL)containsPoint:(CGPoint)point;



// Drawing properties

// 线宽

@property(nonatomic)CGFloat lineWidth;



typedef CF_ENUM(int32_t, CGLineCap) {

    kCGLineCapButt,  默认的

    kCGLineCapRound, 轻微圆角

    kCGLineCapSquare 正方形

};

// 端点类型

@property(nonatomic)CGLineCap lineCapStyle;



typedef CF_ENUM(int32_t, CGLineJoin) {

    kCGLineJoinMiter, 默认的表示斜接

    kCGLineJoinRound, 圆滑衔接

    kCGLineJoinBevel  斜角连接

};

// 连接类型

@property(nonatomic)CGLineJoin lineJoinStyle;



// 最大斜接长度   斜接长度指的是在两条线交汇处内角和外角之间的距离

@property(nonatomic)CGFloat miterLimit;// Used when lineJoinStyle is kCGLineJoinMiter
```

![](https://raw.githubusercontent.com/l1966540314/iOS-Notes/master/Img/20160504181653597.png)

最大斜接长度   斜接长度指的是在两条线交汇处内角和外角之间的距离

 只有lineJoin属性为kCALineJoinMiter时miterLimit才有效

边角的角度越小，斜接长度就会越大。

为了避免斜接长度过长，我们可以使用miterLimit属性。

如果斜接长度超过miterLimit的值，边角会以lineJoin的"bevel"即kCALineJoinBevel类型来显示

```c
// 确定弯曲路径短的绘制精度的因素

@property(nonatomic)CGFloat flatness;

// 一个bool值指定even-odd规则是否在path可用

@property(nonatomic)BOOL usesEvenOddFillRule;// Default is NO. When YES, the even-odd fill rule is used for drawing, clipping, and hit testing.


// 设置线型 可设置成虚线

CGFloat pattern[] = {1,1};

- (void)setLineDash:(nullableconst CGFloat *)pattern count:(NSInteger)count phase:(CGFloat)phase;

//  检索线型

- (void)getLineDash:(nullableCGFloat *)pattern count:(nullableNSInteger *)count phase:(nullableCGFloat *)phase;



// Path operations on the current graphics context 当前图形上下文中的路径操作：

// 填充颜色

- (void)fill;



// 利用当前绘图属性沿着接收器的路径绘制

- (void)stroke;



// These methods do not affect the blend mode or alpha of the current graphics context

// 用指定的混合模式和透明度值来描绘受接收路径所包围的区域

- (void)fillWithBlendMode:(CGBlendMode)blendMode alpha:(CGFloat)alpha;



// 使用指定的混合模式和透明度值沿着接收器路径。绘制一行

- (void)strokeWithBlendMode:(CGBlendMode)blendMode alpha:(CGFloat)alpha;



// 剪切被接收者路径包围的区域该路径是带有剪切路径的当前绘图上下文。使得其成为我们当前的剪切路径

- (void)addClip;
```

来源：[https://www.jianshu.com/p/71a9c7ac52a6](https://www.jianshu.com/p/71a9c7ac52a6)

[https://blog.csdn.net/u014286994/article/details/51316941](https://blog.csdn.net/u014286994/article/details/51316941)

