---
title: 技能
description: dreamlabs-agent-skills 仓库里的 Agent 技能清单
weight: 46
---

# 技能 {#skills}

我维护的 Agent 技能都放在 [dreamlabs-agent-skills](https://github.com/F46886799/dreamlabs-agent-skills) 仓库里。每个技能把「抓取 → 去重 → 生成报告」这条链路封成脚本，产出 Markdown、CSV、可交互 HTML 与 JSON 快照，方便每天定时跑。

## 技能清单 {#catalog}

{{< cards >}}
{{< card title="arXiv 每日论文速递" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/arxiv-daily-papers" icon="fa-solid fa-file-lines" badge="arxiv-daily-papers" >}}
从 arXiv 官方 API 抓取最新论文，按 cs.AI、cs.LG、cs.CL、cs.CV 等分类过滤去重，并标记相比上次快照新出现的论文。
{{< /card >}}
{{< card title="GitHub 热门项目日报" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/github-trending-digest" icon="fa-brands fa-github" badge="github-trending-digest" >}}
抓取 GitHub Trending 日榜、周榜与月榜，生成报告并识别新上榜项目，用于开源情报与技术选型。
{{< /card >}}
{{< card title="Hacker News 热度日报" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/hackernews-digest" icon="fa-solid fa-comments" badge="hackernews-digest" >}}
基于 Algolia HN API 汇总首页热榜、Show HN、Ask HN 与技术文章四路数据。
{{< /card >}}
{{< card title="Hugging Face 热榜日报" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/huggingface-trending-digest" icon="fa-solid fa-flask" badge="huggingface-trending-digest" >}}
抓取 Hugging Face 热门模型与数据集双榜，计算排名变化；国内网络自动回退到 HF 镜像站。
{{< /card >}}
{{< card title="Product Hunt 热门产品日报" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/producthunt-digest" icon="fa-solid fa-rocket" badge="producthunt-digest" >}}
抓取海外新品，支持 AI、开发者工具等分类过滤；默认用免费 Atom feed，配置 API Key 后可拿到真实票数与日榜。
{{< /card >}}
{{< card title="Reddit 技术热点雷达" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/reddit-tech-radar" icon="fa-solid fa-compass" badge="reddit-tech-radar" >}}
按社区汇总 r/programming、r/MachineLearning、r/opensource 等板块的热帖，给出全站 Top 10 与分板块观察。
{{< /card >}}
{{< /cards >}}

## 用法 {#usage}

每个技能目录下的 `SKILL.md` 写明了触发方式、脚本参数、字段口径与定时任务的示例提示词。想看这些能力用在哪些具体事情上，可参考[项目](projects/)页面。
