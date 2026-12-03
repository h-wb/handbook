---
aliases:
  - Home Assistant
area: "[[Homelab]]"
categories:
  - "[[Systems]]"
hosted: self
reviewed: 2026-12-03
status:
  - active
summary: Home automation, on the edge node.
type:
  - service
uses:
  - "[[Cluster]]"
created: 2026-11-24T22:00
---

# Home hub

Runs the house's automations. It gives the [assistant](Assistant.md) no live signals today (HOMEL-47).

## Where its code is

[home-ops](../Repos/home-ops.md), under `talos/edge`: Home Assistant, the MQTT broker and Zigbee2MQTT are containers on [the edge node](https://github.com/h-wb/home-ops/blob/main/talos/edge/README.md). The node is a VM on a Mac with the Zigbee dongle passed through: [hosts/edge-mac](https://github.com/h-wb/home-ops/blob/main/hosts/edge-mac/README.md).

## Related

![[Related.base#Everything]]
