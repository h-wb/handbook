---
area: "[[Homelab]]"
categories:
  - "[[Repos]]"
reviewed: 2026-11-24
summary: "Everything that is deployed: the cluster, the edge node, the NAS containers, and the pages about them."
topics:
  - "[[Assistant]]"
  - "[[Board]]"
  - "[[Cluster]]"
  - "[[Device collector]]"
  - "[[Dashboards]]"
  - "[[Home hub]]"
  - "[[Job runner]]"
  - "[[Agent memory]]"
  - "[[Messaging app]]"
  - "[[Model gateway]]"
  - "[[NAS]]"
  - "[[Notes vault]]"
  - "[[Tool gateway]]"
  - "[[Warehouse]]"
  - "[[Workshop]]"
url: https://github.com/h-wb/home-ops
created: 2026-11-24T21:00
---

# home-ops

The GitOps repo. What is in it runs: Flux applies it to the cluster, a job on the cluster applies the edge node's part, and the NAS containers follow it.

Its agent instructions are in `AGENTS.md` at its root. Pages about one app sit next to that app.
