类型桥接
Swift 的 String 与 Objective-C 的 NSString 可‌无缝桥接‌，在 Swift 中可直接调用 NSString 的 API‌26。
两种类型可互相转换：
```swift
func testString() {
    let s = "Swift String"
    let ocs = s as NSString
    let sws = ocs as String
} 
```
String 是 Swift 原生类型，强调‌安全性‌和‌性能‌；
NSString 是 Objective-C 的类，提供更多‌历史遗留功能‌（如复杂字符串操作。

### 区别
特性 | String（Swift） | NSString（Objective-C）
-- | -- | --
‌类型性质‌ | 结构体（值类型），传递时‌拷贝数据‌ ‌ | 类（引用类型），传递时‌共享实例‌ ‌
‌性能‌ | 更高效（结构体直接操作内存）‌ | 相对较低（需通过对象消息传递）‌
‌字符遍历‌ | 支持 for-in 遍历字符 ‌ | 需转换为字符数组再遍历 ‌
‌可变性‌ | 需用 var 声明可变，否则不可变 | 需用 NSMutableString 实现可变 ‌
‌API 设计‌ | 简洁的 Swift 风格方法（如 isEmpty）‌ | 冗长的 Objective-C 方法（如 isEqualToString:）‌

### 使用

1.优先使用 String
日常开发中，String 的性能和安全性更优，且支持‌字符遍历‌等现代特性‌34。
适合场景：
字符串拼接、切割等基础操作
需要值类型语义（如多线程数据传递）

2.特定场景使用NSString
需要调用 NSString 特有 API 时（如复杂子串匹配、正则表达式）‌
```swift
let range = (nsString as NSString).range(of: "Swift")  
```
3.类型转换注意点‌
频繁转换会导致性能损耗，应尽量减少桥接操作‌

### API差异
功能 | String 实现 | NSString 实现
-- | -- | --
‌判空‌ | str.isEmpty ‌ | str.length == 0 ‌
‌排序‌ | str.sorted() ‌ | 需手动转换为字符数组再排序 ‌
‌子串提取‌ | str.prefix(3) | substring(to: 3) ‌
‌类型转换‌ | 直接通过 as 转换 | 需显式调用构造方法 ‌

### 性能对比
‌内存占用‌：String 直接存储 Unicode 标量值，内存效率更高；
‌操作速度‌：String 的拼接、迭代速度比 NSString 快约 30%‌34。

### 内存管理
特性 | String（Swift） | NSString（Objective-C）
-- | -- | --
‌内存分配方式‌ | 栈内存（值类型）或堆内存（大字符串） | 始终堆内存（引用类型）
‌拷贝行为‌ | 写时复制（Copy-on-Write）优化 | 引用计数增减（ARC）
‌可变性影响内存‌ | 可变/不可变共享同一内存管理策略 | 可变类型（NSMutableString）需独立内存管理
‌内存管理机制‌ | 自动内存管理（Swift 编译器优化） | 自动引用计数（ARC）

#‌## String‌
作为‌值类型‌，默认优先在栈上分配内存（对小字符串）
大字符串或跨线程使用时自动切换到堆内存
**写时复制（Copy-on-Write）‌**：
多个变量引用相同字符串时共享内存
当任一变量尝试修改内容时，才会创建新副本

### ‌NSString
作为‌类（引用类型）‌，始终在堆内存分配
**‌引用计数（ARC）:**
拷贝操作增加引用计数
不可变类型（NSString）的拷贝是浅拷贝（共享内存）

String 通过‌值类型+写时复制‌机制实现高效内存管理，而 NSString 依赖‌引用计数+堆内存分配‌。

### 避免 Swift 中 String 的过度拷贝
使用 inout 参数避免中间拷贝
优先返回子字符串视图

避免连续使用 + 操作符
```swift
// ❌ 低效方式（多次拷贝）
var result = ""
for i in 1...1000 {
    result += String(i) // 每次循环可能触发 COW
}

// ✅ 高效方式（预分配内存）
var buffer = ""
buffer.reserveCapacity(4000) // 预分配内存空间
for i in 1...1000 {
    buffer.append(String(i)) // 减少内存重分配
}
```

使用 withUTF8 直接操作底层缓冲区
```swift
let hugeString = getHugeText()
hugeString.withUTF8 { buffer in
    // 直接操作原始字节缓冲区
    parseBytes(buffer) // 无拷贝
}
```

文件处理时使用 Data 类型
```swift
let url = Bundle.main.url(forResource: "big", withExtension: "txt")!
let data = try! Data(contentsOf: url) // 二进制读取

// 按需转换为 String
let chunk = data.subdata(in: 0..<1024)
let partialString = String(decoding: chunk, as: UTF8.self)

```

避免频繁创建子字符串
```swift
let log = "[2023] User login: success"

// ❌ 低效方式
let year1 = String(log.prefix(6)) // 创建新 String

// ✅ 高效方式
let yearRange = log.startIndex..<log.index(log.startIndex, offsetBy: 6)
let year2 = log[yearRange] // Substring（共享内存）
```



