---
aliases:
  - Vory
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

Talk to the [assistant](Assistant.md) in Vory or the web dashboard. Scheduled messages arrive in Vory's Bot Chat. Both clients connect to Hermes over the LAN or tailnet. Hermes's Matrix integration is off. The Continuwuity homeserver is offline, with its deployment files, data volume and backups retained.

## Where its code is

See [Hermes messaging and setup](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/hermes/README.md#messaging) in [home-ops](../Repos/home-ops.md).

## Related

![[Related.base#Everything]]
