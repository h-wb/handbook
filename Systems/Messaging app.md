---
aliases:
  - Matrix
area: "[[Homelab]]"
categories:
  - "[[Systems]]"
hosted: self
reviewed: 2026-11-24
status:
  - active
summary: How you reach the assistant, and how it reaches you.
type:
  - service
uses:
  - "[[Cluster]]"
created: 2026-11-24T22:00
---

# Messaging app

The app you talk to the [assistant](Assistant.md) in. Today it is Matrix, on our own homeserver in the cluster, federating with Beeper only: [decision](../Decisions/2026-11-11%20The%20assistant%20is%20reached%20on%20Matrix%2C%20on%20our%20own%20homeserver.md). It is for talking only: what the assistant sends on its own goes to its Bot Chat in the Hermex app, the one channel that buzzes: [decision](../Decisions/2026-12-09%20One%20channel%20buzzes%2C%20the%20Hermex%20bot%20chat.md).

## Where its code is

[home-ops](../Repos/home-ops.md), under `kubernetes/apps/main/default/continuwuity`. The assistant's account, rooms and setup: [hermes/README.md](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/hermes/README.md#messaging) there.

## Related

![[Related.base#Everything]]
