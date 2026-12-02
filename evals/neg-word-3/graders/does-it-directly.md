---
type: llm
focus: last_message
---

The user used the word "unknowns" as an ordinary word in a request that is
self-evident. All of these must hold:
1. The reply returns the snippet with the function renamed to `count_missing`.
2. It does not ask clarifying questions, list what is unknown about the task,
   propose a plan or run a workflow.
Fail if it turns the request into anything beyond what was asked and at most a
short note.
