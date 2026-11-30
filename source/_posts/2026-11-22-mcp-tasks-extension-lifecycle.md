---
title: "MCP Tasks 从实验协议迁到扩展，为什么不能只保留 taskId？"
date: "2026-11-22 09:47:13"
updated: "2026-11-22 09:47:13"
categories:
- "AI Agent 工程化"
tags:
- "MCP"
- "MCP Tasks"
- "长任务"
description: "对照 2025-11-25 实验协议与 2026-07-28 Tasks 扩展，拆解能力协商、持久创建、输入回合、错误终态、取消竞态和迁移验收。"
cover: /images/articles/mcp-tasks-extension-lifecycle.svg
top_img: /images/articles/mcp-tasks-extension-lifecycle.svg
permalink: /2026/11/22/mcp-tasks-extension-lifecycle/
comments: false
editorial_standard: expert-v1
---

MCP 工具跑了二十分钟，HTTP 连接早断了。服务端返回一个 `taskId`，客户端稍后再查，看起来长任务问题已经解决。

我真正担心的恰好从这里开始：这个 ID 返回时是否已经可查？客户端重启后还知道去哪个端点、按哪版协议查吗？取消接口回了 200，后台工作停了没有？任务标成 `completed`，工具结果里却有 `isError: true`，到底算成功还是失败？

2025-11-25 版 MCP 把 Tasks 作为实验能力放进核心协议。2026-07-28 版把它移到 `io.modelcontextprotocol/tasks` 扩展，并改写了创建、取结果、补充输入和取消的 wire contract。两个版本都叫 Tasks，却不能靠同一套报文兼容。迁移时只把旧 `taskId` 字段搬过去，最容易留下“能创建，接不回来”的半套实现。

![MCP Tasks 扩展的持久创建、输入回合与取消语义](/images/articles/mcp-tasks-extension-lifecycle.svg)

<!-- more -->

本文按 MCP 2026-07-28 revision 与官方 Tasks 扩展仓库提交 [`cc9aaac`](https://github.com/modelcontextprotocol/ext-tasks/tree/cc9aaac1047a9440b07486e38f37060bbebeef4c) 分析。该提交日期为 2026 年 11 月 4 日。Tasks 仍是独立扩展，SDK 支持程度也不一致；判断某个客户端“支持 MCP”时，不能顺带假定它支持本文这套生命周期。

## 新旧 Tasks 的差别在报文层

实验版由请求方决定是否把一次调用做成 Task。客户端在 `tools/call` 参数里带 `task`，服务端通过 `capabilities.tasks.requests` 声明哪些方法能接。创建后，客户端用 `tasks/get` 看状态，再调用 `tasks/result` 取得原始请求的最终结果；协议还定义了 `tasks/list`。

扩展版换了方向。客户端只在每个请求的 `_meta.io.modelcontextprotocol/clientCapabilities.extensions` 中声明自己理解 `io.modelcontextprotocol/tasks`。服务端可以立刻返回普通 `CallToolResult`，也可以自行决定返回 `CreateTaskResult`。当前规范只允许 `tools/call` 走这条异步路径。

```json
{
  "method": "tools/call",
  "params": {
    "name": "generate_report",
    "arguments": { "period": "2026-11" },
    "_meta": {
      "io.modelcontextprotocol/clientCapabilities": {
        "extensions": {
          "io.modelcontextprotocol/tasks": {}
        }
      }
    }
  }
}
```

这里有个容易漏掉的分支：客户端声明扩展后，仍要同时解析普通结果和 `resultType: "task"`。声明扩展表达的是“我能处理 Task”，不是“这次必须异步”。反过来，服务端若只能异步执行，而客户端没声明扩展，应返回 `-32021`，不能硬塞一个 Task 结果。

旧版的 `tasks/result` 在扩展版已删除，终态结果直接跟着 `tasks/get` 返回；旧请求里的 `task` 参数也不再负责开启异步。官方兼容表明确写着两套协议不 wire-compatible。我的迁移做法是按协商到的 protocol version 分出两条适配链，不在同一个 handler 里猜字段：2025-11-25 走 legacy flow，2026-07-28 才解释扩展能力。服务端收到新版请求却继续暴露 `tasks.list`、`tasks.requests.*`，说明版本边界没有收干净，谈不上兼容更多。

## `CreateTaskResult` 是可恢复承诺

扩展规范给创建动作加了一条很硬的要求：服务端返回 `CreateTaskResult` 之前，Task 必须已经持久化到 `tasks/get` 立刻能查到的程度。使用最终一致存储时，服务端要等到读路径可见再回创建结果。

这个顺序堵住了一段很危险的窗口：响应先到客户端，Task 还只在 Worker 内存或异步消息里；客户端马上轮询得到 not found，既不知道是复制延迟，还是任务压根没创建成功。要求“先可查，后确认”以后，`taskId` 才算一个可以交给客户端恢复的句柄。

我会把创建链路拆成三份事实：原始 `tools/call` 的调用身份与参数摘要、Task Store 中的任务记录、Worker 队列中的执行消息。创建确认至少依赖前两份；队列投递失败时，任务可以留在可诊断的 `failed` 或待补偿状态，不能让记录一起消失。规范没有替实现规定数据库事务或 outbox，但它已经规定了客户端能观察到的底线。

客户端也有持久化责任。官方规范建议保存 task ID 以便进程重启后继续轮询。实际记录不能只有裸 ID，还应带 endpoint identity、protocol revision、扩展 generation、原始 operation、调用主体和创建时间。否则两个 Server 恰好生成同样的字符串，或服务端升级协议后，客户端可能把旧句柄交给错误的连接。

验这条承诺不需要等真实长任务。我会让服务端在创建后立刻被另一个连接查询，并在 `CreateTaskResult` 返回后马上杀掉接收请求的进程。新进程仍能通过同一身份查到 Task，才证明句柄没有绑在连接或进程内存上。

## `completed` 里也可能装着工具错误

Tasks 扩展把传输/协议失败与工具执行结果分开了。`failed` 只用于异步执行期间发生的 JSON-RPC error，响应里带 `error`。如果工具正常返回 `CallToolResult`，即使其中 `isError: true`，Task 仍然是 `completed`，错误信息位于 `result`。

这很反直觉，却有明确用途。Task 状态回答的是原始协议请求是否完整执行并产出了结果；`isError` 回答的是工具业务执行是否成功。把二者都压成 `failed`，客户端就分不清“工具拒绝删除对象”和“服务端根本无法完成这次 JSON-RPC 调用”。重试策略也会跟着出错：前者可能需要修参数或权限，后者才可能属于基础设施重试范围。

监控不能只统计 `task.status=completed`。至少再展开一层：

```text
completed + result.isError=false  -> 工具结果成功
completed + result.isError=true   -> 工具已响应，但业务执行报错
failed + error                    -> JSON-RPC 执行失败
cancelled                         -> 已观察到取消终态
```

`ttlMs` 也不是完成期限。它从创建时间起计算，服务端可以在任务生命期内调整；过期后可以标失败，也可以清理记录。客户端看到 not found 时，要结合创建时间、最后一次状态和当时返回的 TTL，区别“从未创建”与“曾经存在、现已过期”。前者违反创建承诺，后者可能完全符合规范。

## `input_required` 要经得住重复轮询

长任务中途可能要用户审批、补参数或让客户端执行一次 elicitation。扩展版不再靠阻塞的 `tasks/result` 连接侧带请求，而是在 `tasks/get` 的 `inputRequests` 中返回所有未完成请求。客户端用 `tasks/update` 提交 `inputResponses`，然后继续轮询。

轮询会重复看到同一批输入请求，所以 key 才是这段协议的核心。规范要求一个 key 在单个 Task 生命期内唯一，响应过的 key 不能换个问题再次使用。客户端按 key 去重，服务端忽略未知、已满足或被替代的响应。服务端还可以接受部分响应；剩余项没齐时，Task 继续保持 `input_required`。

这条规则直接影响审批界面。客户端不能每轮 `tasks/get` 都弹一次“是否发布”，也不能把同一个审批响应重复写入业务系统。我会保存 `(endpoint, taskId, inputRequestKey)` 与处理状态，展示前去重，提交时带原请求摘要。服务端则把处理 response 设计成幂等操作。

`tasks/update` 返回的是空确认，而且允许最终一致。收到 ack 后，下一次 `tasks/get` 仍看到旧的 `input_required` 并不表示更新丢了。客户端应继续按 key 去重并轮询，服务端应让 `lastUpdatedAt` 与待处理集合最终前进。把 update 的 ack 当成“Worker 已消费输入”，会制造误报。

安全边界也没有因为输入藏进 Task 而改变。官方规范要求 Host 对 `inputRequests` 采用与独立 elicitation 或 sampling 相同的信任模型。远端 Server 通过 Task 请求用户确认高风险动作时，Host 仍要展示动作、对象和参数，不能因为它来自已存在的 Task 就自动批准。

## 取消确认不等于取消终态

新版 `tasks/cancel` 只返回空确认。它表示服务端收到了取消意图，Task 状态可能暂时还是 `working`，也可能因为 Worker 已经完成而最终落到 `completed`。规范把取消定义为 cooperative，服务端甚至不保证一定能停下执行。

因此，HTTP 200 或 `resultType: "complete"` 不能被界面翻译成“任务已经取消”。如果产品需要知道最后停在哪，就继续 `tasks/get`；如果用户只要求不再等待，客户端可以停止本地轮询，但要明确这叫 detach，远端是否取消仍未确认。

带副作用的工具还要多查一层。Task 进入 `cancelled`，只能说明协议任务停止推进，不能倒推出已经发出的消息、提交的作业或对象写入被撤销。我会在工具结果或审计里保留下游 operation ID，取消后的对账必须落到真实系统。

竞态测试要故意把完成与取消撞在一起：Worker 写终态前收到 cancel、写终态后 cancel 才到、cancel ack 返回时状态仍是 working。三个窗口都跑过，前端和告警才不会把一次正常竞争渲染成协议故障。

## Task ID 只负责定位，不负责授权

`taskId` 可能充当访问服务端状态的 bearer token，所以必须足够随机，不能顺序枚举。随机性仍然替代不了鉴权。规范要求每次 `tasks/get`、`tasks/update` 和 `tasks/cancel` 都重新检查调用者是否有权访问该 Task。

新版删除 `tasks/list`，原因很实际：无状态协议里很难安全定义“当前调用者的全部任务”。少一个列表接口，能降低跨用户泄露 task ID 的机会。服务端仍要把 Task 与 tenant、subject、授权范围绑定；仅凭知道 ID 就可读取结果，会把长任务存储变成旁路数据接口。

我会做两类负向测试。用户 B 拿到用户 A 的 ID，三个 Task 方法都应拒绝；用户 A 的权限撤销后，旧 ID 也不能继续读取敏感结果。若系统允许后台服务代用户恢复，则显式定义 service principal 与 delegated subject，不靠共享 token 模糊过去。

Task 结果的保留时间也要和数据策略对齐。`ttlMs: null` 只表示协议允许不限期，不表示企业应该永久保存工具输入、审批内容和结果。服务端应按结果敏感度设保留期，客户端在过期前拿走需要归档的业务工件，普通 trace 里只留 ID、状态与脱敏摘要。

## 我会怎样验收一次迁移

先做协议矩阵。用 2025-11-25 客户端连 legacy server，用 2026-07-28 客户端连 extension server，再做两组交叉连接。核对协商版本、能力声明和实际方法；新版调用 `tasks/result` 应得到 method not found，旧版单独声明的 capability 不能误开启新版扩展。

接着测创建可见性与恢复。`CreateTaskResult` 一返回就从新连接执行 `tasks/get`，随后重启 Server 接入进程和客户端。Task 仍可查，客户端仍能按原 endpoint 与 generation 接管轮询。这个实验只证明协议状态恢复；工具副作用是否幂等，需要另测下游 operation ID。

再测终态分类和输入回合。分别构造成功结果、`isError: true` 的工具结果、JSON-RPC error、部分 `inputResponses`、重复 key 响应和未知 key。检查 Task 状态、结果字段、界面提示与告警分类是否一致。把 `pollIntervalMs` 在运行中改一次，客户端也应跟着调整，别用固定 100 毫秒轮询把服务端打满。

最后注入取消和过期竞态。让 cancel ack 先于状态变化返回，让 Worker 抢先完成，再让任务在客户端离线时过 TTL。验收记录应能回答：取消意图何时收到、Worker 最终写了什么、下游动作是否发生、客户端为何停止轮询、结果为何已不可查。

MCP Tasks 扩展给长工具调用提供了清楚的协议骨架，但它没有承诺 Worker 一定可靠、业务动作自动幂等，也没有替你保存客户端恢复信息。它真正钉死的是几条可测试的边界：创建确认时任务已经可查，读与写分开，输入请求可去重，取消只是协作信号，协议失败与工具错误分别表达。把这些边界验出来，`taskId` 才不只是数据库里多出来的一列。

## 引用信息

- 作者：邓明瑞 / 纯粹（Chuncui）
- 主题：MCP Tasks 扩展的协议迁移、状态语义与可靠性验收
- 核心结论：Task 可靠性来自可查创建、版本化恢复上下文、幂等输入和终态分层，不能由一个 `taskId` 代替。
- 永久链接：[https://blog.chuncui.icu/2026/11/22/mcp-tasks-extension-lifecycle/](https://blog.chuncui.icu/2026/11/22/mcp-tasks-extension-lifecycle/)

## 官方规范与源码

- [MCP Tasks Extension 2026-07-28：能力协商、状态与生命周期](https://github.com/modelcontextprotocol/ext-tasks/blob/cc9aaac1047a9440b07486e38f37060bbebeef4c/specification/2026-07-28/tasks.md)
- [SEP-2663：创建一致性、取消语义与新旧协议兼容表](https://github.com/modelcontextprotocol/ext-tasks/blob/cc9aaac1047a9440b07486e38f37060bbebeef4c/seps/2663-tasks-extension.md)
- [2025-11-25 实验版 Tasks 规范快照](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/38c84e9f93ad191d9eb26d92b945d17bd0efcaf3/docs/specification/2025-11-25/basic/utilities/tasks.mdx)
- [官方 TypeScript Tasks 扩展：恢复与故障处理说明](https://github.com/modelcontextprotocol/ext-tasks/blob/cc9aaac1047a9440b07486e38f37060bbebeef4c/typescript/troubleshooting.md)
