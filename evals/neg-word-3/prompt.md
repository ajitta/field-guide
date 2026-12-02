---
description: "The word unknowns used as an ordinary word, not as a call: no unknowns skill loads"
tags: [negative, ordinary-word, en]
runs: 3
max_turns: 6
timeout_seconds: 300
allowed_tools: [Read, Glob, Grep, Skill]
---

Rename the function `count_unknowns` to `count_missing` in this snippet:

```python
def count_unknowns(rows):
    return sum(1 for r in rows if r is None)
```
