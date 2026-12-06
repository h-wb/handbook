---
aliases:
  - miroir-collector
area: "[[Homelab]]"
categories:
  - "[[Systems]]"
feeds:
  - "[[Warehouse]]"
hosted: device
reviewed: 2026-12-06
status:
  - active
summary: "On a device: reads local sources, masks what must not leave, and delivers the rest to the warehouse."
type:
  - record
created: 2026-11-24T22:00
---

# Device collector

A small program on each of your machines that feeds the [warehouse](Warehouse.md). It sends rows as they are and never interprets them.

## Where its code is

The program is part of [miroir](../Repos/miroir.md): [collector/README.md](https://github.com/h-wb/miroir/blob/main/collector/README.md). Its settings on your laptop are in [dotfiles](../Repos/dotfiles.md): [docs/roles/mac.md](https://github.com/h-wb/dotfiles/blob/master/docs/roles/mac.md#the-collector). The always-on Mac reads [Messages](Messages.md), which the laptop no longer sends; its settings are in [home-ops](../Repos/home-ops.md): [hosts/edge-mac/README.md](https://github.com/h-wb/home-ops/blob/main/hosts/edge-mac/README.md#miroir-collector).

## Related

![[Related.base#Everything]]
