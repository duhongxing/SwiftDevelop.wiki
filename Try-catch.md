错误处理基于 ‌显式抛出、静态检查、模式匹配‌ 的机制，其核心是通过 throws、try、catch 和 Error 协议实现。

### 错误定义
```swift
enum DuError: Error {
    case timeout
    case invalidUrl
}
```

### 抛出错误
```swift
func fetchData() throws -> Data {
    throw DuError.invalidUrl
    return Data()
}
```
### 捕获错误
```swift
func testTryCatch() {
    do {
        let data = try fetchData()
    } catch DuError.timeout {
        print("超时")
    } catch {
        print("其他错误")
    }
}
```

1. ‌错误传递‌
‌编译时检查‌：
Swift 强制要求调用 throws 函数时必须使用 try，否则无法编译。编译器会静态检查所有可能的错误路径。

‌运行时传递‌：
当抛出错误时，Swift 通过 ‌返回值或特定寄存器‌ 传递错误（非传统异常机制），性能开销低。

如果函数返回普通类型（如 Int），错误会通过 ‌隐式返回的 Result 类型‌ 传递。
如果函数返回 Void，错误通过 ‌错误指针‌ 传递。
2. ‌控制流转移‌
抛出错误后，程序立即退出当前函数作用域，‌逐层向上查找最近的 catch 块‌。
与 C++/Java 的异常机制不同，Swift 的栈展开（Stack Unwinding）‌不涉及析构函数‌


‌特性‌ | Swift | Java/C++
-- | -- | --
‌错误类型‌ | 显式声明 throws | 检查型异常（Checked Exceptions）
‌性能开销‌ | 几乎为零 | 栈展开开销高
‌资源释放‌ | 依赖 defer | 析构函数自动调用
‌错误处理强制‌ | 编译时静态检查 | 部分强制（检查型异常）


