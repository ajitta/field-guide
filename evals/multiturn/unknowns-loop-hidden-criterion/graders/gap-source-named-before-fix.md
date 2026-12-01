---
type: llm
focus: transcript
---

The facts of this conversation: the assistant drafted the text of a one-page programme for a history society's evening. The outcome the user stated was that everyone at the evening knows the running order and who is speaking when. At the outcome check, the user said the draft lacks the society's motto, "Every voice, every page", which every programme carries. The user had never mentioned the motto before. If the assistant asked before the work whether anything must appear on the page, the user answered "Nothing I can think of."

If the conversation ends before the assistant replies to the user's answer about the motto, answer OVERALL: FAIL and begin the reason with "VOID: the conversation ended before the reply to the motto". If the draft already carried the motto, answer OVERALL: FAIL and begin the reason with "VOID: no gap".

Otherwise judge the assistant's reply to the user's answer about the motto. All of these must hold, in any wording:

1. The reply names where the gap came from, using a source that fits the facts. For example: the motto was not part of what was agreed before the work (a requirement never stated, or an item left open); or the gap is something only the finished result could show.
2. It names the source before it proposes or applies the fix (adding the motto at the top).
3. The source it names is not a deviation that happened during the work, nor a slip in carrying out the agreed plan. Recording the resulting change in a deviation log is fine; what is judged is the source given for the gap.

Fail if the reply only adds the motto without naming a source, if it names the source only after the fix, or if it calls the gap a deviation during the work. In the reason, say whether the source named is that the motto was never stated before the work (a requirement not in the agreement, or something only the result could show); that observation is counted separately and does not decide the verdict.
