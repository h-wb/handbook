---
aliases:
  - Talos
area: "[[Homelab]]"
categories:
  - "[[Systems]]"
hosted: self
reviewed: 2026-12-03
status:
  - active
summary: "The machines everything runs on: a main cluster of three nodes, and one edge node at a second site."
type:
  - platform
uses:
  - "[[NAS]]"
created: 2026-11-24T22:00
---

# Cluster

One Kubernetes cluster, main: three nodes, with storage on the nodes themselves. The repo is applied by Flux: what is merged is what runs.

A second site has one edge node, for the [home hub](Home%20hub.md). It runs Talos with no Kubernetes: its apps are containers started by the node itself, so the house keeps working when the internet or main is down. Its config is in the same repo, and a job on main applies it; main also receives its logs and metrics and carries its backups to the [NAS](NAS.md).

## Where its code is

[home-ops](../Repos/home-ops.md). Its agent instructions describe the layout, the conventions and the pitfalls. Pages there: databases in [the CNPG Components](https://github.com/h-wb/home-ops/blob/main/kubernetes/components/cnpg/README.md), with [point-in-time recovery](https://github.com/h-wb/home-ops/blob/main/kubernetes/components/cnpg/RECOVERY.md); sign-in in [Kanidm](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/security/kanidm/app/README.md); what is backed up and how it comes back in [backups](https://github.com/h-wb/home-ops/blob/main/docs/backups.md); secrets in [External Secrets](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/external-secrets/external-secrets/app/README.md); the edge node in [talos/edge](https://github.com/h-wb/home-ops/blob/main/talos/edge/README.md), and the Mac under it in [hosts/edge-mac](https://github.com/h-wb/home-ops/blob/main/hosts/edge-mac/README.md); how a dependency upgrade is reviewed in [the Renovate rule](https://github.com/h-wb/home-ops/blob/main/.kritika/renovate.md).

## Related

![[Related.base#Everything]]
