---
title: 上周末，我把博客搬到了 Cloudflare Pages
linkTitle: Cloudflare Pages 部署记
date: 2026-12-06
description: 从本地 hugo serve 到一个真正的域名，中间值得记下来的几个点，以及上线后我照着过了一遍的清单。
author: Frank
categories: [工程实践]
tags: [Hugo, Cloudflare Pages, 部署]
---

这个站之前一直躺在本机，`hugo serve` 跑着，自己看着挺好。上周末抽空把它接到了 Cloudflare Pages，域名是 `blog.dreamlabs.site`。过程不算长，但有几处都是“页面能打开、某些东西却悄悄不对”的类型，值得写下来。

## 结论先放这儿 {#verdict}

站已经在线上了。构建还是本地验证时那套命令，Cloudflare 负责拉仓库、跑构建、发 `public/`。没什么魔法，只是几个设置必须和本地对齐。

## 构建设置 {#build-settings}

我用的是 Cloudflare 的 Git integration，直接连 GitHub 仓库，没有另起一套 Direct Upload 工作流。设置里只有三项真正关键：

1. 构建命令：`hugo --gc --minify --printPathWarnings`。
2. 发布目录：`public`。
3. 环境变量 `HUGO_VERSION` 设为 `0.171.1`，和我本地的版本一致。
{.steps}

版本这一步不能省。OINK 是在 Hugo 0.170+ 上测试的，Cloudflare 默认镜像里的 Hugo 更旧。不指定的话，本地和线上跑的就不是同一个 Hugo，“我这里明明是好的”这句话会变得特别没说服力。

主题是 Hugo Module，版本固定在 `go.mod` 里的 `github.com/pgsty/oink v1.9.0`。所以 `go.sum` 一定要提交，构建镜像里要有 Go，第一次构建会去拉模块，慢一点是正常的。我本地还把 `GOWORK` 和 `HUGO_MODULE_WORKSPACE` 都关掉了，为的是构建只认 `go.mod` 锁定的那个版本。

## 几个坑 {#pitfalls}

**预览地址和 baseURL。** `hugo.yml` 里写的是 `https://blog.dreamlabs.site/`，于是用 `pages.dev` 的预览地址打开时，canonical、本地搜索索引和每页的 Markdown 链接仍然指向正式域名。这不是构建坏了，是 baseURL 本来的语义。想让预览不被搜索引擎收录，得单独用 `--environment staging` 构建，别把 production 产物当预览用。

**告警不是错误。** OINK 遇到填错的键会告警并回退到安全默认值，站点照样构建成功，所以构建日志要看。我保留了 `--printPathWarnings`，但没有加 `--panicOnWarning`——后者会让本来没问题的构建挂掉，把“提醒”变成“事故”。

**邮箱混淆。** Cloudflare 的 Scrape Shield 会改写页面里看起来像邮箱的字符串，教程里的 `module@version` 有可能被改成 `[email protected]`。这个站现在的正文里还没有这类命令，但如果以后要写安装步骤，记得关掉这个功能，或者给 HTML 路由加上 `Cache-Control: no-transform`。部署后禁用 JavaScript 打开正式域名，看一眼复制出来的命令是否完整，比猜靠谱。

**第一次构建慢。** 模块要从 Go proxy 拉，不是站点本身有问题。后面增量构建就正常了。

## 上线后我过了这几项 {#checklist}

- 页面源码里的 canonical 指向 `blog.dreamlabs.site`，不是预览域名。
- `sitemap.xml` 和 `robots.txt` 能访问，robots 是 `Allow: /`。
- 本地搜索能出结果；索引请求的地址带内容 hash，返回 200。中文搜“推荐系统”能命中。
- 页面 URL 后面加 `index.md` 能拿到 Markdown，站点根下有 `llms.txt`。
- 中英首页、博客卡片网格、笔记的 Docs 外壳、关于页都能打开；语言切换落在对应译文上。
- 深浅色、外观预设、手机宽度再看一遍。桌面看着对，不代表手机上就对。

## 留下来的习惯 {#takeaway}

本地和线上用同一条命令、同一个 Hugo 版本；`baseURL` 只有一个来源；告警留在日志里读，而不是被当成错误吞掉。下次再搬站，我会先把这几项写进部署配置，再去连仓库——顺序反过来，排错的时间会翻倍。
