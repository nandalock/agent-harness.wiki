# 系统架构：一个问题怎么变成回答？

先从普通 Agent 的请求路径理解：前端提交问题，Gateway 组织请求上下文，Agent Runtime 调用模型；模型需要工具时由工具系统执行；会话事件被保存，结果再返回用户。

```mermaid
flowchart TD
    U[用户] --> F[前端界面]
    F --> G[Gateway 请求入口]
    G --> A[Agent Runtime]
    A --> P[组装本轮系统提示词]
    A --> L[Agent Loop]
    L <--> M[模型服务]
    L --> T[工具系统]
    T --> D[Docker 工具环境]
    T --> C[MCP 工具服务]
    L --> S[Session 事件日志]
    S --> DB[(PostgreSQL)]
    A --> R[回答和运行轨迹]
    R --> F
```

图中省略了 FAQ 检索、缓存和工作流等支路，便于先理解主链路。

## 主要模块

| 模块 | 职责 | 源码入口 |
| --- | --- | --- |
| 前端 | 配置、对话、文件浏览和工作流画布 | `frontend/app/` |
| API / Gateway | 接收请求，组织租户、会话及通道上下文 | `backend/api/`、`backend/gateway/` |
| Agent Runtime / Loop | 组织模型调用和工具循环 | `backend/agents/runtime/` |
| System Prompt | 每轮组装身份、角色、工具指导和上下文 | `backend/agents/runtime/system_prompt/` |
| Session | 记录事件，派生对话历史和执行轨迹 | `backend/agents/runtime/session/` |
| Tool Registry | 整理工具描述、参数结构和来源 | `backend/tool_system/registry/` |
| Tool Runtime | 调度和执行工具，记录生命周期事件 | `backend/tool_system/runtime/` |
| Sandbox | 实现文件权限策略和 Docker 执行 | `backend/tool_system/sandbox/` |
| 人工审批 | 发出审批请求，等待人的决定 | `backend/interaction/approval/` |
| 业务服务 | FAQ、聊天、缓存和记忆相关功能 | `backend/services/` |

## 为什么会话用事件日志？

用户消息、模型消息、工具调用、工具结果等按顺序进入 Event Log。对话历史和运行轨迹由这些事件生成，恢复会话时也重放它们。这样几种展示可以基于同一份记录。

启动时项目装配 PostgreSQL 会话持久化；内存 SessionStore 用于当前进程中的会话。细节见 [Session 文档](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/agents/runtime/session/session.md)。

System Prompt 在每轮调用前组装，用作模型输入；它的组装规则在 [System Prompt 文档](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/agents/runtime/system_prompt/system-prompt.md) 中说明。

## 工具如何运行？

Registry 回答“有哪些工具、参数是什么”。Runtime 决定调用如何调度，再交给执行器。`bash`、`python` 在受限模式下使用临时 Docker 容器；业务工具通过 MCP 服务执行。

工具调度支持并发执行、互斥屏障和按序提交结果。具体实现可以从 [tool_system 目录](https://github.com/nandalock/agent-harness/tree/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/tool_system) 阅读。

## 三种文件权限模式

| 模式 | 当前实现的含义 |
| --- | --- |
| `read-only` | 工作区只读，限制文件写入 |
| `workspace-write` | 可写工作区及配置允许的写目录 |
| `danger-full-access` | 跳过受限沙箱，在后端进程环境执行 |

这些模式描述文件写入范围，并不意味着同时限制网络等所有能力。升权申请经人工审批；当前调用的获批升权与会话默认模式是不同的配置。实现细节见 [沙箱文档](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/tool_system/sandbox/README.md)。

## 阅读源码的顺序

先看 [backend/main.py](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/main.py) 的启动装配，再看 Agent API、Runtime、Session 和工具系统。长期记忆模块已存在；README 路线图仍将接入主 Agent Runtime 列为待办，阅读时需区分模块存在与主链路已经使用它。

下一页：[Agent 和工具](https://github.com/nandalock/agent-harness/wiki/Agents-and-Tools)。
