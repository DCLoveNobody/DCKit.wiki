- 遇到相关方法没有执行有以下几种情况
```
1.方法在方法列表后面，导致一直无法执行(分类)
2.方法被子类重写
3.遇到问题不要慌，多看方法栈
```
- `objc_setAssociatedObject`中的`key`是取指针地址
```
objc_setAssociatedObject(id _Nonnull object, const void * _Nonnull key,
                         id _Nullable value, objc_AssociationPolicy policy)
```
- 全局常量定义小心重名，须加前缀
- 对象`isa`指向类对象`objc_class`，类对象是个单例，在应用程序范围类，类对象只有一个实例
- `==`比较的是指针，对象相同`hash`必然相等，`hash`相等值未必相等
- `NSMutableArray` `NSMutableDictionary ` `NSCache` 添加对象都会使对象引用计数加一