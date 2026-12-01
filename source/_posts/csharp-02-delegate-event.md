---
title: 'C# 实战（二）：委托与事件——订阅了不解绑，代码不会报错，但会慢慢变慢'
date: 2026-12-01 20:30:00
updated: 2026-12-01 20:30:00
tags:
  - C#
  - 委托与事件
  - 工程实践
categories:
  - C# 实战笔记
description: '委托是类型，事件是封装。真正的坑不在语法，而在生命周期：发布者比订阅者活得久，订阅者就永远不会被回收。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg2.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

`event` 的语法五分钟就能学会，真正让人栽跟头的是两件事：**生命周期**和**触发时机**。

- 发布者比订阅者活得久 → 订阅者永远不被回收（内存泄漏，但看不出来）；
- 在锁里或遍历中触发事件 → 订阅者里抛异常或改列表，直接炸。

## 一、委托、事件、`EventHandler` 的关系

一句话：**委托是"方法的类型"，事件是"加了访问控制的委托字段"**。

```csharp
// 委托类型：描述"什么样的方法可以挂上来"
public delegate void DataUpdatedHandler(Device device);

// 事件：对外只暴露 += / -=，外部不能直接调用、不能整体赋 null
public event Action<Device> DataUpdated;

// 泛型版本，带"谁触发的"和"参数包"
public event EventHandler<SpectralDataEventArgs> OnSpectralDataReceived;
```

为什么项目里两种都出现？

| 形式 | 适用 | 项目中的例子 |
|---|---|---|
| `Action<T>` | 只有一个参数、不需要发送者 | 设备读到新数据：`event Action<clsDevice> DataUpdated` |
| `Action<string, bool>` | 两个语义参数，比包一个类更省事 | 报警变化：`event Action<string, bool> AlarmChanged` |
| `EventHandler<TArgs>` | 要区分发送者、参数以后可能扩展 | 光谱采集：`event EventHandler<SpectralDataEventArgs> OnSpectralDataReceived` |

规范上新代码优先 `EventHandler<T>`：加字段不破坏签名。老代码里的 `Action<T>` 也没错，只是后续要加参数时得改所有订阅点。

## 二、委托当参数：比接口轻量的"回调"

事件是"一对多"的通知，委托参数是"一对一"的策略注入。项目里有两处很典型：

```csharp
// 构造查询时把"加条件"这段变化抽出去，调用方决定怎么加
private List<T> Query<T>(Action<SqlBuilderCore<T>> buildConditions) { ... }

// 工作簿由谁创建交给调用方：.xls 用 HSSF，.xlsx 用 XSSF
public static DataTable ExcelToTable(FileStream fs, string sheet, Func<IWorkbook> createWorkbook)
```

`Action<>` 用于"做点什么"，`Func<>` 用于"产出点什么"。比定义一个只有一个方法的接口轻，比自己写 `if/else` 分支更好扩展。

## 三、坑一：不解绑就是泄漏

```csharp
public class ChartWindow
{
    public ChartWindow(DeviceService svc)
    {
        svc.DataUpdated += OnDataUpdated;   // 订阅
    }
    // 窗口关闭了，但 svc 还活着，还拿着 ChartWindow 的引用
}
```

`svc.DataUpdated` 内部的委托链持有 `ChartWindow` 的实例引用。只要 `svc` 活着，`ChartWindow` 及其控件树、图片、缓冲区全都回收不了。表现是：开开关关十几次图表窗口，进程内存只涨不降。

三条规矩：

1. **成对出现**：`+=` 的地方附近就要能看到 `-=`；
2. **短生命周期订阅用 `try/finally`**：临时订阅（比如"等这一条数据"）必须在 `finally` 里解绑；
3. **窗体/控件订阅外部服务，在 `FormClosed` 或 `Dispose` 里解绑**。

```csharp
// 临时的、一次性的订阅，标准写法
void Handler(object? s, SpectralDataEventArgs e) => tcs.TrySetResult(e.Data);
service.OnSpectralDataReceived += Handler;
try { return await tcs.Task; }
finally { service.OnSpectralDataReceived -= Handler; }
```

## 四、坑二：触发时机

**不要在遍历中直接 `Invoke`。** 订阅者在自己的处理逻辑里再订阅/退订，会让正在遍历的委托链发生变化。

```csharp
// 先取快照，再逐个触发；单个订阅者异常不能拖垮其他人
var handlers = DataUpdated;
if (handlers == null) return;

foreach (var h in handlers.GetInvocationList())
{
    try { ((Action<Device>)h)(device); }
    catch (Exception ex) { _logger.Error(ex, "订阅者处理异常"); }
}
```

**不要在锁里触发。** 事件处理是"外部代码"，你无法保证它不回来抢同一把锁——那就是死锁的经典写法。

**跨线程触发要封送。** 采集线程触发事件，订阅者是 WinForms 控件：

```csharp
if (control.InvokeRequired)
    control.BeginInvoke(new Action(() => UpdateUi(data)));
else
    UpdateUi(data);
```

用 `BeginInvoke` 而不是 `Invoke`：前者是"排队"，后者会阻塞采集线程等 UI 处理完。高频采集下用 `Invoke`，串口收包会被 UI 拖慢，最后表现为"数据延迟越来越高"。

## 五、事件与异常

事件是"一对多"，所以**一个订阅者抛异常，后面的订阅者就收不到通知**（直接沿调用栈抛出）。这就是上面写 `try/catch` 包每个 handler 的原因。

反过来，如果业务上确实需要"全部成功或全部失败"，那就不该用事件，应该用返回 `Task` 的方法加 `Task.WhenAll`。

## 六、容易被追问的三点

| 追问 | 答法 |
|---|---|
| 事件和委托字段的区别 | 事件对外只允许 `+=`/`-=`，外部不能调用、不能赋 `null`；委托字段是公开的，谁都能清空整条链 |
| 为什么 `-=` 要找"同一个方法实例" | 委托的比较是"目标对象 + 方法"，实例方法每次取 `new Action(...)` 是不同的委托，但 `==` 会按目标和方法的组合比较，所以 `-=` 仍然有效 |
| 弱事件（WeakEventManager）是什么 | 让发布者用弱引用持有订阅者，从而不阻止 GC。代价是行为变得隐晦，项目里没引入——用显式 `-=` 更可控 |

## 一句话

事件本身没有性能问题，**是"订阅关系"的生命周期有问题**。写 `+=` 的时候顺手想一下"谁先死"，能省掉后面一整类玄学问题。
