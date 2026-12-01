---
title: 'C# 实战（一）：async/await 的真正价值，是把事件回调接成可编排的任务'
date: 2026-12-01 20:00:00
updated: 2026-12-01 20:00:00
tags:
  - C#
  - 异步
  - 工程实践
categories:
  - C# 实战笔记
description: '设备通信这类"发命令、等事件"的 API 天生不适合 await。用 TaskCompletionSource 把回调桥接成任务，顺带解决超时、取消和事件泄漏三个问题。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg1.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

异步不等于"到处写 `await`"。真正难的是：**你手上只有一个事件，没有任何返回 `Task` 的 API**。设备通信几乎全是这种形态——发出命令，等设备的 `DataReceived` 事件把数据推回来。

这一篇讲怎么用 `TaskCompletionSource` 把事件桥接成可 `await` 的任务。这不是炫技，它同时解决了三个实际问题：超时、取消、事件泄漏。

## 一、事件式 API 的原始形态

```csharp
_serialPort.DataReceived += OnDataReceived;

SendReadRequest(0x0350, 4);
// 然后呢？数据还没到。
```

`SendReadRequest` 返回时，设备可能还在处理命令。只有两种"笨办法"：

1. `Thread.Sleep` 或定时器轮询缓冲区——浪费时间、精度差，而且 UI 线程会被拖死；
2. 在事件里直接写业务逻辑——回调一多就无法复用、无法组合，也无法统一处理超时。

这两种写法我都写过，最后都会变成"每个调用点各写一套状态判断"。

## 二、桥接：TaskCompletionSource

核心思路是：**在事件到达那一刻，把结果交给一个 `Task`**，调用方只关心这个 `Task`。

```csharp
public async Task<SpectralData> AcquireAsync(CancellationToken ct = default)
{
    // 关键点 1：让后续逻辑不要跑在设备线程上
    var tcs = new TaskCompletionSource<SpectralData>(
        TaskCreationOptions.RunContinuationsAsynchronously);

    void Handler(object? sender, SpectralDataEventArgs e)
    {
        if (e.IsSuccess) tcs.TrySetResult(e.Data!);
        else tcs.TrySetException(new InvalidOperationException(e.ErrorMessage));
    }

    OnDataReceived += Handler;

    try
    {
        await SendCommandAsync(ct);

        using var timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        timeoutCts.CancelAfter(TimeSpan.FromSeconds(5));
        using var reg = timeoutCts.Token.Register(() => tcs.TrySetCanceled());

        return await tcs.Task;
    }
    finally
    {
        OnDataReceived -= Handler;   // 关键点 4：必须解绑
    }
}
```

四个要点，每一个都对应一个真实踩过的坑：

**1. 用 `TrySet*` 而不是 `Set*`**
超时、数据到达、异常三者是竞争关系。谁先到谁赢，后到的必须被安静地忽略。用 `SetResult` 会抛 `InvalidOperationException`，而这个异常会从**设备线程**里冒出来，堆栈完全看不懂。

**2. `RunContinuationsAsynchronously` 不能省**
默认情况下，`await` 之后的续体会在"设置结果的那个线程"上同步执行。也就是说 `TrySetResult` 是在串口接收线程里调用的，你的界面更新逻辑会直接在接收线程上跑——轻则卡住收包，重则跨线程操作 UI 抛异常。

**3. 超时要用 `CancellationTokenSource`，不要用 `Task.WhenAny(task, Task.Delay)`**
后者只是"你不再等了"，底层请求还在跑，事件迟早还会回来，下一次采集就会拿到串台的脏数据。`CreateLinkedTokenSource` 同时接上了调用方的取消。

**4. `finally` 里必须 `-=`**
事件源（服务对象）的生命周期通常比一次调用长得多。只要不解绑，闭包、`TaskCompletionSource`、以及它引用的整个调用栈都会一直被持有。短时间看不出问题，跑一天之后内存曲线会给出答案。

## 三、`async void` 的边界

WinForms 的按钮事件处理器签名只能是 `void`，所以只能写成 `async void`。规则是：**`async void` 只出现在最外层的界面事件处理器上**，进来之后立刻转 `Task` 并 `try/catch` 全包。

```csharp
private async void TsbStop_Click(object sender, EventArgs e)
{
    try
    {
        tsbStop.Enabled = false;          // 先做防重入，再做异步
        await StopAllDevicesAsync();
    }
    catch (Exception ex)
    {
        CWriteTrace.WriteErr(ex);          // async void 里漏出去就是进程崩溃
    }
    finally
    {
        tsbStop.Enabled = true;
    }
}
```

`async void` 的异常不会被任何人 await 到，它会直接抛到同步上下文（UI 消息循环），表现就是"点一下按钮程序没了"。所以业务代码一律返回 `Task`。

## 四、桥接之后能得到什么

改造前后的差别不在"代码短了"，而在**能不能组合**：

```csharp
var dark   = await AcquireAsync(ct);          // 暗光谱
var white  = await AcquireAsync(ct);          // 参考白板
var sample = await AcquireAsync(ct);          // 样品
var abs    = SpectralCalculation.ProcessFullSpectrum(sample, white, dark);
```

每一步都可能超时、都可能被用户取消，但调用方只需要一个 `try/catch (OperationCanceledException)`，不需要知道底下用的是串口还是 TCP。

## 五、容易被追问的四个点

| 追问 | 答法 |
|---|---|
| `TaskCompletionSource` 和 `Task.FromResult` 什么区别 | 前者是"还没好，先把壳给你"，后者是"已经好了"。前者可以被多次尝试设置结果，后者是只读的现成结果 |
| 为什么 `TrySetResult` 返回 bool | 用来判断"是不是我赢了这次竞争"。比如超时先到，数据后到时可以直接丢弃，不用记状态 |
| `ConfigureAwait(false)` 什么时候必须加 | 库代码（不碰 UI、不依赖同步上下文）应加；UI 层和事件处理器里不要加，否则续体跑到线程池上，改控件就抛异常 |
| 取消之后底层请求还在跑 | 这是这类桥接的天然缺陷。补偿手段是：取消时给设备补发一条"停止"命令，并在下一次采集前清空接收缓冲 |

## 一句话

`async/await` 解决的是**编排**问题，不是"性能"问题。真正的难点永远在边界上：事件什么时候到、什么时候不来、来了要不要、走的时候有没有留下引用。
