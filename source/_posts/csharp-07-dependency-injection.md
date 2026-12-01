---
title: 'C# 实战（七）：依赖注入真正解决的问题是"生命周期"，不是"解耦"'
date: 2026-12-01 23:00:00
updated: 2026-12-01 23:00:00
tags:
  - C#
  - 依赖注入
  - Autofac
  - 架构设计
categories:
  - C# 实战笔记
description: '会写构造函数注入只是入门。真正的分水岭是：这个对象该活多久、由谁负责释放、作用域边界在哪里。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg3.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

"依赖注入 = 把 `new` 挪到构造函数外面"——这句话只对了一半，而且是最不重要的那一半。

DI 真正管的是三件事：

1. **对象活多久**（生命周期）
2. **谁负责释放**（`IDisposable` 的归属）
3. **作用域边界在哪**（一次请求 / 一次操作 / 整个进程）

搞不清楚这三点，DI 只会把"看得见的耦合"变成"看不见的耦合"。

## 一、三种生命周期

| 生命周期 | 含义 | 该放什么 | 常见误用 |
|---|---|---|---|
| `Singleton` | 整个进程一个实例 | 无状态的配置、缓存、连接池、日志器 | 放有状态的对象（会导致数据串台） |
| `Scoped` | 每个作用域一个实例 | 数据库上下文、事务、请求上下文 | 被单例持有（见第三节） |
| `Transient` | 每次解析都新建 | 轻量、无状态、用完即弃 | 放昂贵的对象（每次重建连接池） |

判断依据是**状态**：有没有"只属于这一次操作"的数据。有，就是 `Scoped`。

## 二、Autofac：特性装配 + 每请求一个作用域

平台里的服务不用手写 `RegisterType`，而是靠特性自动装配：

```csharp
[CommonService]      // 单例
[InstanceService]    // 每次解析一个新实例（配合作用域）
public class CdcProcessScheduler : CommonService, ICdcProcessSchedulerService
{
    public ILifetimeScope IOCContainer { get; set; }
    public CdcProcessScheduler(ILifetimeScope container) => IOCContainer = container;

    public void Initilizate()   // 宿主启动时调用
    {
        new Thread(ThdRun) { IsBackground = true }.Start();
    }
}
```

容器由宿主进程设置到静态字段上，每个 gRPC 请求自己开一个作用域：

```csharp
using var scope = BinContainerService.IOCContainer.BeginLifetimeScope();
var dbClient = scope.Resolve<IDataBaseService>();
var sysConfig = scope.Resolve<ISysConfigService>();
// ... 用完之后 scope 释放，Scoped 实例跟着释放
```

**为什么每个请求都要开作用域？** 因为数据库客户端、事务对象这些是"一次请求一份"的。如果全局共享一个，就会出两类事故：并发请求互相覆盖状态；`Dispose` 时把别人正在用的连接关掉。

`using` 是关键——不写 `using`，`Scoped` 对象就不会被释放，连接泄漏。

## 三、最容易出的事故：单例持有 Scoped

```csharp
public class CacheService              // Singleton
{
    private readonly DbContext _db;    // Scoped
    public CacheService(DbContext db) => _db = db;   // ☠️ 捕获依赖
}
```

单例活到进程结束，`DbContext` 就跟着活到进程结束。表现：

- 第一次能用，后面开始报"连接已关闭""对象已释放"；
- 并发时不报错但数据错乱（同一个上下文被多线程共用）。

这类问题叫 **captive dependency**（捕获依赖）。.NET 8 的内置容器在开发环境下会直接抛异常提示，Autofac 也可以开启校验，但**最可靠的还是设计时就想清楚**：单例只能依赖单例。

## 四、.NET 内置 DI：桌面程序也能用

`Microsoft.Extensions.DependencyInjection` 不是 Web 专属：

```csharp
var services = new ServiceCollection();
services.AddTransient<MainWindowViewModel>();
services.AddSingleton<IMessageBoxService, MessageBoxService>();
services.AddSingleton<IPasswordVerificationService, PasswordVerificationService>();
var provider = services.BuildServiceProvider();
```

注意两个细节：

- **`BuildServiceProvider()` 之后不要再改注册表**。常见错误是"先 build 拿 provider，再往 `services` 里加注册，再 build 一次"——拿到的是两个互不相干的容器，注册不生效；
- `ServiceProvider` 本身是 `IDisposable`，退出时要 `Dispose`，否则 `Singleton` 里持有的资源不会释放。

## 五、什么时候不该用 DI

DI 不是越多越好：

| 场景 | 建议 |
|---|---|
| 纯计算工具类（无状态、无依赖） | 静态方法即可，别为它建接口 |
| 值对象、DTO | 直接 `new`，它们不该由容器创建 |
| 热路径（每秒几十万次） | 容器解析有开销，缓存实例或用工厂 |
| 只有一种实现、且永远不会换 | 接口的价值是测试替身，如果没有测试，接口只是噪音 |

## 六、容易被追问的四点

| 追问 | 答法 |
|---|---|
| 构造函数注入 vs 属性注入 vs 方法注入 | 构造函数注入是唯一能保证"对象创建即完整"的方式；属性注入适合可选依赖（如日志器），Autofac 支持但容易忘检查 null |
| 服务定位器（Service Locator）有什么问题 | 依赖关系从签名里消失了，看构造函数不知道它需要什么，也无法单测替换。`IOCContainer.Resolve` 到处写就是反模式 |
| `Transient` 对象里的 `IDisposable` 谁来释放 | 被容器解析出来的，容器负责；但如果是 `Transient` 且被 `Singleton` 持有，就会一直不释放 |
| 怎么验证注册对不对 | 启动时解析一次根对象（"smoke test"），让配置错误在启动时暴露，而不是在某个深夜的业务路径上 |

## 一句话

DI 的收益不在"好换实现"，在于**把对象的生死交给一个统一的地方管**。写注册代码时唯一要回答的问题是：这个对象该活多久？
