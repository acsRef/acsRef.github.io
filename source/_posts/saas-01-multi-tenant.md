---
title: 'SaaS 改造（一）：一套代码同时跑"本地化"和"多租户"——我们的双模部署是怎么做的'
date: 2026-12-01 23:30:00
updated: 2026-12-01 23:50:00
tags:
  - SaaS
  - 多租户
  - 架构设计
  - 权限控制
categories:
  - SaaS 改造
description: '隔离不做在行上，做在库上。经销商报备审批系统的 SaaS 改造：用 AcctOption 表识别部署形态，AcctId 沿 gRPC 头一路透传，数据库、文件、后台任务三个落点各自隔离。'
photos:
  - 'https://wsrv.nl/?url=cdn.jsdelivr.net/gh/DragonBaby308/cdn@2.1/img/bg/bg4.jpg&w=1200&output=jpg&q=80'
---

## 先说结论

很多 SaaS 改造文章默认一个前提：**共享表 + 每行一个 `TenantId`**。我们这条路不是。

经销商报备审批系统（`SelfDealerSys`）的现实约束是：**同一套代码要同时卖给两类客户**——一类自己部署在自己机房（单租户，本地化），一类走我们的 SaaS（多租户）。所以改造的核心不是"加租户列"，而是**让两种部署形态共存，且互不干扰**。

三件事定下来，后面就顺了：

| 决策 | 我们的选择 |
|---|---|
| 隔离粒度 | **库级**（每租户一个库，平台按 `AcctId` 路由），不是行级 |
| 租户识别 | `AcctOption` 表 + 库名比对，**运行期判定**，不靠配置开关 |
| 上下文传递 | gRPC Metadata 的 `AcctId` 头，落到 `ServerInfor.AccId`，全链路透传 |

## 一、两种形态，怎么在运行期认出来

本地化和 SaaS 的差别，本质是"当前进程该连哪个库"。

```csharp
private List<AcctTask> GenerateTasks(IDataBaseService dbClient, DatabaseType dbType, ServerInfor serverInfor)
{
    serverInfor.AccId = null;   // 先清空，避免上层带进来的脏值

    var acctOptions = LoadAcctOptionPara(dbClient, dbType, serverInfor, b =>
        b.AndWhere(s => s.IsService == false || s.IsService == null));

    var tasks = new List<AcctTask>();

    // ① 没有任何租户记录 → 本地化
    if (!acctOptions.Any())
    {
        tasks.Add(GenerateTask(null, dbClient, dbType, serverInfor));
    }
    // ② 只有一条记录 → 可能是本地化（历史部署留了一条），也可能是单租户 SaaS
    else if (acctOptions.Count == 1)
    {
        var dbParam = AcctHelper.GetDbParam(dbClient, dbType, serverInfor, CommonService.BusinessKey);

        if (string.IsNullOrEmpty(dbParam.DBName))                       // 没配库 → 本地化
            tasks.Add(GenerateTask(null, dbClient, dbType, serverInfor));
        else if (dbParam.DBName.Equals(serverInfor.DataBase,
                     StringComparison.CurrentCultureIgnoreCase))        // 配的库就是当前库 → 本地化
            tasks.Add(GenerateTask(null, dbClient, dbType, serverInfor));
        else                                                            // 配了别的库 → SaaS
            tasks.Add(GenerateTask(acctOptions[0].AcctId, dbClient, dbType, serverInfor));
    }
    // ③ 多条 → SaaS，每个租户一个任务
    else
    {
        foreach (var item in acctOptions)
            tasks.Add(GenerateTask(item.AcctId, dbClient, dbType, serverInfor));
    }

    return tasks;
}
```

**为什么第 ② 种情况要单独判断库名？** 因为历史本地化客户升级上来的库里，`AcctOption` 往往已经有一条记录了（实施时随手建的）。如果只看"有没有记录"，这批客户会被误判成 SaaS，然后系统去连一个不存在的库，直接起不来。

用"配置的库名是否等于当前库"来兜底，是这次改造里最不起眼但最救命的判断。

## 二、租户上下文：一条链不能断

`AcctId` 从客户端进来，到最终连哪个库，要跨过 gRPC 边界和后台线程。断在任何一环，表现都是"数据串了"或"消息发不出去"。

```
客户端 gRPC 请求（Metadata: AcctId）
   ↓  CommonService.GetServerInfor
ServerInfor.AccId = context.GetAcctId()
   ↓  调用下游服务时
Metadata 里补上 AcctId（若还没有且 AccId 非空）
   ↓  数据访问层
AcctHelper.GetDbParam(..., serverInfor, BusinessKey) → DBName → 连对应租户库
```

入口这一行很短，但它是所有隔离的源头：

```csharp
serverInfor.AccId = context?.GetAcctId();
```

下游调用时的补头：

```csharp
var head = new Metadata();
if (context?.RequestHeaders != null) head = context.RequestHeaders;

if (!head.Any(s => s.Key.Equals("AcctId", StringComparison.CurrentCultureIgnoreCase))
    && !string.IsNullOrEmpty(serverInfor.AccId))
{
    head.Add("AcctId", serverInfor.AccId);
}
```

注意条件里的两个判断：**已经有就不加**（避免重复头），**为空就不加**（本地化场景 `AccId` 是 `null`，加了反而出错，见第四节）。

## 三、隔离的三个落点

### 1. 数据库：靠路由，不靠 `WHERE`

所有数据访问都经过同一个入口：

```csharp
var dbParam = AcctHelper.GetDbParam(client, dbType, serverInfor, CommonService.BusinessKey);
```

`GetDbParam` 按 `AccId` 返回该租户的库名，业务 SQL 里**看不到任何 `AcctId` 条件**。好处是：

- 业务代码不用关心租户，也不会"某条查询漏了条件"；
- 大客户可以单独放一台数据库/一个实例，商务上能承诺物理隔离。

代价是：**查询优化、备份、迁移都要按租户跑一遍**；租户多了以后运维脚本必须能循环。

### 2. 文件：目录按租户分

附件、导入导出的 Excel 如果不隔离，就是最典型的越权入口（A 租户能下载到 B 的报备附件）。

```csharp
protected string GetTenantPath(ServerInfor serverInfor, string basePath)
{
    if (serverInfor != null && !string.IsNullOrEmpty(serverInfor.AccId))
        return Path.Combine(basePath, serverInfor.AccId);   // 本地化：不加子目录
    return basePath;
}
```

一行代码，但必须是"读"和"写"都走它。只在一处用，等于没做。

### 3. 后台任务：按租户展开

定时任务（报备到期检查、审批消息推送）最容易漏——它们不经过 gRPC，没有请求上下文，默认只能看到"当前库"。

做法是把任务拆成"每租户一份"：

```csharp
public class AcctTask
{
    public string AcctId { get; set; }
    public ServerInfor ServerInfor { get; set; }   // 克隆一份，带上自己的 AccId
    public DateTime? LastNoticeDate { get; set; }  // 每租户各自的进度位点
}
```

```csharp
var task = new AcctTask
{
    AcctId = AcctId,
    ServerInfor = TypeAdapter.Adapt<ServerInfor>(serverInfor),  // 注意：克隆，不是共用
};
task.ServerInfor.AccId = AcctId;
```

两个细节都是踩过的：

- **`ServerInfor` 必须克隆**。共用同一个实例，后一个租户的 `AccId` 会把前一个覆盖掉，任务跑起来全连到最后一个库；
- **进度位点必须每租户一份**。共用位点会导致"先跑的租户把位点推上去了，后面的租户永远扫不到自己那段数据"。

## 四、双模共存最容易翻车的四个地方

**1. 本地化模式残留了 `AcctId` 头**

SaaS 客户和本地化客户共用同一个下游接口。如果本地化请求里带了一个空/旧的 `AcctId`，下游按租户路由时就会找不到库，报出来的错误是"消息推送失败"，看起来像网络问题。

规则要写死：**SaaS 模式确保有 `AcctId`，本地化模式确保没有 `AcctId`**。不只是"为空就不加"，而是主动移除：

```csharp
else if (!m_bSaas)
{
    var acctHeader = head.FirstOrDefault(s => s.Key.Equals("AcctId", StringComparison.CurrentCultureIgnoreCase));
    if (acctHeader != null) head.Remove(acctHeader);
}
```

**2. 把"模式判定"缓存住了，切换后不生效**

判定要查库，每轮都查太重，所以会缓存。但缓存一旦写成进程级静态、永不过期，就会出现"客户改了配置，必须重启服务才生效"。

要么带过期时间，要么提供一个显式的失效入口（配置变更时清缓存）。

**3. 租户变多之后，后台任务变成 N 倍压力**

单租户时一轮扫描 1 次，20 个租户就是 20 次；如果还并发跑，数据库连接瞬间打满。

我们的做法是**按租户串行 + 每轮之间留间隔**：慢一点没关系，把库打挂才是事故。

**4. 平台组件不可用时没有降级**

`AcctHelper` 属于平台层。如果它因为版本不匹配/配置缺失抛异常，整个服务就起不来。

```csharp
try
{
    var dbParam = AcctHelper.GetDbParam(dbClient, dbType, serverInfor, businessKey);
}
catch (Exception ex)
{
    Logger.Warn($"AcctHelper 调用失败，降级为本地化模式: {ex.Message}");
    return new DbParam { DBName = serverInfor.DataBase };   // 退回当前库
}
```

降级要记日志。**静默降级比崩溃更可怕**——多租户环境里，降级意味着所有租户都连到了同一个库。

## 五、`AcctOption` 表

| 字段 | 类型 | 说明 |
|---|---|---|
| `AcctId` | nvarchar(50) | 账户（租户）ID，主键 |
| `IsService` | bit | 是否为服务账户（服务账户不参与租户展开） |
| `DBName` | nvarchar(50) | 该租户对应的数据库名 |

这张表其实是"租户注册表"，平台用它做两件事：判断当前是不是 SaaS、给每个 `AcctId` 找到对应的库。

## 六、测试清单

两种形态要各测一遍，而且要**用同一套用例**：

| 检查项 | 本地化期望 | SaaS 期望 |
|---|---|---|
| `AcctOption` | 无记录，或库名等于当前库 | 有记录，且库名不同 |
| 模式标志 | `false` | `true` |
| `ServerInfor.AccId` | `null` | 真实租户 ID |
| gRPC 头 | **不含** `AcctId` | **含** `AcctId` |
| 数据落库 | 当前库 | 目标租户库 |
| 附件路径 | 根目录 | `根/租户ID/` |
| 后台任务 | 1 个任务 | N 个任务，各自位点 |
| 跨租户 | 不适用 | A 租户查不到 B 的数据（含附件直链） |

最后一行是重点：**跨租户验证一定要测附件下载**。列表查询往往有人盯，文件直链没人测，恰恰是最容易越权的地方。

## 七、改造顺序（如果重来一次）

1. **先做识别**：把"判断当前是哪种形态"抽成唯一入口，让所有服务都能问一句"我是不是 SaaS"。这一步不做，后面每处都要自己判断，必然不一致；
2. **再做上下文**：把 `AcctId` 从入口接到 `ServerInfor`，并保证下游调用带上（此时还没真正隔离，但链已经通了）；
3. **再做数据路由**：所有 `DataBaseExecute` 走 `GetDbParam`。这一步是"物理隔离"真正生效的地方；
4. **再做后台任务与文件**：这两个是最容易漏的，放到数据之后做，因为前面通了它们才跑得起来；
5. **最后补降级与日志**：把"模式 + 租户 + 目标库"打进日志，出问题时第一眼就能定位。

反过来做（先改数据访问、后补识别）会很痛苦：你会被迫在几十个方法里各写一遍"我是不是 SaaS"。

## 八、如果重来，还会这么选吗

**库级隔离 + 双模共存**这套方案，适合我们的场景：客户数量可控（几十个）、单个租户数据量不小、有客户明确要求"数据要在我自己的服务器上"。

它的代价也很清楚：

- 租户数上百之后，建库、迁移、备份的运维成本是指数级的；
- 新功能上线要保证**两种形态都跑得通**，测试成本几乎翻倍；
- 想做跨租户的运营报表（比如"全平台用量"），得先把数据汇到一处。

所以如果租户量级再大一个数量级，我会考虑**共享库 + 行级隔离 + 数据库 RLS**：把隔离从"代码的责任"变成"数据库的约束"，运维也回到一套库。但那要牺牲"物理隔离"这个卖点——**这是商务决定，不是技术决定**。

## 九、面试怎么答

| 问题 | 答题骨架 |
|---|---|
| 你们的多租户怎么隔离的 | 先说模型（库级），再说为什么（客户要求物理隔离 + 租户量可控），最后说代价（运维成本、双模测试） |
| 怎么保证不串租户 | 三个落点：数据（`AcctId` 路由到库）、文件（目录隔离）、后台任务（按租户克隆上下文 + 独立位点）；再加一条"跨租户下载附件的验证" |
| 本地化和 SaaS 怎么共存 | `AcctOption` + 库名比对做运行期判定；关键是"单条记录且库名相同"要判成本地化，否则老客户升级直接起不来 |
| 遇到过什么坑 | 本地化残留 `AcctId` 头导致下游路由失败；`ServerInfor` 共用被后面租户覆盖；后台任务共用位点导致漏扫 |

## 一句话

SaaS 改造真正的难点不在"怎么加租户"，而在**"老客户不能因为改造而起不来"**。所有判定都要有兜底、所有缓存都要能失效、所有降级都要留痕迹——这三条比任何架构图都实用。
