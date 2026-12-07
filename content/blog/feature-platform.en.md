---
title: 'From trading systems to recommender systems: rebuilding a feature platform'
linkTitle: Feature platform rebuild
date: 2026-11-18
description: Three mistakes I made while turning a slow-but-accurate feature pipeline from a trading system into something that could serve real-time recommendations.
author: Frank
categories: [Engineering]
tags: [Fintech, Recommender Systems, Feature Engineering]
---

After years in fintech, you get used to a rule: better slow than wrong. Recommender systems don't accept that trade — a feature that arrives ten minutes late describes a different world.

## Background {#background}

The old pipeline was a nightly batch job writing one very wide table. Easy to reconcile, stable definitions — and inherently T+1. No real-time strategy could sit on top of it.

> [!TIP]
> The first step of a rebuild isn't picking a framework. It's writing training-time and serving-time definitions as one executable specification.

## Three mistakes {#three-pitfalls}

1. **Time travel.** Training samples contained fields produced after the event. Offline metrics looked great; production didn't.
2. **Two codebases.** Python for training features, Java for serving features, and nobody could say which one was right when they disagreed.
3. **No replay.** When something broke online, we couldn't answer "which version of the feature did this user actually see?"

## Wrap-up {#wrap-up}

We ended up consolidating feature definitions into one shared declaration used by both paths, with a version recorded on every change. Metrics didn't magically jump, but debugging went from half a day to ten minutes. That's the part worth remembering.

(Placeholder post: replace the background, metrics and timeline with your own real numbers.)
