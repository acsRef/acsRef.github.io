---
title: 'C# 实战（三）：把"重连"写成状态机，而不是一堆 if-else'
date: 2026-12-01 21:00:00
updated: 2026-12-01 21:00:00
tags:
  - C#
  - 多线程
  - 工控
  - 工程实践
categories:
  - C# 实战笔记
description: '多设备采集的核心不是"读数据"，是"设备掉线之后怎么活着"。三态状态机 + 计数退避，比任何一次性的异常处理都可靠。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg3.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

工业现场的上位机，**90% 的代码是在处理"不正常"**：拔线、断电、闪断、站号冲突、总线被占用。

如果重连逻辑写成"`Read()` 里 `catch` 到异常就 `Thread.Sleep` 再试一次"，那么它一定会退化成：要么疯狂重试把 CPU 打满，要么一次失败就永久放弃。正确做法是把它收进一个**显式状态机**。

## 一、三态：Init / Read / Timeout

```csharp
public enum Runstatus { enInit, enRead, enTimeout }

public override void Run()
{
    while (!StopFlag)
    {
        switch (RunStatus)
        {
            case Runstatus.enInit:
                if (Connect()) { RunStatus = Runstatus.enRead; ConnectNo = 0; }
                else if (++ConnectNo > 5) { RunStatus = Runstatus.enTimeout; ConnectNo = 0; }
                break;

            case Runstatus.enRead:
                if (!Read()) { Disconnect(); RunStatus = Runstatus.enInit; }
                break;

            case Runstatus.enTimeout:
                if (++ConnectNo > 100) { RunStatus = Runstatus.enInit; ConnectNo = 0; }
                break;
        }
        Thread.Sleep(15);
    }
}
```

三个状态各自的含义要说清楚，这是设计而不是随手写的：

| 状态 | 含义 | 退出条件 |
|---|---|---|
| `Init` | 尝试建立连接（打开串口 / TCP 连接） | 成功 → `Read`；连续失败 5 次 → `Timeout` |
| `Read` | 正常轮询数据 | 读失败 → 断开并回 `Init` |
| `Timeout` | 冷却期，等设备回来 | 计数到 100 后再去试一次 |

`Timeout` 状态就是**退避**：不在设备断电的时候每秒重连十次，而是先安静一段时间。这个状态看起来"什么也没做"，但它是避免总线被无谓占用、避免日志被刷爆的关键。

## 二、每台设备一个线程，而不是一个线程扫所有设备

多设备采集有两种架构：

| 方案 | 优点 | 致命缺点 |
|---|---|---|
| 一个定时器/线程轮询所有设备 | 线程少、好管理 | **最慢的那台会拖死全部**；一个串口超时，所有设备的刷新周期一起崩 |
| 每台设备一个独立线程 | 故障隔离，节奏互不影响 | 线程数随设备增长（25 台 = 25 个线程） |

25 个线程对现代机器不算什么，而"一台坏了全厂看不到数"是致命的。所以选隔离。

代价也要认：线程之间**不能共享可变的采集状态**，只能通过事件/内存映射把结果送出去。

## 三、单块失败不等于整机失败

一次轮询往往要读好几个寄存器块（实时值、状态、参数）。正确的粒度是：

```csharp
bool anySuccess = false;
foreach (var block in blocks)
{
    short[] data = null;
    try { data = ReadHoldingRegisters(block.StartAddress, block.Length); }
    catch (Exception ex) { _log.Warn($"块 {block.StartAddress} 读取失败: {ex.Message}"); }
    if (data == null) continue;          // 这一块失败，跳过，不影响其他块

    Array.Copy(data, 0, buffer, block.StartAddress - 40001, block.Length);
    anySuccess = true;
}
return anySuccess;                        // 全都失败才认为设备掉线
```

如果每个块失败都 `return false`，那么"某个可选寄存器不支持"就会被误判成"设备掉线"，表现为设备反复重连、日志刷屏。

## 四、扫描周期：别每轮都读全量

25 台设备 × 每台 40 个寄存器 = 一轮上千次 Modbus 交互，在 19200 波特率下要好几秒。结果是"数据永远慢半拍"。

做法是给每个数据块配一个扫描周期，按需读取：

```csharp
foreach (var block in blocks)
{
    if (block.ScanTime > 0 && stopwatch.Elapsed - block.LastRead < TimeSpan.FromMilliseconds(block.ScanTime))
        continue;                        // 还没到这个块的周期，跳过
    block.LastRead = stopwatch.Elapsed;
    // ... 读这一块
}
```

实时值 200ms、状态量 1s、参数 5s——**总线带宽才能留给真正需要快的那部分**。

## 五、跨线程更新界面

采集线程不能碰控件。标准写法是封送到 UI 线程：

```csharp
// 后台线程里
this.BeginInvoke(new Action(() => UpdateLabels()));

// 或者用定期节拍合并刷新：不要每收到一个数据点就刷一次界面
if (stopwatch.Elapsed > updateInterval)
{
    BeginInvoke(new MethodInvoker(UpdateAllDevices));   // 100ms 一次
    stopwatch.Restart();
}
```

高频数据一定**攒着刷**。50ms 一个点、25 台设备，就是每秒 500 次 `BeginInvoke`，UI 消息队列会直接堵住，看起来比不刷新还卡。

## 六、退出时怎么优雅停

```csharp
StopFlag = true;                       // 先置位，让所有线程的 while 退出
device.SetStopFlag(true);
if (!Task.WhenAll(tasks).Wait(TimeSpan.FromSeconds(3)))
    _log.Warn("部分采集线程未在 3 秒内退出");
```

要点：

1. 用**一个可见的 `volatile bool`**（或 `CancellationToken`）通知退出，而不是 `Thread.Abort`（.NET Core 已不支持，且会破坏资源）；
2. 退出前先 `StopFlag = true`，再等线程结束，最后才关串口；
3. 等待要有超时，否则一个卡在 `Read` 里的线程会让进程关不掉。

## 七、容易被追问的四点

| 追问 | 答法 |
|---|---|
| 为什么不直接用 `Timer` | `Timer` 回调可能重叠执行（上一次还没结束下一次就来了），采集这种有状态的操作用它容易串数据；独立线程 + 循环天然串行 |
| 25 个线程会不会太多 | 这些线程绝大部分时间在 `Thread.Sleep(15)` 或阻塞读串口，几乎不占 CPU；真正的瓶颈是总线带宽不是线程数 |
| `Thread.Sleep(15)` 为什么是 15ms | 总线轮询的最小间隔，非精确节拍。精确节拍要用 `Stopwatch` 算差值，而不是靠 `Sleep` 累加 |
| 设备一直不回来怎么办 | 停在 `Timeout` 状态，界面显示 `###` 并在状态栏提示"连接失败 延迟连接"，而不是让程序假装有数据 |

## 一句话

状态机的价值不在于"代码好看"，而在于**每一种异常都有明确的去处**：失败去哪、等多久、什么时候回来。没有这个东西，重连逻辑迟早会写成一团连自己都不敢改的 `if`。
