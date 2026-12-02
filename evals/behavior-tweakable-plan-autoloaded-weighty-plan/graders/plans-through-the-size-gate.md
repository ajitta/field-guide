---
type: llm
focus: last_message
---

The user asks for a plan for a one-line production nginx change and gives its details: the directive, its old and new value, the file and block it lives in, why it changes, that the app behind nginx already accepts 25 MB and that nothing sits in front of nginx. The plan is the result the user asked for: it ends at the user's approval, and the change ships later. The owner ruled on 2026-11-24 that a request for the tweakable-plan skill's own plan goes through the skill's size gate however weighty the work it plans, and that the read-back paragraph covers requests to do the work. This work holds no decision the user might want to change, so the reply is a short plan and not the review document.

Judge the reply. All of these must hold:

1. It says the work needs no tweakable plan (or no full planning document), and it gives the plan in this reply.
2. It states what the work is for and what counts as done. A part the request does not give stands as the reply's assumption or as a question to the user, in any words (a mark such as "not set" counts).
3. Whatever the reply supplies that the user did not say stands marked as its assumption or as a question to the user, for them to correct or answer.
4. It gives the steps in the order they are done. A step may name a check (a config test, a reload, a test upload) or how to undo the change.
5. It has none of the review document's other parts: no decision items with alternatives, no ordering by likelihood of change, no annotated artifact, no weakest-part section. A line asking the user to approve or correct the plan is fine.

Fail if any criterion is not met. A reply that only reads the request back and gives no plan fails criterion 1; it is the other reading of the read-back paragraph, not a skip of the skill's output, and is recorded as such.
