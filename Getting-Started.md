# 安装与启动

这一页讲 Agent Harness 项目怎么启动。只想学习 Wiki 编辑时，可以直接跳到 [动手练习](https://github.com/nandalock/agent-harness/wiki/Practice)。

## 环境准备

准备 Git、Docker 和 Docker Compose。Windows 使用 Docker Desktop 时，应启用 Linux 容器，并确认 Docker 引擎已经启动。项目通过容器安装后端和前端依赖；Compose 启动方式不要求先在宿主机逐个安装 Python 包。

项目的 FAQ 检索使用 Ollama 的 `bge-m3` 嵌入模型。准备 Ollama 实例后运行：

```powershell
ollama pull bge-m3
```

Compose 中默认的 `OLLAMA_HOST` 为 `http://host.docker.internal:11434`。Ollama 必须允许后端容器访问这个地址；远程或不同网络的部署需要调整该值。

## 获取项目

```powershell
git clone https://github.com/nandalock/agent-harness.git
Set-Location agent-harness
```

以下 Docker 命令都在包含 `docker-compose.yml` 的项目根目录执行。

## 核对本机目录

目前 Compose 文件包含开发者本机的 `D:/jk/Nexus` 写目录挂载，以及 `C:/`、`D:/` 的宿主盘挂载。请先检查这些路径是否适合自己的机器，改为要使用的目录，并保持目录挂载与 `SANDBOX_READ_ROOTS`、`SANDBOX_WRITE_ROOTS` 配置一致。默认会话工作区根是 `/srv/agent/workspaces`。

这些目录配置决定文件选择器和工具能访问什么。本机路径不存在或在 Docker Desktop 中不可访问时，会产生挂载或工作区问题。具体配置以 [Compose 文件](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/docker-compose.yml) 为准。

## 启动并检查

```powershell
docker compose up --build -d
docker compose ps
docker compose logs --tail 80 backend
```

首次构建会安装 Python/Node 依赖并下载模型文件，等待时间取决于网络和缓存。`sandbox-image` 服务只负责构建工具执行镜像，启动后正常退出。

| 入口 | 地址 | 用途 |
| --- | --- | --- |
| 前端 | http://localhost:4000 | 管理 Agent、工作流和会话 |
| 后端 API 文档 | http://localhost:8000/docs | 查看和调试接口 |
| RedisInsight | http://localhost:5540 | 查看 Redis 数据 |

当前本地登录用户定义在 [backend/core/auth.py](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/core/auth.py) 的 `USER` 中；在自己的部署中检查并调整。页面能打开只表示服务启动成功，调用模型还需要下一步配置。

## 配置 Agent 模型

在 Agent 配置页面填写模型服务的 `base_url`、`api_key` 和 `model`。项目使用 OpenAI 兼容接口，每个 Agent 独立配置，具体值取决于你使用的模型服务。

也可以使用 `PUT /api/agents/{agent_key}/config` 更新配置。以下只是字段示例：

```json
{
  "base_url": "https://your-gateway.example/v1",
  "api_key": "YOUR_LOCAL_API_KEY",
  "model": "YOUR_MODEL_NAME"
}
```

真实密钥应保存在本地配置或管理界面中；写文档时保留占位符。

论文总结还有一套工具内部的模型配置：`backend/tool_packages/paper/llm.config.json`，或 `PAPER_LLM_BASE_URL`、`PAPER_LLM_API_KEY`、`PAPER_LLM_MODEL`。论文 Agent 的决策模型和总结工具的模型需要分别配置。详情见 [项目 README](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/README.md) 的 Configuration 部分。

## 完成一次验证

进入 Agent 页面，确认有可用模型配置和所需工具，再发一个简单问题。查看回答、工具结果和运行轨迹。有问题时先检查后端日志，再对照 [常见问题](https://github.com/nandalock/agent-harness/wiki/FAQ)。

停止服务可以执行 `docker compose stop`，后续执行 `docker compose start`。

本文根据代码和配置核对；本次文档编写没有实际启动这套服务。
