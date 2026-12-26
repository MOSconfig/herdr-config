# Panels

[简体中文](Panels-zh-CN)

## Panel buttons

The Files and Changes buttons at the right of the tab row each show their panel, 360 px wide. Click the button of the panel already showing to hide it. Files is Herdr's own `files` mod.

## Changes

Changes lists the files `git status` reports, up to 1000. Each row has a mark (A, M, D, U), the path, and the added and removed line counts. The list is as tall as its rows, up to 240 px, and the diff starts right below it.

Click a file to see its diff under a header with its name. Added lines sit on `#3d3f1b`, removed lines on `#4e231e`. A file with both staged and unstaged edits shows two groups, labeled `staged` and `unstaged`. A diff stops at 1500 lines and says so.

The list refreshes when files change, and every 10 s. `apollo-changes.next` moves to the next file.

## The + menu

The + button opens a 220 px menu under it, right-aligned to it: Terminal, Start an agent (installed agents only), New space, New worktree and Open worktree. Terminal, the agents and New space name the tab they make (see [Sidebar](Sidebar)). Before the tab row has been measured, the menu opens at the pointer. The row under the pointer is highlighted with a light fill and border.
