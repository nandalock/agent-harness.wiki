# Agent 和工具

Agent 负责理解任务、组织执行和回答。工具执行具体操作，例如检索 FAQ、查询订单或运行 Python。一个 Agent 使用哪些工具，取决于它的工具绑定和运行配置。

## 项目中的 Agent

| Agent / 类型 | 职责 |
| --- | --- |
| FAQ Agent | 检索知识库，组织 FAQ 回答 |
| Router | 按关键词、向量匹配、模型判断的层级选择处理方向 |
| Supervisor | 项目中的编排 Agent；README 标注该目录为遗留 LangGraph 版本 |
| Human Handoff | 转人工处理 |
| 数据库定义的普通 Agent | 使用 Agent Runtime，可通过界面或 API 配置 |
| Paper Agent 场景 | 利用论文 MCP 工具检索和总结论文 |

启动注册过程见 [backend/main.py](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/main.py)。

## 工具参数速查

| 工具 | 用途 | 主要参数 |
| --- | --- | --- |
| `bash` | 执行 Shell 命令 | `command`：字符串 |
| `python` | 执行 Python 代码 | `code`：字符串 |
| `query_orders` | 查询最近订单，最多 50 笔 | `tenant_id`；可选 `phone`、`order_no`、`status` |
| `get_order_detail` | 查询订单明细和物流 | `order_id`、`tenant_id` |
| `track_logistics` | 查询物流时间线 | `tracking_no` |
| `search_faqs` | 按相似度查询 FAQ | `query`、`tenant_id`；可选 `top_n`，默认 5 |
| `list_faq_tags` | 查询知识库标签 | `tenant_id` |
| `get_user_profile` | 查询用户画像 | `user_id`、`tenant_id` |
| `search_papers` | 检索 arXiv 论文 | `query`；可选 `max_results`，默认 5 |
| `fetch_paper_text` | 下载 PDF 并提取分块文本 | `url` |
| `summarize_paper` | 使用模型生成论文总结 | `url`；可选 `language`，默认中文 |
| `list_papers` | 查询论文 MCP 进程中已处理论文 | 无参数 |

参数依据：[沙箱工具 Schema](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/tool_system/sandbox/runtime.py)、[业务 MCP 工具](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/tool_packages/builtin/server.py)、[论文 MCP 工具](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/tool_packages/paper/server.py)。

`list_papers` 使用的是服务进程内的 `_seen` 状态，当前实现没有传入 `session_id` 来隔离不同聊天，也不是数据库中的长期论文库。

## 看懂一次工具调用

下面展示的是传给工具的参数对象，不是可以直接发到任意 HTTP 地址的请求。

调用 `python` 计算 1 到 100 的和：

```json
{
  "code": "print(sum(range(1, 101)))"
}
```

预期标准输出是 `5050`。工具结果还包含退出码、错误输出和沙箱信息；本示例展示参数写法，编写文档时未实际调用工具服务。

调用 `search_faqs`：

```json
{
  "query": "如何申请退款",
  "tenant_id": 1,
  "top_n": 5
}
```

`tenant_id` 是租户范围。本例的 `1` 应替换为自己的实际租户；检索结果取决于已录入的数据。

调用 `search_papers`：

```json
{
  "query": "retrieval augmented generation",
  "max_results": 3
}
```

## 如何确认 Agent 实际看到了什么？

普通 Agent 可以使用 `GET /api/agents/{agent_key}/prompt-preview` 查看组装后的提示词和工具名称，请求需要 `X-Tenant-ID`。Router 使用单独的模板路径，该接口会返回说明。接口代码见 [backend/api/agents.py](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/api/agents.py)。

MCP 通用服务和论文服务分别使用后端容器内的 9001、9002 端口，Compose 没有将它们映射到宿主机。新增外部工具时，从界面的 MCP 管理和 Agent 工具绑定开始检查。

下一页：[常见问题](https://github.com/nandalock/agent-harness/wiki/FAQ)。
