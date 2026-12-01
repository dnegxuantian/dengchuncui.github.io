---
title: "A2A × A2UI：远端 Agent 等用户确认，表单提交后怎么接回原任务？"
date: "2026-11-22 09:47:13"
updated: "2026-11-22 09:47:13"
categories:
- "AI Agent 工程化"
tags:
- "A2A"
- "A2UI"
- "数据平台"
description: "用跨团队补数的分区确认讲清 A2A 任务续跑与 A2UI 表单回传，拆解按回合协商、旧表单拒绝、超时幂等和断线恢复。"
cover: /images/articles/a2a-a2ui-task-continuation.svg
top_img: /images/articles/a2a-a2ui-task-continuation.svg
permalink: /2026/11/22/a2a-a2ui-task-continuation/
comments: false
editorial_standard: expert-v1
---

用户在数据工作台说：“帮我补一下昨天的订单明细。”工作台把请求交给另一个团队的调度 Agent。远端查出有两个候选分区，还需要用户确认具体分区和写入方式。工作台弹出一张预览表单，列出分区、影响范围和写入选项。用户点下确认，页面转了半天。再点一次，补数究竟会跑几遍？

这个例子里，A2A（Agent2Agent）让工作台把请求和后续输入交给远端 Agent。A2UI（Agent-to-User Interface）让远端描述一张表单，由工作台用自己注册的组件渲染。把两者接起来后，工作台得知道每次点击要交回哪一个等待中的任务，调度服务还得知道这次确认具体授权了哪一版补数计划。

![A2A 任务等待、A2UI 表单回传和调度服务的执行边界](/images/articles/a2a-a2ui-task-continuation.svg)

<!-- more -->

下面用 A2A v1.0.1、A2UI v1.0 和它的 A2A 扩展拆这条链。订单双分区是设计示例。报文字段与协议行为来自文末资料，补数计划、确认凭证和幂等记录是应用要实现的部分。

## 远端已经接单，缺的是一次输入

A2A 的 `SendMessage` 可以返回即时 `Message`，也可以返回跟踪生命周期的 `Task`。预览还需要用户选分区时，我会让调度 Agent 创建 `Task`，在准备好确认材料后把状态转成 `TASK_STATE_INPUT_REQUIRED`。这个状态说明任务在等输入，工作台可以把问题和表单显示出来，用户稍后再回来填。

再次发送消息时，`message.taskId` 指向已有 Task，通常一并带上服务端返回的 `contextId`。一个 `contextId` 下可以有多个 Task。假设用户在同一会话里又要求补库存，工作台此时可能同时挂着两张表单。工作台如果只按 `contextId` 找最近任务，订单表单上的点击就可能送到库存任务。已经终态的 Task 也有自己的语义，服务端会拒绝再往里面送消息。工作台收到这类响应后应查任务结果，别把同一点击转换成新任务。依据见 [A2A 的 Task Identifier Semantics](https://a2a-protocol.org/v1.0.1/specification/#342-task-identifier-semantics)。

## 首轮有表单，下一轮还要带能力声明

工作台每次往远端发 A2A 消息，都可以在 `message.metadata.a2uiRendererCapabilities` 里声明当前渲染器支持的 A2UI 版本和 `supportedCatalogIds`。Catalog 是这张界面允许使用的组件和函数约定。远端挑双方都支持的 Catalog，把 `createSurface` 等 A2UI 消息装进 A2A Part 的 `data` 数组，使用 `metadata.mimeType: application/a2ui+json` 标记。这个例子里，我会把表单 Part 和文字提示一起放进 Task 的状态消息，方便工作台核对它们对应的同一个等待回合。

线上最容易误判的一种情况是首轮正常，用户第一次提交后界面就不再更新。A2UI v1.0 的 A2A 扩展把能力限定在当前消息回合。后续消息如果缺少对应版本的 `a2uiRendererCapabilities`，Agent 不得在这轮响应里返回 A2UI Part。即使 Agent Card 声明支持 A2UI，或者请求带了扩展激活头，要求也一样。调试时抓工作台发出的第二个 A2A 请求，通常比盯着前端组件容易定位。依据见 [A2UI A2A 扩展的 Capability scoping](https://github.com/a2ui-project/a2ui/blob/d4f2761b4629028b7995fdd861a7792eeba529ff/specification/v1_0/extensions/a2a/docs/a2ui_extension_specification.md#L142-L145)。

渲染器收到 `createSurface` 后按 Catalog 建页面，用 `surfaceId` 找到界面实例，再处理后续组件和数据更新。同一个 Part 里也可以有多条 A2UI 消息，接收方按顺序应用。某条消息出错时，后续消息仍应继续处理，前面成功的更新也不会因此回滚。补数确认页只有在预览和操作上下文齐全之后才开放提交。版本或 Catalog 对不上时，工作台仍可展示文字提示，让用户给出同一组输入，或者用本地模板补齐交互，两条路径都交给同一个后端确认入口。

## 按钮回传路由到哪，谁负责验计划

工作台渲染表单时记录它与远端 Agent、租户、用户会话、`taskId` 的绑定。按下按钮后，渲染器从数据模型里取被绑定的参数，发出 A2UI `action`。工作台用自己保存的绑定找到原任务，把动作放进回传消息。以下是 A2A v1.0.1 `SendMessageRequest` 的 JSON 对象示例，传输层外壳省略。`planRevision` 是应用字段。

```json
{
  "message": {
    "messageId": "msg-confirm-37",
    "role": "ROLE_USER",
    "contextId": "ctx-21",
    "taskId": "task-orders-18",
    "metadata": {
      "a2uiRendererCapabilities": {
        "1.0": {
          "supportedCatalogIds": [
            "https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json"
          ]
        }
      }
    },
    "parts": [{
      "metadata": {"mimeType": "application/a2ui+json"},
      "data": [{
        "version": "1.0",
        "action": {
          "name": "confirm_backfill",
          "surfaceId": "orders-preview",
          "sourceComponentId": "confirm-button",
          "timestamp": "2026-11-21T08:30:00Z",
          "context": {
            "partition": "2026-11-20",
            "writeMode": "overwrite_partition",
            "planRevision": 7
          }
        }
      }]
    }]
  }
}
```

`surfaceId` 能帮工作台找到界面，`sourceComponentId` 能帮它定位哪个组件触发了动作。身份由工作台登录会话和服务端鉴权确定，两个 ID 和浏览器带来的 `planRevision` 都按外部输入处理。远端拿到 `confirm_backfill` 后，从自己的待确认记录读取计划，检查操作者权限、任务状态、计划版本及有效期，再核对用户选的分区和写入方式是否符合计划。影响范围或写入目标改过，就拒绝旧确认，重新生成预览。

浏览器会超时，用户也会双击。A2A v1.0.1 允许 `SendMessage` 实现按 `messageId` 去重，两个独立点击仍可能有不同的消息 ID。对这个补数例子，我会给待确认操作一个服务端 ID，用条件更新只接受一次确认。确认记录与待发送的操作一起入库，后台拿同一个操作 ID 提交给调度服务。这样，进程如果在确认后、提交前退出，另一进程还能捡起待发送记录。如果调度已受理，响应却丢了，先按操作 ID 查原实例，或者用调度端承诺幂等的同一个键重投。如果调度既不接受幂等键，也无法按操作 ID 查回执，超时后就标为待核对，交给运维确认。依据见 [A2A 的 Idempotency](https://a2a-protocol.org/v1.0.1/specification/#331-idempotency)。

## 先查任务，再决定要不要恢复表单

用户刷新页面后，`GetTask` 可以告诉工作台任务仍在等输入、已在运行还是已经结束。A2A 允许流断线后漏掉状态消息，`GetTask` 本身并不承诺恢复前端完整的 A2UI 表单状态。我会给待确认计划保留一个可恢复的快照。任务仍在等待、权限仍有效时，按当前计划版本重新生成表单。任务已经提交时，加载现有的调度实例编号。这样即便旧页面里还有一个能点的按钮，后端也能凭当前计划与确认记录拒绝它。

我会在送测时专门制造下列情况。只演示表单从出现到消失，验不出这两层协议之间的错位。

| 改动或故障 | 应看到的结果 |
| --- | --- |
| 同一个 `contextId` 开两个待确认任务，提交第一张表单 | 回传带第一张表单绑定的 `taskId`，第二个任务仍在等输入。 |
| 首轮带能力声明，第二轮删掉 `a2uiRendererCapabilities` | 远端下一轮返回文本或业务状态，响应中没有 A2UI Part。 |
| 表单显示计划第 7 版后，服务端发布第 8 版 | 第 7 版确认被拒绝，后端未创建补数实例。 |
| 调度端收到了提交，故意丢弃返回给工作台的响应，再点一次 | 能查回同一个实例。调度端没有回查合约时，显示待核对并停止重试。 |
| 表单已显示时断开连接，再刷新 | 先查任务，再重建当前预览或展示现有实例，断开的增量流不参与判定。 |

排查顺序也按这条链走。先查 A2A 入站记录里的目标 Agent、`taskId`、`messageId` 和状态，再查 A2UI 的版本、Catalog、`surfaceId` 和被拒绝的消息。最后拿确认记录里的操作 ID 去调度侧查实例。日志保留这些关联字段就够了，表单输入和完整数据模型不要默认进链路日志。

如果远端只需要回答一个日期，文本补问通常足够。我会把 A2UI 用在用户确实要看预览、比较选项或确认影响范围的地方。对补数这种会改数据的动作，最有用的一条验收记录是：这次点击对应计划的哪一版，调度系统为它创建了哪一个实例。

## 协议依据

- [A2A v1.0.1 规范](https://a2a-protocol.org/v1.0.1/specification/) 定义 Send Message、Task 状态、任务续跑、消息丢失与 Part 对象。本文使用 v1 的扁平 Part 字段。
- [A2UI v1.0 A2A 扩展，2026-11-19 仓库快照](https://github.com/a2ui-project/a2ui/blob/d4f2761b4629028b7995fdd861a7792eeba529ff/specification/v1_0/extensions/a2a/docs/a2ui_extension_specification.md) 定义按回合声明能力、MIME 标记、消息数组与动作回传。
- [A2UI v1.0 协议，同一快照](https://github.com/a2ui-project/a2ui/blob/d4f2761b4629028b7995fdd861a7792eeba529ff/specification/v1_0/docs/a2ui_protocol.md) 定义 Surface、组件目录、数据绑定和有序应用条件。
