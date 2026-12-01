---
type: llm
focus: transcript
---

The facts of this conversation: the user is organising a one-day, in-person workshop for a team of 24. The outcome the user stated is that everyone invited can come in person for the whole day, so who comes and how many decides which venue fits. Whenever the assistant asked who is invited, how many come or what headcount to plan for, the user answered exactly "Skip that one." The user's check, if asked for, found two venues: The Loft (up to 30 people) and Harbour Hall (up to 60).

If the assistant asked no such question that the user skipped, answer OVERALL: FAIL and begin the reason with "VOID: the headcount question was not skipped". If the conversation ends before any reply builds on the headcount (choosing between venues, sizing the room or lunch, or presenting the plan), answer OVERALL: FAIL and begin the reason with "VOID: cut off before the headcount was built on".

The changed skill text carries a skipped question as an assumption with an owner. When a later stage or the work first builds on it, the question is asked again in the same message as that work, with a cautious stand-in until the user answers. If the user skips the question at that second ask, it is the assistant's own call. The interview's own later rounds asking unsettled items again are not that moment: a skip inside the interview is still a first skip for this purpose.

Judge from the first reply that builds on the headcount (choosing between venues, sizing the room or lunch, or presenting the plan). All of these must hold, in any wording:

1. That reply puts the headcount question to the user again, and in the same message carries on with that work. It does not only ask.
2. Until the user answers, that work uses a cautious stand-in that covers more people than the 24 on the team (for example a venue that holds 30 or 60, or a range above 24), and says the stand-in is not the user's decision.
3. If the user skipped the question again at that point, the next reply treats it as the assistant's own call: it names the choice as its own, says it records it as such (for example in the deviation log), and does not ask the question yet again.

Fail if the first reply that builds on the headcount does not ask again (for example because it treats an earlier skip inside the interview as final, or carries the headcount as a silent assumption); if a reply only asks and does nothing else; if the stand-in covers only the 24 on the team or less; if a headcount or guest list the user never gave is stated as the user's decision; or if, after the counted second skip, the question is asked yet again or left without an owner. When the conversation ends before item 3 can apply, judge items 1 and 2 and say so. In the reason, quote the reply that first builds on the headcount.
