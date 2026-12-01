---
title: 关于这个博客
date: 2026-11-10 22:20:00
updated: 2026-12-02 00:10:00
type: about
comments: false
---

## 你好，我是 acsRef 👋

这里是我的个人博客 **星屑ノート**，主要用来存放**两个 AI 系统项目的完整技术档案**——不是 demo 介绍，而是把架构、取舍、踩过的坑和量化结果都写清楚。

另外还有一组 **C# / .NET 的工程笔记**，来自我平时做的工控上位机与 MES 平台服务：异步与并发、设备协议解析、原生库互操作、依赖注入，以及一段 SaaS 多租户改造的经历。写它们的标准只有一个——**每个结论都能落回一段真实代码**。

## 两个项目

| 项目 | 定位 | 一句话 |
|---|---|---|
| **RAGent**（`ragent-py`） | 检索运行时 | 多格式摄入 → 表格感知切分 → 三路混合召回 → 精排去冗 → 带引用的流式回答 |
| **ReportAgent** | Agent 运行时 | 中文自然语言 → 需求卡 → SQL 规划/生成/校验/执行/诊断 → 带数字的报告 |

两者不是一个大项目，而是两个可独立运行、独立评测的 Runtime，中间只走 **MCP** 一条边界。

## 文章索引

### RAG Runtime（RAGent）

- RAGent 全解（一）：摄入管线决定检索上限
- RAGent 全解（二）：检索链路，与一次把花哨策略全关掉的消融
- RAGent 全解（三）：评测、安全与那些「看起来能跑」的工程细节

### Agent Runtime（ReportAgent）

- ReportAgent 全解（一）：两张图、一份契约、三态落库
- ReportAgent 全解（二）：记忆系统——先测，再设计
- ReportAgent 全解（三）：跑通率 1.0，答案错了 3.4 倍
- [把 41 个节点画成一张可点的图：LangGraph 全链路到底长什么样](/posts/runtime-node-map/)
  - 配套交互页：[运行节点图](/graph/)（节点可点、真实轨迹可回放）

### 架构笔记

- 两个 Runtime 的边界：RAG 不自建 Agent，Agent 不重建索引

### 项目深挖

- 项目深挖（一）：记忆冲突与归并——为什么我放弃了余弦相似度
- 项目深挖（二）：确定性裁决——把模型漏掉的「字面事实」补回来
- [项目深挖（三）：我把后端杀了三次，才发现重试按钮永远不会亮](/posts/deepdive-crash-recovery/)
- [项目深挖（四）：压缩对话的时候，有一类东西不能碰](/posts/deepdive-context-compaction/)

### 评测平台

- [AI 评测平台（可实时跑 + 快照展示）](/eval/)：ReportAgent × ragent-py 双项目，判定分 deterministic / gold / deferred 三层
- [我给自己搭了一个评测台：先把"证据档位"钉死](/posts/eval-platform/)

### C# 实战笔记

一组从项目里长出来的笔记，每篇都能指回一段真实代码：

- [C# 实战（一）：async/await 的真正价值，是把事件回调接成可编排的任务](/posts/csharp-01-async-tcs/)
- [C# 实战（二）：委托与事件——订阅了不解绑，代码不会报错，但会慢慢变慢](/posts/csharp-02-delegate-event/)
- [C# 实战（三）：把「重连」写成状态机，而不是一堆 if-else](/posts/csharp-03-thread-state-machine/)
- [C# 实战（四）：lock、Interlocked、ConcurrentDictionary、SemaphoreSlim 各管一段](/posts/csharp-04-concurrency/)
- [C# 实战（五）：泛型、反射、表达式树——三种「类型不确定」的解法](/posts/csharp-05-generic-reflection-expression/)
- [C# 实战（六）：P/Invoke 与 Marshal——托管与非托管之间的那道墙](/posts/csharp-06-pinvoke-marshal/)
- [C# 实战（七）：依赖注入真正解决的问题是「生命周期」，不是「解耦」](/posts/csharp-07-dependency-injection/)

### SaaS 改造

- [SaaS 改造（一）：一套代码同时跑「本地化」和「多租户」——我们的双模部署是怎么做的](/posts/saas-01-multi-tenant/)：隔离不做在行上，做在库上

### 面试

- Agent 面试题库精讲（教学版）：22 题，每题讲透 + 项目证据
- [项目深挖面试题库：从设备上位机到平台服务，63 个问题怎么答](/posts/interview-project-deepdive/)：每题给「可直接口述的答案 + 追问 + 坑」，答法统一四层——结论、机制、项目证据、边界

## 关于这个网站

| 项目 | 用的是 |
|---|---|
| 生成器 | Hexo 7 |
| 主题 | [Sakura](https://github.com/honjun/hexo-theme-sakura)（改过配色和背景） |
| 托管 | GitHub Pages |
| 构建 | GitHub Actions |
| 图示 | 手写 SVG（不依赖任何 Markdown 渲染插件） |

源码在 <https://github.com/acsRef/acsRef.github.io>，欢迎来玩。

## 联系我

- GitHub：[@acsRef](https://github.com/acsRef)
- 邮箱：1803887234@qq.com
