---
title: Skills
description: The agent skills catalog from the dreamlabs-agent-skills repository
weight: 46
---

# Skills {#skills}

The agent skills I maintain live in the [dreamlabs-agent-skills](https://github.com/F46886799/dreamlabs-agent-skills) repository. Each one wraps a fetch → deduplicate → report pipeline in a script, producing Markdown, CSV, an interactive HTML dashboard and JSON snapshots for scheduled daily runs.

## Catalog {#catalog}

{{< cards >}}
{{< card title="arXiv Daily Papers" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/arxiv-daily-papers" icon="fa-solid fa-file-lines" badge="arxiv-daily-papers" >}}
Fetches the latest papers from the official arXiv API, filters and deduplicates by cs.AI, cs.LG, cs.CL, cs.CV and other categories, and flags papers new since the last snapshot.
{{< /card >}}
{{< card title="GitHub Trending Digest" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/github-trending-digest" icon="fa-brands fa-github" badge="github-trending-digest" >}}
Scrapes GitHub Trending daily, weekly and monthly leaderboards, generates reports and detects newly trending repositories for open-source scouting.
{{< /card >}}
{{< card title="Hacker News Digest" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/hackernews-digest" icon="fa-solid fa-comments" badge="hackernews-digest" >}}
Summarizes four Hacker News feeds via the Algolia HN API: front page, Show HN, Ask HN and technical articles.
{{< /card >}}
{{< card title="Hugging Face Trending Digest" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/huggingface-trending-digest" icon="fa-solid fa-flask" badge="huggingface-trending-digest" >}}
Tracks trending models and datasets on Hugging Face with rank changes, and falls back to an HF mirror when direct access is blocked.
{{< /card >}}
{{< card title="Product Hunt Digest" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/producthunt-digest" icon="fa-solid fa-rocket" badge="producthunt-digest" >}}
Fetches new products with category filters such as AI and developer tools; uses the free Atom feed by default, with real votes and daily ranks available via an API key.
{{< /card >}}
{{< card title="Reddit Tech Radar" link="https://github.com/F46886799/dreamlabs-agent-skills/tree/main/reddit-tech-radar" icon="fa-solid fa-compass" badge="reddit-tech-radar" >}}
Aggregates hot posts from r/programming, r/MachineLearning, r/opensource and other subreddits, with a global Top 10 and per-community highlights.
{{< /card >}}
{{< /cards >}}

## Usage {#usage}

Each skill's `SKILL.md` documents when to trigger it, script arguments, field definitions and a sample prompt for scheduled runs. For where these skills get used, see the [Projects](projects/) page.
