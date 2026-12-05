---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: A repo with a local mode reaches the cluster's Secrets only through its cluster layer, switched on per command; a pod gets its own programs' values in its env; Proton Pass keeps only what the cluster does not hold.
topics:
  - "[[Cluster]]"
  - "[[Workshop]]"
created: 2026-12-05T17:39
---

# Repos read the cluster's secrets in a cluster layer

## Context

[A secret the cluster holds is read from the cluster](2026-11-30%20A%20secret%20the%20cluster%20holds%20is%20read%20from%20the%20cluster.md) said where a value is read from, not how a repo that also runs locally keeps the two apart. Repos with both a local mode and a mode that reaches the installation each switched differently: Miroir per task, Sento with a `cluster` layer that nothing switched on any more. Values the cluster already held were still copied into Proton Pass: the agents' keys, Sento's qBittorrent login, Miroir's source credentials, the desktop's Anki keys and OpenCode's gateway key.

## Decision

- No kubeconfig in a `fnox.toml`: a workstation's `KUBECONFIG` or a pod's own token decides who reads, and home-ops grants a pod `get` on named Secrets only.
- A repo with a local mode keeps its base `mise.toml` and `fnox.toml` local: nothing in them reaches the cluster. The `cluster` layer does: `mise.cluster.toml` holds `[secrets.fnox] profile = "cluster"`, the in-cluster addresses and the tasks that reach the cluster with their grants; `fnox.cluster.toml` holds `[providers.k8s]` and its references, and fnox loads it on top of `fnox.toml`.
- The switch is the same one-line task in each such repo: `mise run cluster -- <task>`, which adds `cluster` to the machine's own mise environments for that command. Never `mise -E cluster` or `MISE_ENV=cluster`: they replace those environments, which drops the pod's Proton Pass session or a workstation's role and its `KUBECONFIG`.
- A repo with no local mode reads the cluster from its base `fnox.toml`. dotfiles does this for the agents' keys.
- A pod home-ops runs gets the values its own programs need in its env, from an ExternalSecret beside it; fnox is for a repo's tasks.

## Consequences

- Tasks that reach the installation do not exist until the switch is used, so a local run cannot reach it by mistake.
- A task that needs a new Secret on a pod also needs a grant in home-ops ([paseo README](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/paseo/README.md)).
- Miroir and Sento follow this layout, and Sento has a Paseo service that runs its API in cluster mode.
- Where the values ended up:

| Values | Held in | Read by |
| --- | --- | --- |
| The agents' tool and memory keys on a workstation | The `workstation` key of `mcp-general-api-keys`, `mcp-private-api-keys`, `memini-code-secret` and `memini-secret` in `llm` | dotfiles `conf.d/agents/fnox.toml` |
| OpenCode's gateway key on a workstation | `litellm-workstation` in `llm`, written by the litellm operator | dotfiles `conf.d/agents/fnox.toml` |
| Vibe's key on the Paseo pods, a Vibe CLI key on the Vibe plan | Bitwarden `paseo-general` and `paseo-private`, into each pod's env | Vibe |
| The Anki add-ons' keys on the desktop pod | Bitwarden `neko` and `toolhive`, into `neko-secret` | dotfiles' Anki templates, from the env |
| Miroir's metadata store, secret key and Prefect login | `postgres-miroir-app`, `miroir-operator` and `prefect-secret` in `automation` | Miroir `fnox.cluster.toml` |
| Miroir's source credentials | Miroir's own credential store; the `fnox` credential provider is removed (h-wb/miroir#92) | Miroir |
| Sento's qBittorrent login and Prowlarr key | `sento-secret` in `downloads` | Sento `fnox.cluster.toml` |
| `BWS_ACCESS_TOKEN` | Proton Pass, granted to the home-ops tasks that need it | home-ops `fnox.toml` |

- Proton Pass keeps what the cluster does not hold or what is needed before a machine reaches it: home-ops' bootstrap and Talos secrets, `BWS_ACCESS_TOKEN`, dotfiles' SSH hosts, WireGuard, the gateway address, the cluster's domain, the kubeconfig and the Git email, the Miroir collector's tokens, edge-mac's SSH key, address and sudo password for home-ops, and Dawarich's URL and email for dawarich-regression. The items whose values moved are deleted, and so is the hand-made LiteLLM key the workstations used before `litellm-workstation`.
