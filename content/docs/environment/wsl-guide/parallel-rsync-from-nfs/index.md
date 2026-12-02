---
title: "用 rsync 并行复制 NFS 共享目录到本地工作区"
date: 2026-11-30
authors:
  - "萌睡梦"
tags:
  - "Linux"
  - "NFS"
  - "rsync"
---

当共享盘已经挂载在计算节点上时，可以直接在该节点运行 `rsync`，把项目复制到本地工作区。下面按顶层文件或目录分配任务，最多同时运行八路，包含隐藏项，保留目标端独有的文件，并为每项保存独立日志。

## 检查挂载点与现有任务

示例将 NFSv4 挂载点 `/mnt/example-share` 的内容复制到本地目录 `/data/example-workspace`。先填写实际路径，确认自己拥有相应读写权限，且两棵目录树彼此独立。脚本使用 Linux 的 `findmnt`、`flock`、GNU `find`、`xargs` 和 `rsync`。

```bash
ps -ww -C rsync,cp -o pid,stat,args
```

检查已有进程的参数。若仍有任务写入同一目标或其子目录，等它退出后再启动。`D` 表示进程处于不可中断的等待状态，并不表示它已经结束。需要断开终端时，可以先进入自己的 `tmux` 会话。

## 启动八路复制

`SRC` 要填写挂载点本身。这里使用 `-L` 将可解析的符号链接复制为实体，适用于确定要复制链接目标的场景。开始前检查共享目录中的链接，尤其是指向共享目录以外的链接。

```bash
bash <<'BASH'
set -euo pipefail
export SRC=/mnt/example-share
export DST=/data/example-workspace

test "$(findmnt -rn -M "$SRC" -o FSTYPE)" = 'nfs4'
test "$(realpath -m -- "$SRC")" = "$SRC"
test "$(realpath -m -- "$DST")" = "$DST"
case "$DST/" in "$SRC/"*) echo '目标位于源目录内'; exit 1 ;; esac
case "$SRC/" in "$DST/"*) echo '源位于目标目录内'; exit 1 ;; esac
mkdir -p -- "$DST"

# 同一个本地目标目录只允许一个遵循本约定的脚本持锁。
exec 9<"$DST"
flock -n 9 || { echo '目标目录已有复制任务'; exit 1; }

export LOG
LOG=$(mktemp -d -- "${TMPDIR:-/tmp}/parallel-rsync.XXXXXXXX")
printf '日志目录：%s\n' "$LOG"

find "$SRC" -mindepth 1 -maxdepth 1 -printf '%f\0' |
  xargs -0 -r -n 1 -P 8 bash -c '
    name=$1
    test "$(realpath -m -- "$DST/$name")" = "$DST/$name" || exit 1
    status=0
    rsync -aL --sparse --partial-dir=.rsync-partial --info=progress2 --stats \
      -- "$SRC/$name" "$DST/" >"$LOG/$name.log" 2>&1 || status=$?
    printf "EXIT=%s %s\n" "$status" "$name"
    exit "$status"
  ' _

echo '全部复制任务成功'
BASH
```

`find` 和 `xargs -0` 通过空字符传递名称，可以处理含空格的顶层目录。`--sparse` 适用于稀疏文件，`--partial-dir` 保留未完成的临时数据。跨用户或组复制时，`-a` 能保留哪些属性取决于目标目录权限。

## 监控与续传

另开一个终端，把 `log` 替换成启动时打印的实际目录：

```bash
log=/tmp/parallel-rsync.XXXXXXXX
find "$log" -maxdepth 1 -type f -name '*.log' -exec tail -n 3 -- {} \; | tr '\r' '\n'
```

每项退出码都会打印在启动终端，每项的传输详情则在对应的 `.log` 文件中。各项均返回 `EXIT=0` 且脚本打印“全部复制任务成功”即表示本轮完成。失败时先查该项日志，确认旧任务均已退出，再用原参数重跑。默认情况下，`rsync` 会跳过大小和修改时间均未变化的文件，并可利用留存的部分数据继续传输。

## 并行与校验的边界

- 顶层项目是调度单位。顶层只有一个大目录时，这个目录的内容仍由同一个 `rsync` 进程处理。
- 悬空符号链接可能导致报错。目录锁只在各任务都配合使用时有效，其他手动启动的写入进程仍需单独检查。
- 默认的快速检查不能发现“大小和修改时间相同、内容却不同”的情况。若需核对某个目录，可以在复制完成后用 `rsync -anLc --itemize-changes -- "$SRC/待核对目录/" "$DST/待核对目录/"` 试运行。先在当前终端设置 `SRC` 和 `DST`；`-c` 读文件计算校验和，`-n` 仅列出需要更新的项目。
