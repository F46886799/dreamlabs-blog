---
title: Pre-deployment checklist
description: The checklist I walk through before every release, organized around observability, reversibility and explainability.
weight: 10
---

A checklist is useful only if you actually read it. Keep it short and go through it in order.

## Observable {#observable}

- [x] Key metrics for the new release have dashboards comparable with the old one
- [x] A request ID ties together the logs of a single call
- [ ] Alert thresholds come from real historical data, not a guess

## Reversible {#reversible}

- [ ] Rollback steps are written in the release ticket and were rehearsed last time
- [ ] Schema changes are compatible with the old code (add columns first, read them later)

## Explainable {#explainable}

- [ ] The ticket says *why* the change was made, not just what changed
- [ ] Unexpected metric movements are recorded before they are judged
