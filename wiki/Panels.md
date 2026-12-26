# Panels

[简体中文](Panels-zh-CN)

## Panel buttons

The Files and Changes buttons at the right of the tab row each show their panel, 360 px wide. Click the button of the panel already showing to hide it. Files is Herdr's own `files` mod.

## Changes

Changes is Apollo's own `changes` mod: every uncommitted change of the focused pane's repository in one scroll. Long lines wrap, code is colored, and changed words are marked. It needs Apollo 0.2.0 or newer; an older Apollo shows its earlier panel there.

Click a line to comment on it, then give the comments to an agent working in the repository: they land in its message box, and you press Enter. Tick a file when you have read it. **Open wide** shows the same review in a tab. Apollo's wiki describes the panel and its keys under [Reviewing changes](https://github.com/ForYouzi/apollo-app/wiki/Usage#reviewing-changes).

`changes.next` and `changes.previous` move to another file. The earlier panel, `apollo-changes`, is still installed as a mod, but the layout does not show it.

## The + menu

The + button opens a 220 px menu under it, right-aligned to it: Terminal, Start an agent (installed agents only), New space, New worktree and Open worktree. Terminal, the agents and New space name the tab they make (see [Sidebar](Sidebar)). Before the tab row has been measured, the menu opens at the pointer. The row under the pointer is highlighted with a light fill and border.
