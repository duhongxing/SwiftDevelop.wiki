### COW
1. 共享内存
多个变量引用同一份数据时，底层内存共享

2. 延迟拷贝
当任意一个变量尝试‌修改数据‌时，才会真正执行内存拷贝

3. 引用计数控制
底层通过引用计数判断是否需要拷贝
当引用计数 >1 且发生写操作时触发拷贝

### COW 的触发条件

场景 | 是否触发 COW | 说明
-- | -- | --
赋值操作（let b = a） | ❌ | 仅复制指针
只读访问（a.isEmpty） | ❌ | 不修改数据
可变方法调用（append） | ✅ | 检查引用计数后决定是否拷贝
结构体属性修改 | ✅ | 需通过 mutating 方法实现

### 引用计数检测
isKnownUniquelyReferenced‌ 是 Swift 中用于‌判断对象引用计数是否为 1‌ 的关键函数，主要用于实现‌写时复制（Copy-on-Write, COW）‌机制

```swift
final class Box<T> { var value: T } // 内部容器类

struct MyString {
    private var _box: Box<String>

    mutating func append(_ str: String) {
        if !isKnownUniquelyReferenced(&_box) {
            // 有多个引用时拷贝
            _box = Box(_box.value) 
        }
        _box.value.append(str)
    }
}
```


### 自定义 COW 类型实现
```swift
final class Ref<T> {
    var value: T
    init(_ value: T) { self.value = value }
}

struct MyCOWArray<T> {
    private var ref: Ref<[T]>
    
    init(_ elements: [T]) {
        ref = Ref(elements)
    }
    
    mutating func append(_ element: T) {
        if !isKnownUniquelyReferenced(&ref) {
            ref = Ref(ref.value) // 触发拷贝
        }
        ref.value.append(element)
    }
}

// 使用示例
var arr1 = MyCOWArray([1,2,3])
var arr2 = arr1         // 共享 ref
arr2.append(4)          // 触发拷贝，arr1.ref != arr2.ref
```

### COW 的注意事项
- 隐式拷贝风险
- 引用类型污染
- 多线程安全问题 
COW 依赖引用计数的原子性操作; 需用锁或串行队列保证线程安全。

COW 的本质是‌用引用类型实现值类型语义‌，通过：
内部使用类实例存储数据
写操作前检查引用计数
必要时创建新副本
这种机制在Swift 标准库的 String、Array、Dictionary 等类型中广泛应用，使得值类型在保持语义安全性的同时，获得了接近引用类型的性能。
