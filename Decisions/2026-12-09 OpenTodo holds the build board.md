---
area: "[[Homelab]]"
categories:
  - "[[Decisions]]"
summary: The build board moves from Orbit to OpenTodo's Build workspace, reached by agents as a separate build account; it supersedes the Orbit trial.
topics:
  - "[[Board]]"
created: 2026-12-09T12:00
---

# OpenTodo holds the build board

Supersedes [Orbit holds the build board](2026-11-24%20Orbit%20holds%20the%20build%20board.md).

## Context

Orbit's trial ran until 2026-12-08. Meanwhile the personal tasks moved to OpenTodo, and a pilot from 2026-12-08 put one outcome of the board, `HOMEL-43`, in OpenTodo's `Build` workspace. On 2026-12-09 the owner decided to move the whole board (HOMEL-199).

## Decision

The whole board moves to OpenTodo's `Build` workspace, ending the pilot early: [the board](../Systems/Board.md). It moved sorted and pruned, not copied: what was done, overtaken or a duplicate was closed in Orbit with a line saying why.

- Under a parent project `Build board`, a project per outcome named by what will be true, and areas for what never finishes (upkeep, the warehouse, ideas); each step a task titled `<n> · <title>`, written `HOMEL-<n>` everywhere else; the section is the status.
- Agents reach it as a separate build account that is a member of the board's projects only, so it never sees the owner's personal tasks. The general gateway lists all its tools; the private gateways list its read tools only.
- The assistant's own OpenTodo token sees every workspace, Build included, so its rule never to write the board is an instruction, not a token.
- Orbit leaves every gateway. Its app stays deployed, read-only, until the owner says it goes; its tasks point to Build.

## Consequences

- A project the build account creates is shared with nobody. A new outcome's project is created or shared by the owner.
- OpenTodo has no running task numbers: the note of `Build board` holds the next one, and whoever creates a task raises it.
- Tasks cannot move between projects that are shared differently, so every outcome project is shared the same way.
