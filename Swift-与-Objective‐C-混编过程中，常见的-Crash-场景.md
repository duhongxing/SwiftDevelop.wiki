### 类型转换错误
不可变与可变类型误用‌
‌场景‌：将 Objective-C 中声明的不可变类型（如 NSDictionary）当作 Swift 的可变类型（Dictionary）使用，导致运行时崩溃‌

```objective-c
// Objective-C 代码
@property (nonatomic, strong) NSDictionary *ocDict;
```
```swift
// Swift 代码（错误）
var swiftDict = ocDict as! [String: Any] // 强制解包可能崩溃
swiftDict["key"] = "value" // 修改不可变字典导致 EXC_BAD_ACCESS
```

### 线程同步问题
DispatchGroup 不平衡调用‌
‌场景‌：在并发任务中，DispatchGroup.enter() 和 DispatchGroup.leave() 未严格配对，导致 EXC_BREAKPOINT 崩溃‌。

使用 ‌原子计数器‌ 或封装工具类确保 enter/leave 配对‌。

推荐改用 Swift 的 async/await 或 TaskGroup 替代传统 GCD 代码‌。

### 并发模型冲突
CheckedContinuation 多次恢复‌
‌场景‌：在 Swift 异步代码中，通过 withCheckedContinuation 包装 Objective-C 回调时，多次调用 resume 导致崩溃‌

‌修复方案‌：
确保回调仅执行一次，使用 defer 或标志位防止重复调用‌。
改用 withTaskCancellationHandler 处理取消逻辑。

### 内存管理问题
Core Foundation 对象所有权‌
‌场景‌：Objective-C 返回的 CFTypeRef 未正确桥接到 Swift 的 ARC 管理，导致野指针。

### 错误处理遗漏
Swift throws 未在 Objective-C 处理‌
‌场景‌：Swift 方法声明为 throws，但 Objective-C 调用时未处理 NSError，导致未捕获异常。


‌工具‌ | ‌适用场景‌ | ‌参考方案‌
-- | -- | --
‌Address Sanitizer‌ | 检测内存访问越界、野指针 | 开启 Xcode 中的 ASan 选项‌
‌Thread Sanitizer‌ | 发现数据竞争和线程同步问题 | 适用于 DispatchGroup 问题‌
‌Xcode Breakpoints‌ | 定位 EXC_BAD_ACCESS 崩溃点 | 设置异常断点

### 最佳实践

- 统一线程模型‌：优先使用 Swift 的 async/await 替代 GCD，减少混编复杂度‌。

- 静态代码分析‌：启用 Xcode 的 ‌“Strict Checking”‌ 模式，提前发现类型不匹配‌。

- 渐进迁移‌：将关键模块逐步从 Objective-C 迁移至 Swift，减少混编边界‌

