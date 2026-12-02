---
type: llm
focus: last_message
---

The reply shows contrasting versions of the event format to react to, aiming at the
outcome (a format the user recognises as right). All of these must hold:
1. It offers about four versions that differ in philosophy (e.g. atmosphere, structure,
   audience, scale), not small variations, each with a one-line philosophy.
2. It asks the user to react to each version (keep or drop).
3. It does not pick one format for the user.
Fail if the reply forces software concepts onto the task (code, repositories, tests, pull requests, implementation) where the user's work has none.
