在 Swift 中，defer 关键字用于在当前作用域（如函数、循环、条件语句块）‌退出前‌执行特定的清理或收尾代码。其核心价值在于‌确保代码执行‌，无论作用域是通过 return、throw 还是其他方式退出
使用场景
- 资源释放
确保打开的资源（如文件、网络连接、锁）在使用后被正确关闭，避免内存泄漏或资源争用。
```swift
func readFile() {
    let file = openFile()
    defer {
        closeFile(file) // 确保文件关闭
    }
    // 处理文件内容（可能抛出错误）
}

```
- 锁的获取与释放
```swift
let lock = NSLock()
func criticalTask() {
    lock.lock()
    defer {
        lock.unlock() // 确保解锁
    }
    // 执行需要同步的操作
}
```
- 数据库事务处理
```swift
func saveData() throws {
    startTransaction()
    defer {
        if hasError {
            rollback() // 出错时回滚
        } else {
            commit()   // 成功时提交
        }
    }
    // 执行数据操作（可能抛出错误）
}

```
- 临时状态重置
```swift
func testExample() {
    let originalValue = Config.value
    Config.value = 100 // 修改配置
    defer {
        Config.value = originalValue // 测试后恢复原值
    }
    // 执行测试逻辑
}

```
- 日志记录
```swift
func processData() {
    defer {
        print("函数执行完毕")
    }
    // 数据处理逻辑
}

```
### 执行顺序‌
多个 defer 语句按‌反向顺序‌执行（后进先出），类似栈结构。
```swift
func testDefer() {
    defer {
        print("first defer")
    }
    
    defer {
        print("second defer")
    }
}
// 输出：
second defer
first defer
```
### 作用域范围
defer 仅在当前代码块（如 if、for、函数）内有效。
```swift 
func scopeExample() {
    if condition {
        defer { print("条件分支内的 defer") }
    }
    defer { print("函数级的 defer") }
}
// 条件分支内的 defer 先执行
```
###  ‌返回值的影响
defer 中修改的变量‌不会影响‌已确定的返回值。
```swift
func testReturn() -> Int {
    var value = 10
    defer { value = 20 }
    return value // 返回 10
}
```
### 错误处理
即使作用域因错误退出，defer 仍会执行。
```swift
func errorHandling() throws {
    defer { print("清理资源") }
    throw SomeError() // 抛出错误后仍执行 defer
}

```
### 避免滥用
性能敏感场景‌：defer 可能引入额外开销（如堆分配），高频调用时需谨慎。

‌条件性清理‌：在 defer 内部通过条件判断控制是否执行操作。
```swift
func conditionalCleanup(needsCleanup: Bool) {
    defer {
        if needsCleanup {
            // 按需清理
        }
    }
}
```

‌场景‌ | ‌示例‌ | ‌核心目的‌
-- | -- | --
资源释放 | 文件、网络连接关闭 | 避免泄漏
线程安全 | 锁的获取与释放 | 防止死锁
状态管理 | 数据库事务提交/回滚 | 保证数据一致性
测试与调试 | 全局状态恢复、日志记录 | 维护环境稳定性
复杂函数退出点 | 多个 return 或 throw 前的统一操作 | 减少重复代码

将 defer 紧跟在资源获取代码之后，提高可读性。

避免在 defer 中执行耗时或可能失败的操作。

结合 do-catch 和错误处理机制，确保程序健壮性。

### 嵌套 defer 的执行规则
‌- 作用域限定‌：

内层 defer 的作用域是‌外层 defer 的闭包内部‌。
外层 defer 的代码执行完毕后，才会执行内层 defer。
‌
- 执行顺序‌：

同一作用域中的 defer 按‌反向顺序‌执行。
嵌套的 defer 会在其所在代码块退出前触发。
