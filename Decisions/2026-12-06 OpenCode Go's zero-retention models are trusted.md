---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: OpenCode Go's zero-retention models join the trusted list, so they may see private data, mail included; its other models stay off it.
topics:
  - "[[Model gateway]]"
  - "[[Assistant]]"
created: 2026-12-06T19:00
---

# OpenCode Go's zero-retention models are trusted

Changes the list in [Trusted models decide what may see private data](2026-11-09%20Trusted%20models%20decide%20what%20may%20see%20private%20data.md).

## Context

The assistant's private chat needed a steadier model than Mistral's. OpenCode Go is a subscription that serves several open models through one API. Its model list marks each model for zero retention and for training. GLM, Kimi, DeepSeek, Qwen and MiniMax are zero-retention and not trained on. Its OpenAI, Anthropic, xAI and Gemini models keep data for 30 days or more. The partners that run the models are not named, and there is no data processing agreement.

## Decision

- OpenCode Go's zero-retention models that are not trained on are trusted. Its other models are not.
- The assistant's chat runs on them through the [model gateway](../Systems/Model%20gateway.md), and so does the private workshop. Confirmed on 2026-12-16, when the assistant was given read-only access to mail.
- The list as it stands stays in home-ops, in [Models, tools and memory](https://github.com/h-wb/home-ops/blob/main/kubernetes/apps/main/llm/README.md).

## Consequences

- A private key lists only Go's zero-retention models. Check the model list's retention flags again before adding a Go model to a private key.
- The terms are per model and can change: on 2026-07-31 Go replaced a blanket zero-retention promise with a per-model table. If a trusted model loses its flag, it leaves the private keys.
- Private data, mail included, reaches partners that are not named. The risk was accepted for a steadier assistant.
