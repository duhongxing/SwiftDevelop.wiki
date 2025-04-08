### 声明异步可抛错误函数

```swift
// 异步函数可能抛出错误
func fetchData() async throws -> Data {
    guard let url = URL(string: "https://example.com") else {
        throw NetworkError.invalidURL
    }
    let (data, _) = try await URLSession.shared.data(from: url)
    return data
}
```

### 调用与捕获错误
```swift
func process() async {
    do {
        let data = try await fetchData()
        print("数据获取成功: \(data)")
    } catch NetworkError.invalidURL {
        print("URL 无效")
    } catch {
        print("未知错误: \(error)")
    }
}

```


‌特性‌ | 同步代码 (throws) | 异步代码 (async throws)
-- | -- | --
‌错误声明‌ | func foo() throws | func foo() async throws
‌调用语法‌ | try foo() | try await foo()
‌错误传播‌ | 直接向上传递 | 通过异步上下文传递
‌并行任务处理‌ | 无原生支持 | async let / TaskGroup
‌错误捕获位置‌ | 当前线程 | 异步任务所在线程

明确错误类型‌：为不同错误定义具体的 Error 枚举，避免笼统处理。

‌避免滥用 try?‌：仅在确定需要忽略错误时使用，优先传递错误信息。

‌资源清理‌：使用 defer 确保异步函数中的资源释放（如文件句柄、网络连接）