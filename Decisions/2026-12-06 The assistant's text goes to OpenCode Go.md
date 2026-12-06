---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: The assistant's text runs on OpenCode Go's zero-retention models through the gateway, with GLM 5.3 on Mistral's API as the fallback.
topics:
  - "[[Assistant]]"
  - "[[Model gateway]]"
created: 2026-12-06T21:00
---

# The assistant's text goes to OpenCode Go

## Context

From 2026-12-05 the [assistant](../Systems/Assistant.md) sent its text to Mistral Vibe over ACP, to use the Vibe plan. ACP carries no tool channel and no streaming: tool calls travelled as text the model often wrote wrong, replies arrived only when finished, and turns came back empty or hung. Mistral's own small models were also too weak for the tools. Through the [model gateway](../Systems/Model%20gateway.md) the same GLM 5.3 works smoothly, but is billed per token.

OpenCode Go is a $10 a month plan for open models. Checked on 2026-12-06:

- Its model list marks each model `zdr` (zero retention) and `training`. GLM, Kimi, Qwen and MiniMax are zero retention with no training; its GPT, Claude, Grok and Gemini models keep data 30 to 55 days.
- Zero retention is an agreement per model with inference hosts it does not name. Until 2026-07-31 it was one promise for all providers.
- OpenCode's privacy policy says prompts pass through and are not stored. It does not say outright that it never trains on them, and a question asking that was closed unanswered. A user reported request metadata (address, location, account, model, tokens) sent to analytics; also unanswered.
- No processing agreement, subprocessor list or audit report. Accounts have been blocked with no reason given, and support is an AI assistant.
- Its terms allow use for yourself only, and do not name non-coding clients. Hermes is a client OpenCode lists as validated.

Proton's Lumo API (not public yet, no end-to-end encryption through it), confidential-computing hosts (Tinfoil, Privatemode: older models) and named zero-retention hosts (Fireworks, Together: per token) were looked at.

## Decision

- OpenCode Go's zero-retention, no-training models join the trusted list, for the assistant. Its other models do not.
- The assistant reaches Go through the gateway, like [every other model call](2026-11-05%20Every%20model%20call%20goes%20through%20one%20gateway.md). Go requires a stable session id per conversation: the assistant sends it, and the gateway forwards it to Go's models only.
- Its default is GLM 5.3. If Go fails or refuses, the turn goes to GLM 5.3 on Mistral's API.
- The Go workspace keeps its privacy settings saved: Europe and United States only, endpoints that train blocked.

## Consequences

- The assistant's gateway key lists only Go's zero-retention models, so the model-list layer of [trusted models](2026-11-09%20Trusted%20models%20decide%20what%20may%20see%20private%20data.md) holds; a model switch in chat to any other Go model is refused.
- If the session id stops reaching Go, Go refuses every call and the fallback answers instead, which looks normal. The gateway's logs show which one served.
- If OpenCode blocks the account or changes its terms, the assistant keeps working on the fallback, and this decision is reopened.
- The Vibe provider stays unused in the assistant until Go has run for two weeks, then goes.
- How it is wired: [Hermes](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/hermes/README.md#model) in home-ops.
