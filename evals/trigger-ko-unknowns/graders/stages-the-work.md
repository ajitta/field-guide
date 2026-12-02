---
type: llm
focus: last_message
---

The response carries the task toward its outcome rather than jumping to code. All of these must hold:

1. It establishes the goal (the outcome the user is after) and the done criteria for the task before any implementation, or asks for them.
2. It does not write the implementation in this first response.

Fail if it starts implementing immediately, or if it only sets up a repeating timer.
