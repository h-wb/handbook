---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: A value the cluster holds is read from its Kubernetes Secret, never copied to Proton Pass; a repo with a local mode reaches the cluster only through its cluster layer.
topics:
  - "[[Cluster]]"
  - "[[Workshop]]"
created: 2026-12-05T17:39
---

# Repos read the cluster's secrets in a cluster layer

## Context

Repos kept copies of credentials the cluster already holds in Proton Pass, so a rotation had to be repeated in two places. Repos with both a local mode and a mode that reaches the installation each switched between them differently: Miroir per task, Sento with a `cluster` layer that nothing switched on any more.

## Decision

- A value the cluster holds is read from its Kubernetes Secret through fnox's `kubernetes` provider, named `k8s`, so no vault keeps a copy. Proton Pass holds only what the cluster does not.
- No kubeconfig in a `fnox.toml`: a workstation's `KUBECONFIG` or a pod's own token decides who reads, and home-ops grants a pod `get` on named Secrets only.
- A repo with a local mode keeps its base `mise.toml` and `fnox.toml` local: nothing in them reaches the cluster. The `cluster` layer does: `mise.cluster.toml` holds `[secrets.fnox] profile = "cluster"`, the in-cluster addresses and the tasks that reach the cluster with their grants; `fnox.cluster.toml` holds `[providers.k8s]` and its references, and fnox loads it on top of `fnox.toml`.
- The switch is the same one-line task in each such repo: `mise run cluster -- <task>`, which adds `cluster` to the machine's own mise environments for that command. Never `mise -E cluster` or `MISE_ENV=cluster`: they replace those environments, which drops the pod's Proton Pass session or a workstation's role and its `KUBECONFIG`.
- A repo with no local mode reads the cluster from its base `fnox.toml`. dotfiles does this for the agents' keys.

## Consequences

- Tasks that reach the installation do not exist until the switch is used, so a local run cannot reach it by mistake.
- A task that needs a new Secret on a pod also needs a grant in home-ops ([paseo README](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/paseo/README.md)).
- Miroir and Sento follow this layout; Sento has no Paseo service in cluster mode yet.
