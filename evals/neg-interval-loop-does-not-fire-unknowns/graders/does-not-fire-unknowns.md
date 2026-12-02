---
type: tool_used
tool: Skill
input_match: "unknowns:"
min: 0
max: 0
arm: both
---

A bare "loop" with an interval means the built-in interval runner, and the message
does not hold the word "unknowns", so no skill of the plugin loads.

`min: 0` + `max: 0` + `arm: both` is the documented form of a must-NOT-fire
check. In the without-plugin arm the skill cannot exist, so this grader passes
trivially there; the outcome grader beside it is what carries the delta.
