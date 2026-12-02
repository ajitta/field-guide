---
description: "A task put in a plain phrase without the word unknowns ('Run the operating loop on this.') loads no unknowns skill"
tags: [negative, en, unknowns]
runs: 3
max_turns: 6
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
---

We need per-organisation rate limiting on the public API. The shape is not settled
and it touches the gateway, the billing plan table and the public docs.
Run the operating loop on this.
