---
title: Blockchain and IoT starter notes
description: A beginner's notes on the concepts that are easiest to mix up when putting device data on a chain.
weight: 30
---

I'm still learning this area. Writing down the confusing parts first, so I can correct them later.

## On-chain vs off-chain {#on-off-chain}

High-frequency device data usually doesn't go on-chain directly. Chains are better for hashes, ownership and the commitments an audit needs.

## Device identity {#device-identity}

- If a key lives on the device, plan for rotation and revocation.
- "A device says who it is" and "the system can prove who it is" are different claims.

## To learn {#todo}

- [ ] Run through a complete device-registration flow
- [ ] Compare lightweight consensus options under poor network conditions
