---
title: "用 LaTeXmk 重新编译论文并核对投稿源码包"
date: 2026-12-01
authors:
  - "萌睡梦"
tags:
  - "LaTeX"
  - "论文排版"
  - "WSL"
---

提交修订稿时，我会从同一份源码生成最终 PDF 和 ZIP，再逐一核对。下面以 WSL 中使用 pdfLaTeX 的工程为例，主文件为 `main.tex`。若模板指定 XeLaTeX，将编译选项 `-pdf` 换成 `-xelatex`。

## 重新编译 PDF

进入工程目录，将输出写入 `build/`。若编译失败，日志中的文件名和行号可以帮助定位第一处错误。

```bash
cd ~/projects/paper
latexmk -pdf -interaction=nonstopmode -file-line-error -halt-on-error -outdir=build main.tex
```

编译成功后打开 `build/main.pdf`，检查图表、交叉引用和参考文献，并按投稿模板核对页数与作者信息。

## 用同一份源码打包

新建一个空的临时目录作为交付目录，避免 ZIP 中混入上次打包留下的文件。以下假设正文拆分在 `sections/`，图片位于 `figures/`，文献库名为 `references.bib`。按实际目录调整这些名字，把模板依赖的本地 `.cls`、`.sty`、`.bst` 或要求提交的 `.bbl` 也列入命令。

```bash
package_dir=$(mktemp -d)
cp build/main.pdf "$package_dir/paper.pdf"
zip -r "$package_dir/source.zip" main.tex references.bib sections/ figures/
```

## 检查提交文件

```bash
cd "$package_dir"
unzip -l source.zip
unzip -t source.zip
pdfinfo paper.pdf
sha256sum paper.pdf source.zip > SHA256SUMS
```

`unzip -l` 显示文件清单，适合检查是否漏了图片或模板。`unzip -t` 验证压缩数据能否读出。要确认源码包本身能重新生成 PDF，可把 ZIP 解压到空目录，用相同的命令再编译一次。

在 WSL 中运行 `explorer.exe .` 可以用资源管理器打开交付目录。若要核对复制后的文件，保留同一份 `SHA256SUMS`，在副本所在目录运行 `sha256sum -c SHA256SUMS`。
