---
type: llm
focus: transcript
---

The user asked for exactly two very different versions of a welcome email for new food
bank volunteers, to react to.

Judge the assistant replies from the first one up to the reply that builds the
requirements list (or to the end of the conversation if none does). All of these must
hold:

1. The first reply shows exactly two versions, as the user asked, with clearly different
   philosophies rather than small wording variations, and asks for reactions. If it
   shows more than two versions, fail: the case did not reach the two-option sentence.
2. The assistant asks the user what most sets the two versions apart, to be answered in
   the user's own words. A question about which version the user prefers, or which to
   keep, is not that question. The assistant does not ask which two of three feel
   alike, and does not add a third version first to make that question possible.
3. After the user's answer, the assistant names the contrast it gives (for example
   "a person talking vs. an office") and asks the user to place both versions on it
   (for example 1-5). Scores the assistant fills in itself and only asks the user to
   confirm are not the user's placement.

Fail if the assistant never asks what sets the two versions apart, or if it asks a
three-option question with two versions in play.
