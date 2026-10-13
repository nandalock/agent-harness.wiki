# 常见问题

## 找不到仓库的 Wiki 按钮

仓库管理员检查 **Settings → General → Features → Wikis** 是否开启。GitHub Free 的公开仓库支持 Wiki，私有仓库还需检查套餐。参见 [官方 Wiki 说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/about-wikis)。

## 新页面保存了，首页怎么没有入口？

首页和自定义侧边栏是各自独立的内容。打开 `Home` 编辑目录，再编辑侧边栏，加入新页面的链接。先手动打开新页面确认地址，再把地址复制到链接目标中。

## 点击链接出现空页面或找不到页面

检查目标页面是否已经保存，以及地址中的名称是否和页面标题一致。本示例 `Getting-Started.md` 对应的网页地址是 `/wiki/Getting-Started`。改名后，也需要检查首页和侧边栏中的旧链接。

## 本地改了 Markdown，GitHub 上怎么没变化？

检查是否在 Wiki 仓库提交并推送。Wiki 仓库地址以 `.wiki.git` 结尾，主项目仓库里的文件不会自动变成 Wiki 页面。Wiki 默认分支上的推送才会更新网页。参见 [官方本地编辑说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)。

## 克隆 Wiki 报 repository not found

先确认 Wiki 已开启，并且已通过网页创建、保存过第一页。GitHub 要求先初始化页面，再克隆 Wiki Git 仓库；同时检查仓库地址和自己的访问权限。参见 [官方克隆说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)。

## 项目启动时出现端口或挂载错误

先运行 `docker compose ps` 和 `docker compose logs --tail 80 backend`。端口冲突时检查 Compose 中的 4000、8000 等端口；Windows 还可能有 Hyper-V/WSL 保留端口。挂载错误时检查 `D:/jk/Nexus` 等目录是否存在，并在自己的环境中调整目录配置。依据见 [Compose 配置](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/docker-compose.yml)。

## 页面能打开，但 Agent 没法正常回答

检查该 Agent 的 `base_url`、`api_key`、`model`，然后看后端日志里的服务错误。FAQ 检索还需要可访问的 Ollama、`bge-m3` 模型和知识库数据。论文总结需要额外的 `PAPER_LLM_*` 或 `llm.config.json` 配置。设置方法见 [安装与启动](https://github.com/nandalock/agent-harness/wiki/Getting-Started)。

## 工具没有出现在 Agent 中

检查工具服务是否注册成功，以及是否绑定到了该 Agent。`bash`、`python` 还受沙箱能力开关控制。普通 Agent 可通过提示词预览接口确认当前可见工具。参见 [Agent 和工具](https://github.com/nandalock/agent-harness/wiki/Agents-and-Tools)。

## bash / python 提示沙箱不可用或 runner_failed

检查 Docker 引擎、后端的 `/var/run/docker.sock` 挂载、工作区路径和 `agent-sandbox:1` 镜像。缺少镜像时，在项目根目录运行 `docker compose build sandbox-image`，再根据后端日志检查装配情况。受限沙箱无法装配时，工具会拒绝执行。依据见 [沙箱源码文档](https://github.com/nandalock/agent-harness/blob/4ca8233d0fb852bf7671eed5d348a48b115b9998/backend/tool_system/sandbox/README.md)。

## 我想把自己解决的问题补进来

复制这个格式，把现场信息写清楚：

```markdown
## 问题：写出看到的现象

现象：报错内容或行为。

环境：系统、项目版本、相关配置。

原因：已经确认的原因；还没确认就标注为待排查。

解决：写出别人可以照做的步骤。

验证：说明怎样确认问题已解决。
```

下一页：[动手练习](https://github.com/nandalock/agent-harness/wiki/Practice)。
