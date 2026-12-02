---
title: "在 WSL 中切换 Codex 账号并恢复工作会话"
date: 2026-12-02
authors:
  - "萌睡梦"
tags:
  - "Codex"
  - "WSL"
  - "账号管理"
---

切换账号时，我分两步检查：先在启动 Codex 的终端确认登录状态，再从原项目目录恢复工作会话。两步用同一个 WSL 用户；如果平时设置了 `CODEX_HOME`，也沿用原来的设置。

## 退出旧账号，再完成浏览器登录

先记录正在处理的项目和任务，退出当前交互会话，回到 WSL 终端。用下面的命令登出并确认状态。

```bash
codex logout
codex login status
```

确认已登出后，重新发起登录。在浏览器授权页面核对选中的账号，完成授权后回到终端。

```bash
codex login
codex login status
```

如果新打开的客户端仍显示旧状态，先核对它与刚才的终端是否使用同一个 WSL 用户和同一份配置。使用本地 app-server 后台服务的版本，还可以运行 `codex app-server daemon --help` 确认是否支持重启。待其他依赖该服务的会话结束后，再运行 `codex app-server daemon restart` 并重新打开客户端。

## 从原来的项目继续

回到工作目录后，查看当前分支，再打开会话选择器。以下路径是示例。

```bash
cd ~/projects/experiment
git status --short --branch
codex resume
```

选中之前的会话后，先核对上次完成的步骤和下一项待办。若工作还涉及远端训练，先从运行日志确认进度，避免切换账号后重复提交同一个任务。
