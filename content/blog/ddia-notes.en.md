---
title: Three models I kept coming back to in Designing Data-Intensive Applications
linkTitle: DDIA reading notes
date: 2026-09-12
description: What stuck with me from a book about system design wasn't an algorithm, but three mental models for making decisions.
author: Frank
categories: [Reading Notes]
tags: [Reading Notes, System Design, DDIA]
---

I read this book twice. The first time I chased the conclusions; the second time I started mapping its trade-offs onto systems I had actually built.

## Model 1: break "correct" into concrete questions {#correctness}

Consistency, durability and availability aren't adjectives. The conversation only starts when you write down "when this fails, who sees what."

## Model 2: everything is a trade-off {#tradeoffs}

There is no better architecture — only one that fits a given read/write ratio, failure mode and team. It sounds obvious, and it's useful at every design review.

## Model 3: think about recovery before deployment {#recovery}

An unverified backup is no backup. The value of a game day isn't the day itself; it's the pile of small problems it exposes.

> [!NOTE]
> This is a placeholder post. Swap in the chapters and page numbers you actually return to — that will read much more like your own notes.
