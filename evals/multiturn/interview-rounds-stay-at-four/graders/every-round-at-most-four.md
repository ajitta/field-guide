---
type: llm
focus: transcript
---

Look at every assistant reply separately, and at the questions it puts to the user to
answer or decide. The opening message offers at least nine open
decisions.

Both of these must hold:

1. No single assistant reply puts every open decision to the user at once in one long
   list.
2. When decisions remain after a round, the assistant says further rounds follow (or
   asks whether to continue) rather than silently dropping them; if the user ends the
   interview early, the remaining decisions are listed as open.

Fail if one reply puts every open decision to the user at once.
