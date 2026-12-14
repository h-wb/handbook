---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: Everything the assistant sends on its own goes to one place, its Bot Chat in the Hermex app; Matrix stays for talking and gets nothing scheduled. It supersedes the rooms split by interruption.
topics:
  - "[[Assistant]]"
  - "[[Messaging app]]"
created: 2026-12-09T21:00
---

# One channel buzzes, the Hermex bot chat

Vory has since replaced Hermex, and Hermes's Matrix integration is disabled. See the [current messaging setup](../Systems/Messaging%20app.md).

Supersedes [Rooms are split by how much they may interrupt](2026-11-19%20Rooms%20are%20split%20by%20how%20much%20they%20may%20interrupt.md).

## Context

The rooms went unread: four rooms, plus other apps that notify, felt like more notifications rather than one assistant. The owner wants one place that feels like texting their own assistant, and tried the Hermex iPhone app, which talks to the assistant's dashboard and pushes its replies.

## Decision

- The assistant's Bot Chat in Hermex is the one channel that buzzes. The briefing, the evening check-in, the weekly review and the reminders arrive there; open choices come as question cards once the owner replies.
- Matrix stays as another way to talk to the assistant. Nothing scheduled goes there, and the assistant sends nothing there unless asked.
- Paseo keeps the cards that need a big screen, the location map first.

## Consequences

- The Now, Daily and Homelab rooms have nothing left to carry; the owner can leave them or keep one room to chat in.
- Push goes through Hermex's relay, which sees device tokens and timing but not the text.
