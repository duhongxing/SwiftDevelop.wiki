final是一个关键字,用于限制类、方法、属性或下标的继承和重写。强制声明某个实体不可被继承或修改。

### final 用途
- 禁止继承
- 禁止重写
- 优化性能
对 final 标记的类或方法，编译器会使用‌静态派发‌（而非动态派发），减少运行时开销。
在性能敏感代码（如高频调用的方法）中，final 能提升执行效率。
- 保护关键逻辑
防止子类意外破坏父类的核心逻辑（如单例模式、关键算法）。

‌关键字‌ | ‌作用‌ | ‌示例‌
-- | -- | --
final | 禁止继承或重写 | final class、final func
static | 定义类级别的成员（不可重写） | static let、static func
private | 限制访问范围（与继承无关） | private var

### 注意事项
过度使用 final 会限制代码的扩展性，仅在必要时使用。

final ‌不能修饰协议‌或协议中的成员，但可以在扩展中使用。


static 和 class 关键字都可以用来声明‌类型方法‌（Type Methods）

关键字‌ | ‌适用范围‌ | ‌是否允许子类重写‌ | ‌其他特性‌
-- | -- | -- | --
static | 类、结构体、枚举 | ‌不可重写‌ | 通用类型方法，支持所有数据类型
class | ‌仅类‌ | ‌可重写‌ | 专为类的继承体系设计


‌场景‌ | ‌推荐关键字‌ | ‌示例‌
-- | -- | --
工具方法（无需继承） | static | static func formatDate() -> String
需要子类自定义的通用行为 | class | class func defaultSound() -> String
结构体/枚举的类型方法 | static | static func create() -> MyStruct
强制禁止子类修改的类方法 | static 或 class final | final class func criticalOperation()







