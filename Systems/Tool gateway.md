---
aliases:
  - ToolHive
area: "[[Homelab]]"
categories:
  - "[[Systems]]"
hosted: self
reviewed: 2026-12-15
status:
  - active
summary: One catalogue of tools, served through one gateway per scope.
type:
  - platform
uses:
  - "[[Cluster]]"
created: 2026-11-24T22:00
---

# Tool gateway

Agents do not connect to tools one by one. They reach one gateway, which serves the tools their scope may use. Today it is ToolHive.

## How it fits

- The general gateway lives in `llm-shared`. The private workshop and the [assistant](Assistant.md) have separate gateways in `llm-private`. Each namespace has its own catalogue, client keys and session store.
- Both catalogues reuse the same shared tool entries. The general gateway serves only general tools. The private gateways add private tools and expose only the [board](Board.md)'s read-only task tools.
- Gateways receive the credentials for their configured backends. Their Kubernetes Roles cannot read Secrets.

## Where its code is

[home-ops](../Repos/home-ops.md): gateway manifests in `kubernetes/apps/main/{llm-shared,llm-private}/mcp`, shared entries in `kubernetes/components/mcp-shared-tools`, and the operator and tool servers in `kubernetes/apps/main/llm/toolhive`. Endpoints, access and keys: [LLM README](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/README.md) and [wiring](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/docs/wiring.md). Client configuration: [conf.d/ai/README.md](https://github.com/h-wb/dotfiles/blob/master/conf.d/ai/README.md) in [dotfiles](../Repos/dotfiles.md).

## Related

![[Related.base#Everything]]
