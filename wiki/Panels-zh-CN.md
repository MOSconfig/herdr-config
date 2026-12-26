# 面板

[English](Panels)

## 面板按钮

标签栏右侧的 Files 和 Changes 按钮各自显示对应的面板，宽 360 px。再点一次正在显示的面板的按钮会隐藏它。Files 是 Herdr 自带的 `files` mod。

## Changes

Changes 是 Apollo 自带的 `changes` mod：把当前窗格所在仓库的所有未提交更改放在同一个滚动列表中。长行自动换行，代码带有颜色，更改的词会被标出。它需要 Apollo 0.2.0 或更新的版本；较旧的 Apollo 会在那里显示它以前的面板。

点击一行即可写评论，然后把评论交给在这个仓库中工作的智能体：评论会放进它的消息框，由你按 Enter。读完一个文件后可以勾选它。**Open wide** 在标签页中显示同一次审阅。Apollo 的 wiki 在[审阅更改](https://github.com/ForYouzi/apollo-app/wiki/Usage-zh-CN#审阅更改)中说明这个面板和它的按键。

`changes.next` 和 `changes.previous` 会移到另一个文件。以前的面板 `apollo-changes` 仍作为 mod 安装，但布局不再显示它。

## + 菜单

+ 按钮会在它下方打开一个 220 px 宽的菜单，并与它右对齐：Terminal、Start an agent（只列出已安装的 agent）、New space、New worktree 和 Open worktree。Terminal、agent 和 New space 会给它们创建的标签页命名（见[侧边栏](Sidebar-zh-CN)）。标签栏还没测量好之前，菜单会在鼠标指针处打开。鼠标所在的行会用浅色填充和边框高亮。
