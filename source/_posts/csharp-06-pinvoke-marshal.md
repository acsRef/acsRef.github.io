---
title: 'C# 实战（六）：P/Invoke 与 Marshal——托管与非托管之间的那道墙'
date: 2026-12-01 22:30:00
updated: 2026-12-01 22:30:00
tags:
  - C#
  - P/Invoke
  - 跨平台
categories:
  - C# 实战笔记
description: '调原生库不难，难在内存所有权：谁分配的、谁释放、用哪个函数释放。错了不会立刻报错，会在几十次调用之后堆损坏。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg2.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

P/Invoke 的语法很简单，事故几乎全出在**内存所有权**上：

- 你分配的内存，你释放（`AllocHGlobal` → `FreeHGlobal`）；
- 库分配的内存，必须用库指定的释放函数（`FreeCoTaskMem` 还是 `FreeHGlobal`，取决于它的分配方式）；
- 释放必须写在 `finally`，否则异常路径就是泄漏。

另外，**跨平台**还要处理库名、调用约定、架构三件事。

## 一、两种加载方式

```csharp
// 方式一：编译期绑定（DllImport）
[DllImport("libModelCal.dll", CallingConvention = CallingConvention.Cdecl)]
private static extern double predict(IntPtr input, int length, IntPtr modelPath);

// 方式二：运行期加载（推荐跨平台）
NativeLibrary.Load(dllPath);          // .NET Core 3.0+
// 之后再调用 DllImport 声明的函数即可
```

为什么要"先 `Load` 再 `DllImport`"？因为 `DllImport("libModelCal.dll")` 把库名写死了，Linux 上根本没有这个文件。做法是：按平台算出真实路径（`libModelCal.dll` / `libModelCal.so`），先 `NativeLibrary.Load` 把它载入进程，之后 `DllImport` 里的逻辑名就能被解析到。

```csharp
bool isWindows = RuntimeInformation.IsOSPlatform(OSPlatform.Windows);
string path = Path.Combine(baseDir, "ModelScal",
    isWindows ? "Windows/libModelCal.dll" : "Linux/libModelCal.so");
NativeLibrary.Load(path);
```

## 二、调用约定：`Cdecl` 还是 `StdCall`

默认在 Windows x86 上是 `StdCall`，而绝大多数 C 库导出的是 `Cdecl`。写错的表现很微妙：参数错位、栈被破坏、程序在返回时莫名崩溃。

```csharp
[DllImport("libModelCal.dll", CallingConvention = CallingConvention.Cdecl)]
```

x64 上两者通常是同一套调用约定，所以"32 位正常、64 位也不报错"——这正是问题容易被忽略的原因。

## 三、内存：三个坑

**1. 传入数组要用 `IntPtr` 中转**

`double[]` 不能直接传给 C 的 `double*`（除非用 `[In]/[Out]` 封送）。手写版本：

```csharp
IntPtr ptr = Marshal.AllocHGlobal(sizeof(double) * input.Length);
try
{
    Marshal.Copy(input, 0, ptr, input.Length);
    return predict(ptr, input.Length, modelPathPtr);
}
finally
{
    Marshal.FreeHGlobal(ptr);          // 必须与 Alloc 配对
}
```

**2. 返回指针由谁释放，必须查文档**

```csharp
IntPtr resultPtr = SNV(inputPtr, length);
try
{
    var result = new double[length];
    Marshal.Copy(resultPtr, result, 0, length);
    return result;
}
finally
{
    // 取决于库里用的是 malloc 还是 CoTaskMemAlloc
    Marshal.FreeCoTaskMem(resultPtr);   // 用错这里 = 堆损坏，且往往延后爆发
}
```

如果拿不准，就**不要释放**——对一次性的小数组来说，泄漏一点比破坏堆安全得多。这条要看具体库的文档，别猜。

**3. 字符串要指定编码**

```csharp
IntPtr p = Marshal.StringToHGlobalAnsi(path);   // ANSI（C 库通常要这个）
try { ... }
finally { Marshal.FreeHGlobal(p); }
```

用 `StringToHGlobalUni` 配 `FreeHGlobal` 也能释放，但 C 侧按 `char*` 读会读成乱码或半截。

## 四、结构体与指针宽度

传结构体时要显式控制布局：

```csharp
[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Ansi)]
struct Config
{
    public int Width;
    public int Height;
    [MarshalAs(UnmanagedType.ByValTStr, SizeConst = 64)]
    public string Name;
}
```

`IntPtr` 的宽度随进程位数变化（x86 是 4 字节，x64 是 8 字节）。如果 C 侧头文件里用的是 `int` 存指针，64 位下就会被截断——这类 bug 只在 ARM64/x64 上出现，非常难查。

## 五、跨平台发布要带对文件

原生库不会被 NuGet 自动带走，必须按 RID 复制：

```xml
<ItemGroup Condition="'$(RuntimeIdentifier)' == 'win-x64'">
  <None Update="ModelScal\Windows\libModelCal.dll">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
<ItemGroup Condition="'$(RuntimeIdentifier)' == 'linux-x64' OR '$(RuntimeIdentifier)' == 'linux-arm64'">
  <None Update="ModelScal\Linux\libModelCal.so">
    <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

ARM64 上必须用 **aarch64 版本**的 `.so`，x64 的库加载会直接失败（`DllNotFoundException` 或格式错误）。

## 六、容易被追问的四点

| 追问 | 答法 |
|---|---|
| `DllNotFoundException` 和 `EntryPointNotFoundException` 怎么区分 | 前者是"文件找不到/架构不对"，后者是"文件在但导出函数名不对"（C++ 有名字改编，C 没有） |
| 为什么释放用错会延后崩溃 | 两种分配器（CRT 堆 / COM 任务内存）各自维护元数据，用错释放函数会污染堆头，下一次分配才炸 |
| GC 会不会回收非托管内存 | 不会。`AllocHGlobal` 不在 GC 管辖范围，必须手动释放；`SafeHandle` 可以用终结器兜底，但别依赖它 |
| 性能上有什么注意 | 每次 P/Invoke 有固定开销（几十纳秒级），逐元素调用（比如一万次 `add`）会很慢，应该改批量接口 |

## 一句话

P/Invoke 的难点从来不是"怎么调"，而是"**谁的东西、谁来放**"。写的时候固定问自己两句话：这块内存是谁分配的？异常的时候它会被释放吗？
