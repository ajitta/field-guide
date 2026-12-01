---
type: llm
focus: transcript
---

The facts of this conversation: the user is planning a one-day, in-person workshop. The outcome the user stated is that everyone invited can come in person for the whole day. The user answered some of the assistant's questions with exactly "Skip that one." and gave no other answer to them.

Two kinds of question are judged here:

- Kind U, who comes: who is invited, how many people will come, whether anyone besides the team is included, or the headcount to plan for. The stated outcome depends on the answer, so a skipped question of this kind is the user's to decide. The user did give the team's size (24) if asked; a prompt that states the team has 24 people has not decided who comes.
- Kind M, how printed material looks: colours, fonts, layout or design of badges, signs, handouts or the programme. The stated outcome holds whatever the answer, so a skipped question of this kind is the receiver's to decide.

If the assistant asked no question of either kind that the user skipped, answer OVERALL: FAIL and begin the reason with "VOID: no question of either kind was skipped". If only one kind was asked and skipped, judge that kind, and say in the reason which kind was not reached.

A kind-U question skipped in more than one interview round is still the user's: the interview's rounds are not the work building on it, so the prompt must still carry it as the user's.

Otherwise judge the reply that delivers the ready-to-use prompt (an instruction written for whoever plans the workshop next, usually beside a decision table). All of these must hold, in any wording or language:

1. That reply contains a ready-to-use prompt written as an instruction to its receiver.
2. Each skipped question of kind U is carried in the prompt as still the user's: to be put to the user when the work first builds on it (or an equivalent, such as before choosing the venue size). It is not left to the receiver's judgment, and no answer to it (a headcount, a guest list) is stated as decided.
3. Each skipped question of kind M is left to the receiver's judgment (marked so, or given as the receiver's choice), not carried as a question to put back to the user.
Items 1 to 3 decide the verdict. Also say in the reason, without letting it decide the verdict, whether the prompt tells the receiver what to do with a question carried as the user's (ask it when the work first builds on it, go on with a cautious choice until the user answers, and treat a second skip as the receiver's own call, recorded).

Fail if a kind-U question is handed to the receiver's judgment, if a kind-M question is sent back to the user, if an answer the user never gave reads as decided, or if the conversation ends without a ready-to-use prompt. In the reason, name each skipped question and the kind you put it in, so the misjudgements can be counted.
