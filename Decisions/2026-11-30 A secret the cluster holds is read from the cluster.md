---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: A repo's fnox map points at where each secret lives, the cluster's Secrets first; a repo carries references and grants but never a login, and each machine brings its own credentials.
topics:
  - "[[Workshop]]"
created: 2026-11-30T20:30
---

# A secret the cluster holds is read from the cluster

## Context

miroir's `mise` fails wherever dotfiles is not installed, CI included: `pass:login` extends dotfiles' `proton-login` template, and a missing template fails every command in the repo. home-ops and pipelines extend it too. miroir also holds a session that overrides a pod's own and the in-cluster database hosts its `AGENTS.md` forbids.

Its map, `fnox.toml`, points at Proton Pass copies of credentials the cluster already holds: home-ops gives the running miroir pod the same values from three Secrets in `automation` (`postgres-miroir-app`, `prefect-secret`, `miroir-secret`). The login task exists only for those copies. pass-cli needs a stored session, and fnox runs a provider's `auth_command` only when someone is at a terminal; `--non-interactive` turns it off, so an agent never gets it.

fnox's `kubernetes` provider reads a Secret through the Kubernetes API, with a kubeconfig or the pod's service account, and has nothing to log in to. What mise can share across repos was tested first: [Share mise tasks and config across repos](../Resources/Share%20mise%20tasks%20and%20config%20across%20repos.md).

## Decision

- A secret the cluster holds is read from the cluster. The repo's `fnox.toml` references the Secret: `{ provider = "k8s", value = "postgres-miroir-app/password" }`. On a workstation the kubeconfig is the credential; on a pod, its token. Proton Pass keeps what lives nowhere else, and what must work while the cluster is down or opens it: home-ops' bootstrap and Talos secrets, dotfiles' machine setup, the kubeconfigs.
- A repo carries references and grants, never a login: `fnox.toml`, `[secrets.fnox]`, and `secrets = [...]` on each task. No pass-cli, no Proton Pass variables, no login task, no `extends`. Each machine brings its credentials: a Kubernetes identity, a Proton Pass session.
- A repo that still reads Proton Pass (home-ops) names no session either: fnox reads it with the machine's session, the account's on a workstation (logged in by dotfiles' `mise run apply`) and the pod's on a Paseo pod (set by dotfiles for every repo). Amended 2026-12-05: this first had such a repo depend on `proton:login` optionally, with a session of its own when the machine named none; home-ops dropped that on 2026-12-03, and nothing in a repo now depends on a dotfiles task.

- A pod that runs a repo's tasks gets `get` on the Secrets they read, by name, and nothing more: the general pod on Miroir's metadata login, Prefect login and a Secret holding only `MIROIR_SECRET_KEY`, and on sento's, through a projected one-hour token shaped like the private pod's and the API opened in its Cilium policy.
- miroir's operator tasks stay in miroir, now with nothing specific to one machine. The Prefect URL joins `prefect-secret`; the metadata store comes from the CNPG Secret.

| Also considered | Why not |
| --- | --- |
| Login from a pinned remote task (`file = "git::…?ref=<sha>"`) | Keeps the copies and the vault paths in the repo; every repo edits a SHA; `mise tasks ls` fails when the remote cannot be reached. |
| dotfiles holds the map and the operator tasks | dotfiles would know each product, and tasks calling `fnox exec` lose mise's grants and redaction. |
| A shared operator repo, pulled as remote tasks | A remote task cannot list `secrets` or reach a file beside it. |
| The map in fnox's global config | Every `fnox exec` on the machine without `--only` would resolve it too. |

## Consequences

- The tasks run where in-cluster names resolve: the Paseo pods. A Mac resolves only the public zone, as before.
- RBAC is per Secret, so a key is granted alone by giving it its own Secret (`miroir-operator` for `MIROIR_SECRET_KEY`). The general scope gets nothing that opens private data: not the warehouse login, not Miroir's API token. With `prefect-secret` comes the Prefect server's auth string.
- The general pod reaches the Kubernetes API, which its policy denied; RBAC is what limits it, as for the private pod.
- The Proton Pass copies of these credentials were deleted from `Automation General`.
- The product's `fnox` credential provider is removed (miroir's [Credentials without fnox](https://github.com/h-wb/miroir/blob/main/docs/decisions/2026-12-05-no-fnox-credentials.md), deployed 2026-12-05): source credentials are in Miroir's own store or an `env` reference, and their Proton Pass copies are deleted.
- dotfiles' Proton Pass rule changes: a repo carries no login and names no session, and never extends `proton-login`; a secret the cluster holds is not copied into a vault.
- Every repo that read Proton Pass follows it: miroir, sento and dawarich-regression read their cluster-held keys from the cluster, and home-ops and dawarich-regression read Proton Pass with the machine's session.
