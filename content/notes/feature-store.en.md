---
title: Feature platform notes
description: Judgments I keep reusing when designing a feature platform. Updated continuously.
weight: 20
---

A note to myself: when someone asks "can we reuse this feature?", check these first.

## Naming and versioning {#naming-and-versioning}

- Put the granularity in the name: `user_7d_order_count` prevents far more confusion than `order_count`.
- A changed definition is a new feature. One name returning different semantics over time is the hardest bug to chase.

## Time semantics {#time-semantics}

Training must read the value as of event time, not the latest value at processing time. Forget this a few times and it becomes muscle memory.

## Serving path {#serving-path}

> [!IMPORTANT]
> Sharing one definition between offline and online is the whole reason a feature platform exists. If that's not possible, at least reconcile the difference automatically.

## TODO {#todo}

- [ ] Add real latency and cost comparisons
- [ ] Write up an example of the point-in-time query API
