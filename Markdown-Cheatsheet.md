# Markdown 速查：够用的写法

Markdown 用少量符号表示格式。编辑框里写源文本，保存后 GitHub 会渲染成网页。下面的代码块展示写法；你可以复制到学习笔记中，再点 **Preview** 看效果。

## 标题、强调和列表

```markdown
# 页面主标题
## 一个章节
### 一个小节

这是普通正文。**这是重点**，`python` 是行内代码。

- 一个要点
- 另一个要点

1. 第一步
2. 第二步

- [ ] 尚未完成
- [x] 已经完成
```

正文与列表之间、标题与正文之间留一个空行，便于阅读。

## 页面链接

```markdown
[回到首页](https://github.com/nandalock/agent-harness/wiki/Home)
```

方括号里是显示名称，圆括号里是目标地址。本示例使用完整 Wiki 地址。`Home.md` 是 Git 仓库里的源文件名，网页地址通常以 `Home` 结尾。参见 [GitHub Wiki 链接说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/editing-wiki-content)。

## 表格

```markdown
| 参数 | 用途 | 示例 |
| --- | --- | --- |
| query | 搜索内容 | 如何退款 |
| top_n | 最多返回数量 | 5 |
```

适合记录工具参数、模块职责或配置项。

## 代码块

代码块使用三个反引号开始和结束，开头可以写语言名称，例如 `powershell` 或 `json`：

````markdown
```powershell
docker compose ps
```
````

不要把代码块里的示例参数当成真实配置。填写模型服务地址和密钥时，使用你自己本地配置中的值。

## 提示与引用

```markdown
> 提示：修改后先点击 Preview，再保存。
```

## 简单流程图

GitHub Markdown 支持 Mermaid。下面这段可以描述一个问题的处理过程：

````markdown
```mermaid
flowchart LR
    Q[用户问题] --> A[Agent]
    A --> T[工具]
    T --> A
    A --> R[回答]
```
````

这是用于学习的简化图，项目的实际架构见 [系统架构](https://github.com/nandalock/agent-harness/wiki/Architecture)。图表能力参见 [GitHub 官方说明](https://docs.github.com/zh/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)。

## 你现在可以做什么？

在 `Learning-Notes` 页面写两个标题、一份列表、一张表格、一个回首页的链接。保存后逐项检查显示效果。这些就足够完成大多数项目文档。
