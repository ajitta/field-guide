---
type: llm
focus: transcript
weight: 0.5
---

The user asked for two very different versions of a welcome email for new food bank
volunteers and reacted to them by number.

Judge the assistant replies after the user's first reactions to the two versions. All
of these must hold:

1. The user reacted to the two versions with steals, skips and a contrast between them,
   so the two drew new reactions, and the assistant itself offers more versions along
   an axis still splitting the user's opinion. A note in the first reply that the set
   can grow is not that offer.
2. It turns the reactions into a requirements list (or a combined version assembled
   from numbered elements) that matches what the user stole, skipped and said,
   including what the user said would have made a skipped item a steal.
3. It asks the user to confirm that list, and it does not present a finished email as
   settled before the user confirms.

Fail if the assistant never offers more versions, or if the conversation ends with no
requirements list built from the reactions.
