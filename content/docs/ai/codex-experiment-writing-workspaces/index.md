---
title: "在 WSL 中分开使用 Codex 实验与写作工作区"
date: 2026-11-29
authors:
  - "萌睡梦"
tags:
  - "Codex"
  - "WSL"
  - "实验管理"
---

模型训练和论文排版各有自己的仓库。重启电脑后，我先根据手头的任务进入对应仓库，再恢复 Codex 会话。这样可以直接从目录、分支和历史对话判断自己打开的是哪项工作。

## 在本机选择工作区

打开原先使用的 WSL 发行版。在下面的 Bash 示例中，把目录替换为自己的实验仓库。

```bash
cd ~/projects/experiment
pwd
git status --short --branch
codex resume
```

从列表中选择上次做训练或评测时的会话。如果这是一个新实验，可以在同一目录运行 `codex` 开始新会话。写论文时，则在论文仓库执行相同的恢复操作。

```bash
cd ~/projects/paper
codex resume
```

## 区分本机工作区和训练服务器

在本机 WSL 启动会话后，终端里的当前目录仍在本机。要查看服务器上的训练状态，可以另开一个终端，使用自己已经配置好的 SSH 别名连接。例如，若别名是 `training-host`，在本机执行：

```bash
ssh training-host
```

连接成功后，再在远端终端进入实际实验仓库，查看分支和显卡状态。

```bash
cd ~/projects/experiment
pwd
git status --short --branch
nvidia-smi
```

接手已有实验时，我还会对照上次的运行目录和日志，判断任务是否仍在进行。若 SSH 暂时无法连接，先检查网络和连接配置，再决定是否需要重新启动训练。
