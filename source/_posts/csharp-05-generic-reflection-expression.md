---
title: 'C# 实战（五）：泛型、反射、表达式树——三种"类型不确定"的解法'
date: 2026-12-01 22:00:00
updated: 2026-12-01 22:00:00
tags:
  - C#
  - 泛型
  - 反射
  - 表达式树
categories:
  - C# 实战笔记
description: '类型在编译期已知用泛型，运行期才知道用反射，需要"把代码当数据构造"用表达式树。三者成本差几个数量级，别用错场合。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg1.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

三个词经常被混着说，其实是三种不同的东西：

| 手段 | 决定的时机 | 典型场景 | 成本 |
|---|---|---|---|
| 泛型 | **编译期**（类型作为参数） | 通用容器、通用查询、通用映射 | 几乎为 0（值类型会为每个 T 生成一份） |
| 反射 | **运行期**（按名字找成员） | 把 `DataTable`/JSON 映射成实体、插件加载 | 慢一个数量级，需缓存 |
| 表达式树 | **运行期**（把代码构造成数据结构） | 动态拼查询条件、给 ORM 传谓词 | 构造有开销，但求值接近原生 |

判断标准很简单：**如果你在写代码的时候就知道类型，用泛型；类型来自字符串/数据库/配置文件，用反射；要把"代码"本身交给别人执行，用表达式树。**

## 一、泛型：`where T : new()` 背后的代价

最典型的通用映射：

```csharp
public static List<T> ToList<T>(this DataTable table) where T : class, new()
{
    var props = typeof(T).GetProperties(BindingFlags.Public | BindingFlags.Instance);
    var list = new List<T>(table.Rows.Count);

    foreach (DataRow row in table.Rows)
    {
        var item = new T();
        foreach (var p in props)
        {
            if (!table.Columns.Contains(p.Name) || row[p.Name] == DBNull.Value) continue;
            p.SetValue(item, Convert.ChangeType(row[p.Name], p.PropertyType));
        }
        list.Add(item);
    }
    return list;
}
```

`new()` 约束意味着编译器不保证有无参构造函数以外的东西，运行时要靠 `Activator.CreateInstance`（也就是 `new T()` 在 IL 里的实现）。这比直接 `new` 慢，但可接受。

**真正该优化的是反射，不是泛型**：上面每次调用都 `GetProperties()` 一次，列表一万行就是一万次反射。缓存起来：

```csharp
private static readonly ConcurrentDictionary<Type, PropertyInfo[]> _cache = new();
var props = _cache.GetOrAdd(typeof(T), t => t.GetProperties(BindingFlags.Public | BindingFlags.Instance));
```

### 泛型约束的几个实用形式

```csharp
where T : class            // 引用类型，可判 null
where T : struct           // 值类型，避免装箱
where T : new()            // 可无参构造
where T : IComparable<T>   // 可比较
where T : notnull          // 不可为 null（NULL 可空性分析用）
```

还有一个常被忽略的点：**泛型类里的静态字段，每个封闭类型各有一份**。`Foo<int>.Count` 和 `Foo<string>.Count` 是两个不同的变量——这可以用来做"每类型一份缓存"，也可能是不易察觉的 bug。

## 二、反射：把"名字"变成"成员"

两处典型用法。

**1. 按属性顺序做位置映射**（对接外部系统的动态表单，返回的是 `List<List<object>>`，没有列名只有下标）：

```csharp
var props = typeof(T).GetProperties();      // 顺序即声明顺序
var map = new Dictionary<int, string>();
for (int i = 0; i < props.Length; i++) map[i] = props[i].Name;

// 解析时
for (int i = 0; i < row.Count; i++)
    obj.SetValue(map[i], row[i]);           // obj.SetValue 是自定义扩展，内部仍走 PropertyInfo
```

这类代码的脆弱点在于**"属性顺序"其实是隐式契约**：有人在实体中间插一个属性，映射就整体错位。更好的做法是显式标注（`[Column(0)]`）。

**2. 访问私有字段**（读第三方组件的内部状态）：

```csharp
var field = typeof(SomeLib).GetField("m_workBook",
    BindingFlags.NonPublic | BindingFlags.Instance);
var wb = field?.GetValue(instance);
```

能用，但要清楚代价：依赖私有实现，对方升级就断。项目里用它是为了绕过第三方库没暴露的接口，注释里必须写清楚原因。

**反射的性能经验**：`GetProperties()` 可以缓存，`SetValue` 的缓慢来自装箱与参数校验。真要快，用 `Delegate.CreateDelegate` 把属性访问器编译成强类型委托，或者直接用表达式树/源生成器。

## 三、表达式树：把"代码"当数据传

ORM 的 `Where(x => x.Status == 1)` 之所以能变成 SQL，是因为它接收的不是 `Func<T,bool>`（编译好的委托），而是 `Expression<Func<T,bool>>`（一段可解析的树）。

项目里的用法是**动态拼 OR 条件**：

```csharp
private static Expression<Func<T, bool>> OrElse<T>(
    Expression<Func<T, bool>> left, Expression<Func<T, bool>> right)
{
    var param = Expression.Parameter(typeof(T), "x");
    var body = Expression.OrElse(
        Expression.Invoke(left, param),
        Expression.Invoke(right, param));
    return Expression.Lambda<Func<T, bool>>(body, param);
}
```

为什么不用 `Expression.OrElse(left.Body, right.Body)` 直接拼？

因为两棵树的 `ParameterExpression` 不是同一个实例，拼出来的树会报"参数未绑定"。常见修法是写一个 `ParameterReplacer : ExpressionVisitor` 把右树的参数替换成左树的参数——比 `Invoke` 更干净，但代码更长。

> 顺带一个真实教训：如果 ORM 在拼 SQL 时给 `OR` 条件**忘了加括号**，`A OR B AND C` 会被 SQL 的优先级解释成 `A OR (B AND C)`，筛选条件静默失效——界面正常、结果全错。这类 bug 靠读代码很难发现，只能靠"断言返回条数"的接口测试。

## 四、怎么选：一个判断流程

```
类型在写代码时就知道？
├── 是 → 泛型
└── 否 → 类型来自哪里？
          ├── 字符串/配置/反射（运行期"找成员"） → 反射（记得缓存）
          └── 要给别的库当"代码"执行（拼谓词、拼 SQL） → 表达式树
```

## 五、容易被追问的三点

| 追问 | 答法 |
|---|---|
| 泛型会不会装箱 | 泛型本身不装箱；但 `where T : struct` 约束下若转成 `object`/接口，就会装箱。`List<int>` 内部是 `int[]`，不装箱 |
| `Expression<Func<T,bool>>` 能编译成委托吗 | 能，`.Compile()` 之后是普通委托，可缓存复用；但编译本身有开销，高频调用才值得 |
| 反射能不能访问私有成员 | 能（`BindingFlags.NonPublic`），在 .NET Core 上受 `InternalsVisibleTo` 与 AOT 裁剪影响；AOT 环境下大量反射会失效 |

## 一句话

泛型是**免费的抽象**，反射是**昂贵的灵活**，表达式树是**可控的代码生成**。绝大多数"性能问题"都是把反射用在了热路径上，而绝大多数"架构问题"都是该用泛型的地方全用了 `object`。
