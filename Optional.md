Swift 的可选类型（‌Optional‌）是一种核心特性，用于表示值的存在或缺失（有值或nil）。它通过严格的类型系统和编译时检查，显著提升了代码的安全性，避免了空指针异常（Null Pointer Exception）

### 语法形式
- 声明方式：在类型后添加 ?，例如 var name: String?。
- 等价于泛型枚举 Optional<T>
```swift
enum Optional<T> {
    case none    // 无值（nil）
    case some(T) // 有值（存储实际数据）
}

```

### 内存布局
- 值类型（如 Int）的可选类型：占用的内存为原始类型大小 + 1 字节（标记是否为 nil）。
- 引用类型（如 UIView）的可选类型：存储指针，额外标记是否为 nil

### 强制解包
使用 ! 直接解包，但若值为 nil 会触发运行时错误。

### ‌可选绑定（Optional Binding）
通过 if let 或 guard let 安全解包

### ‌空合并运算符（Nil Coalescing）
提供默认值替代 nil

### 可选链式调用（Optional Chaining）
安全访问嵌套属性或方法


### 隐式解包可选类型 风险与场景‌
使用 ! 代替 ?，例如 var imageView: UIImageView!。
表示变量初始化后一定不为 nil，允许直接访问而无需解包。

若意外为 nil，访问时仍会崩溃，需确保初始化流程正确。
常见于 Interface Builder 连接的属性（@IBOutlet），或依赖外部初始化的场景。

### 与 Objective-C 的交互
- 自动桥接‌
Objective-C 的 nil 指针会被转换为 Swift 的 nil。
例如，Objective-C 方法返回的 NSString* 在 Swift 中变为 String?。

- 标记非空类型
使用 nonnull 或 NS_ASSUME_NONNULL_BEGIN/END 宏，告知 Swift 参数不可为 nil


‌特性‌ | ‌Swift 可选类型‌ | ‌Objective-C 的 nil‌
-- | -- | --
‌类型安全‌ | 强制显式处理 nil，编译时检查 | 隐式允许 nil，运行时可能崩溃
‌适用范围‌ | 所有类型（值类型、引用类型均可选） | 仅对象类型可为 nil
‌内存管理‌ | 通过枚举实现，编译器优化减少开销 | 指针直接置空，无额外标记
‌代码表达力‌ | 明确区分“无值”和“有值”逻辑 | 依赖文档或约定判断是否可为空


