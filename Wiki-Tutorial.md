# Wiki 入门：从一个页面到一个知识库

Wiki 是把知识写成多个页面，再用链接串起来的在线知识库。协作者可以继续补充；历史记录保留每次修改。

## 1. 认识这套 Wiki

| 元素 | 在本示例中的作用 |
| --- | --- |
| 首页 `Home` | 介绍项目，列出其他页面的入口 |
| 普通页面 | 每页讲一个主题，例如安装或工具 |
| 页面链接 | 点击后进入另一个主题 |
| 侧边栏 `_Sidebar.md` | 在各页都提供统一导航 |
| 页脚 `_Footer.md` | 提供项目地址和版本依据 |

`README` 适合让人快速认识项目；Wiki 可以展开更详细的使用说明。GitHub Free 的公开仓库可用 Wiki，私有仓库的可用性取决于套餐。参见 [GitHub：关于 Wiki](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/about-wikis)。

## 2. 修改一个页面

进入 [首页](https://github.com/nandalock/agent-harness/wiki)，点击 **Edit**，增加一句自己的介绍，使用 **Preview** 检查效果，然后在编辑说明中写 `docs: 补充学习介绍` 并点击 **Save Page**。这是一次完整的 Wiki 编辑。参见 [官方编辑说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)。

## 3. 新建一个页面

点击 **New Page**。本练习标题使用 `Learning-Notes`，编辑模式选择 **Markdown**，正文可以写：

```markdown
# 我的学习笔记

## 今天学会了什么

- Wiki 由页面和链接组成。
- 我已经会编辑和保存页面。

## 还想弄懂什么

- 怎样把新页面加入侧边栏？
```

在编辑说明中填写 `docs: 添加学习笔记`，保存后检查页面显示。

Wiki 标题会影响页面文件名和链接。本例用英文标题维持稳定地址，用正文第一行显示中文名称。避免在标题中使用 `\ / : * ? " < > |`。参见 [页面命名说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)。

## 4. 让其他人找到新页面

打开 `Home` 并点击 **Edit**，在目录下加一条链接：

```markdown
- [我的学习笔记](https://github.com/nandalock/agent-harness/wiki/Learning-Notes)
```

保存后点击这条链接，确认能进入刚创建的页面。再编辑自定义侧边栏，加上同样的链接。新建页面和增加导航是两个步骤。Markdown 链接格式参见 [官方说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/editing-wiki-content)。

侧边栏还没创建时，可使用 **Add a custom sidebar**。通过 Git 管理时，文件名为 `_Sidebar.md`；页脚为 `_Footer.md`。参见 [官方侧边栏与页脚说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)。

## 5. 查看修改历史

页面顶部的修订链接可以进入历史记录。你能看到谁修改、何时修改、编辑说明是什么，也能对比两个版本。练习时找到自己刚才的那次提交，看看新增的行。参见 [官方历史记录说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/viewing-a-wikis-history-of-changes)。

## 6. 多人维护

默认情况下，有仓库写入权限的人可以修改 Wiki。为协作者授予仓库权限后，可以分工维护不同页面；编辑说明写清楚每次修改的目的。权限规则参见 [官方 Wiki 说明](https://docs.github.com/zh/communities/documenting-your-project-with-wikis/about-wikis)。

Wiki 使用独立的 Git 仓库，网页编辑会形成提交。它的常规编辑流程不会像主仓库那样自动走 Pull Request。需要严格 PR 审核时，可以考虑将正式文档放在主仓库 `docs/`，再从 Wiki 链接过去。

接下来读 [Markdown 速查](https://github.com/nandalock/agent-harness/wiki/Markdown-Cheatsheet)，然后完成 [动手练习](https://github.com/nandalock/agent-harness/wiki/Practice)。
