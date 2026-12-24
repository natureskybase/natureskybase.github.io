---
title: RAII 深度学习
date: 2026-12-24
tags: [C++, RAII]
categories: C++
description: RAII入门学习
---

### RAII

**RAII（Resource Acquisition Is Initialization）** 就是让对象自己管资源：构造时拿到，析构时释放。对象离开作用域时，析构函数会自动执行，所以内存能被正确释放。

离开作用域常见两种情况：`return` 和 `throw`。`throw` 之后，后面手写的 `delete` 不会执行，但已经构造好的局部对象仍会析构。

**常见内存错误：**

- 泄漏：申请了，忘了释放
- 重复释放：同一块资源释放两次
- 悬空指针：已经释放，后面还在用
- 异常跳过释放：`throw` 把后面的释放语句跳过了

`std::string`、`std::vector` 这类类型本身就是 RAII。自己写类时，把释放写进析构函数即可。

### unique_ptr

`unique_ptr` 只允许一个指针拥有这块内存。它管的是**某一个对象**，这个类仍然可以创建很多对象。

拷贝构造和拷贝赋值都不允许：

```cpp
unique_ptr(const unique_ptr&) = delete;            // 拷贝构造
unique_ptr& operator=(const unique_ptr&) = delete; // 拷贝赋值
```

`= delete` 的意思是这个函数被删掉了，调用就会编译失败。如果允许拷贝，两个 `unique_ptr` 会指向同一块内存，析构时释放两次。

所有权转移用 `std::move`：

```cpp
uniqueptr1 = std::move(uniqueptr2);
```

转移后 `uniqueptr2` 变成空，由 `uniqueptr1` 负责释放。

- `get()`：取出内部裸指针，所有权还在 `unique_ptr` 手里
- `reset()`：取消管理，同时删除内存
- `reset(ptr)`：先删掉当前内存，再接管 `ptr`。`ptr` 是对象指针，比如 `new int(1)`
- `release()`：取消 `unique_ptr` 对内存的管理，但不删除内存。返回的指针如果没有被另一个智能指针接住，就要自己释放，否则会泄漏

引用或裸指针可以指向 `unique_ptr`，也可以指向它管理的对象，但这只是借用，所有权还在原来的 `unique_ptr` 上。

### shared_ptr

`shared_ptr` 允许几个指针共同拥有同一块内存。每多一个 `shared_ptr` 指向它，引用计数加 1；少一个，计数减 1。计数变成 0 时，对象析构。

```cpp
auto a = std::make_shared<int>(42); // 计数 = 1
auto b = a;                         // 计数 = 2
```

`use_count()` 可以查看当前计数。

循环引用：两个对象用 `shared_ptr` 互相指向对方，计数就降不到 0，析构函数不会执行。

```cpp
struct Node {
  std::shared_ptr<Node> next;
};

void leak_cycle() {
  auto a = std::make_shared<Node>();
  auto b = std::make_shared<Node>();
  a->next = b;
  b->next = a;
}  // a、b 离开作用域后，两个 Node 还互相指着，内存泄漏
```

离开函数后：

- 变量 `a` 没了，但 `b->next` 还指向第一个 Node，计数是 1
- 变量 `b` 没了，但 `a->next` 还指向第二个 Node，计数是 1

父子节点互相用 `shared_ptr` 指对方，也是同一种泄漏。

### weak_ptr

`weak_ptr` 可以指向 `shared_ptr` 管理的对象，但不增加引用计数，所以不拥有这块内存。

把环上的一条边改成 `weak_ptr`，循环引用就能解开：

```cpp
struct Node {
  std::weak_ptr<Node> next;
};
```

使用前先 `lock()`。对象还在，就得到一个临时的 `shared_ptr`；对象已经释放，就得到空指针。

```cpp
if (auto p = node->next.lock()) {
  // 对象还在
}
```
