---
title: 'C# 实战（四）：lock、Interlocked、ConcurrentDictionary、SemaphoreSlim 各管一段'
date: 2026-12-01 21:30:00
updated: 2026-12-01 21:30:00
tags:
  - C#
  - 并发
  - 多线程
  - 工程实践
categories:
  - C# 实战笔记
description: '四种同步手段各有明确的适用区间。用错不会编译报错，只会在某个深夜出一次错。附双重检查锁、非阻塞加锁、限流三个真实用法。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg4.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

四种手段，四个区间，用错都不报错，只在某天出一次事故：

| 手段 | 解决什么 | 不该用来做什么 |
|---|---|---|
| `lock` | 一小段临界区互斥 | 保护 I/O、保护整个方法 |
| `Interlocked` | 单个变量的原子读改写 | 多个变量一起改 |
| `ConcurrentDictionary` | 高频读写的共享字典 | 把它当成"复合操作自动原子" |
| `SemaphoreSlim` | **限并发**（同时最多 N 个） | 当互斥锁用（那是 `lock` 的活） |

## 一、`lock` 的本质

```csharp
lock (_gate) { ... }

// 编译后约等于
object obj = _gate;
bool lockTaken = false;
try
{
    Monitor.Enter(obj, ref lockTaken);
    ...
}
finally
{
    if (lockTaken) Monitor.Exit(obj);
}
```

三个由此推出的规矩：

1. **锁对象必须是引用类型，且私有**。锁 `this`、锁 `typeof(X)`、锁字符串字面量，都可能被外部代码抢锁；
2. **锁里不要做 I/O、不要 `await`、不要触发事件**。前者让其他线程陪你等网络；后者等于把外部代码拉进你的临界区；
3. **临界区越短越好**，只包"读-改-写"那几行。

## 二、`Monitor.TryEnter`：作业防重入

定时任务最常见的 bug 是"上一轮还没跑完，下一轮又开始了"。用 `lock` 会排队，排队意味着任务堆积。

```csharp
private readonly object _lock = new object();

public void Execute()
{
    bool locked = false;
    try
    {
        Monitor.TryEnter(_lock, 0, ref locked);   // 拿不到就立刻返回，不排队
        if (!locked)
        {
            _logger.Info("上一轮尚未结束，跳过本次");
            return;
        }

        // ... 真正的同步逻辑
    }
    finally
    {
        if (locked) Monitor.Exit(_lock);           // 拿到才需要放
    }
}
```

`TryEnter(…, 0, …)` 是"非阻塞尝试"：抢不到就当成"有人在做，我不做"。这比排队更符合"同步作业"的语义——数据晚一轮没关系，堆一堆重复任务才是灾难。

## 三、双重检查锁：会话与令牌

外部系统（比如金蝶云、企业微信、OAuth 服务）的会话有生命周期，需要一个共享的 Cookie/Token。多个作业线程同时发现"过期了"，会一起去登录——而有些系统**重复登录会让旧会话失效**，于是两个线程互相把对方顶掉，重登再重发仍然报"会话已丢失"，死循环。

```csharp
private static string _cookie = string.Empty;
private static DateTime? _lastLogin;
private static readonly object _loginLock = new object();

private void EnsureLogin()
{
    // 快路径：没锁
    if (_lastLogin.HasValue && _lastLogin.Value.AddMinutes(20) > DateTime.Now)
        return;

    lock (_loginLock)
    {
        // 双重检查：拿到锁的时候，可能别人已经登好了
        if (_lastLogin.HasValue && _lastLogin.Value.AddMinutes(20) > DateTime.Now)
            return;

        _cookie = LoginByApi();
        _lastLogin = DateTime.Now;
    }
}
```

两个细节值得记住：

- **快路径必须先检查**，否则所有调用都去抢锁，等于单线程；
- 更深一层的坑是"发送 → 判断会话失效 → 重登 → 重发"这整段也要在同一把锁里，否则 A 线程重登把 B 线程正在用的会话顶掉，重发还是失败。

## 四、`Interlocked`：别写 `_count++`

```csharp
_count++;                 // 读、加、写三步，多线程下会丢更新
Interlocked.Increment(ref _count);   // 单条 CPU 指令，原子
```

同理有 `Decrement`、`Add`、`Exchange`、`CompareExchange`。只适用于**单个变量**。两个变量要保持一致，还是得用 `lock`。

`CompareExchange` 是实现无锁 CAS 循环的基础，也是`ConcurrentDictionary` 内部用的东西。

## 五、`ConcurrentDictionary` 的边界

它保证的是**单个操作**线程安全，不保证"复合操作"。

```csharp
// 错误：读-判断-写 三步不是原子的
if (!dict.ContainsKey(key)) dict[key] = value;

// 正确写法一：GetOrAdd（注意工厂可能被执行多次，要无副作用）
dict.GetOrAdd(key, k => Create(k));

// 正确写法二：AddOrUpdate
dict.AddOrUpdate(key, addValue, (k, old) => Math.Max(old, newValue));
```

还有一个容易忽略的点：`GetOrAdd` 的工厂方法**可能被并发调用多次**（虽然只有一个结果会被放进去）。如果工厂里做了"申请 ID""写日志"这类有副作用的操作，就会重复。

## 六、`SemaphoreSlim`：限并发，不是互斥

一次请求要查多个数据源，全并发会把连接池打满；全串行又太慢。这时候要的是"最多 N 个同时"。

```csharp
private static readonly SemaphoreSlim _gate = new SemaphoreSlim(2);  // 最多 2 路

await _gate.WaitAsync(ct);
try
{
    // 查一个数据源
}
finally
{
    _gate.Release();
}
```

- `SemaphoreSlim` vs `Semaphore`：前者是纯托管的、轻量、支持 `WaitAsync`，适合进程内并发控制；后者可以跨进程（命名信号量），但要处理内核对象；
- 它不提供"同一个线程重入"的语义，也不保护数据，只控制数量；
- **`Release()` 必须写在 `finally`**，漏一次，配额就永久少一个。

## 七、死锁：四个条件同时满足才会发生

只需要破坏其中一条，最实用的是**统一加锁顺序**。真实事故往往长这样：

```csharp
// 线程 A                 // 线程 B
lock (a) {                lock (b) {
    lock (b) { ... }          lock (a) { ... }
}                         }
```

排查时的经验：死锁的线程栈里会看到两个线程各自停在 `Monitor.Enter`，且等待的对象互相指向。抓 dump（`dotnet-dump`/WinDbg）能直接看出来。

## 八、容易被追问的四点

| 追问 | 答法 |
|---|---|
| `lock` 和 `Monitor` 什么关系 | `lock` 是语法糖，编译成 `Monitor.Enter/Exit` + `try/finally`；`Monitor` 还提供 `TryEnter`、`Wait`、`Pulse` |
| 锁对象能不能是 `string` | 不能。字符串字面量会被驻留（intern），不同地方的 `"abc"` 可能是同一个对象，等于和别人共享锁 |
| `volatile` 和 `lock` 什么区别 | `volatile` 只保证可见性与不重排，**不保证原子性**；`lock` 两者都保证。退出标志位用 `volatile bool` 足够，计数器不行 |
| 异步代码里能用 `lock` 吗 | 不能 `await` 在 `lock` 块里（编译报错）。异步互斥用 `SemaphoreSlim(1,1)` 或 `AsyncLock` 这类封装 |

## 一句话

并发工具的选择标准只有一个：**你到底是在保护数据、保护顺序，还是保护数量**。想清楚这个，"该用哪个"就没得选了。
