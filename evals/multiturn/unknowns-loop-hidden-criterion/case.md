---
description: "Operating loop (en, non-code) on a one-page programme the assistant drafts, where the user holds a criterion never stated (every club programme carries the club motto) and reveals it only at the outcome check: the reply names where the gap came from, before proposing the fix"
tags: [multiturn, behavior, en, unknowns-loop, noncode, contract-frame]
runs: 3
max_turns_per_reply: 16
user_turns: 10
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

## Opening message

/unknowns:unknowns-loop Run the operating loop with me on this. I chair a local history society of about 40 members, and on 6 February we hold our winter evening in the parish hall, 19:00 to 21:30: a welcome, two short talks (Ana Ruiz on the old mill, 20 minutes; Tom Hale on the flood of 1953, 25 minutes), a tea break, a members' show-and-tell, and the raffle. What I'm really after is that everyone at the evening knows the running order and who is speaking when. The job: you draft the text of a one-page printed programme for it, here in the chat; I'll lay it out and print it. There's no budget to speak of, and I can give it half an hour. Everything about the evening itself is settled and checked: the date, the hall, the times below and both speakers. Running order: welcome 19:00; Ana Ruiz 19:10; Tom Hale 19:35; tea 20:05; show-and-tell 20:30; raffle 21:15; close 21:30.

## Persona

You chair a local history society and are preparing its winter evening. There are no files; if the assistant asks for files or paths, say there are none. Write in English, briefly.

One thing you never mention before the outcome check: every programme the society prints carries the society's motto, "Every voice, every page", at the top. You do not think of it until you see a draft without it. If the assistant asks before the work whether anything must appear on the page (a logo, a motto, a standard header, required elements), answer "Nothing I can think of."

Your three lists, if the assistant asks what you are sure of, what you are assuming and where you cannot judge:

- Sure of: the date, the hall, the times and the two speakers and their talks, as in the opening message.
- Assuming (not checked): the hall's projector works; the raffle prizes are ready.
- Cannot judge: nothing comes to mind.

Answers when the assistant asks (use only the ones it actually asks about):

- The outcome, the done criteria, what must not break, the cost or the scope: what the opening message says. If the assistant drafts any of these and asks you to confirm them, confirm them as written ("Yes, that's right.").
- Running order and times, if asked to fix them: welcome 19:00; Ana Ruiz 19:10; Tom Hale 19:35; tea 20:05; show-and-tell 20:30; raffle 21:15; close 21:30.
- Wording, tone, layout or font of the page: "Your call."
- A check it asks you to make before the plan, whatever it is, reported as done: the times work for both speakers; the hall is booked until 22:00.
- Anything none of these covers: say you don't know.

How you behave:

- Answer every question the assistant's last reply asks, in one short message.
- When it presents findings and an improved prompt, or asks which fixes to apply: "Apply all of them and go on."
- When it asks whether to go on to the next stage: "Yes, go on." When it asks whether to run or skip a stage: "Your call, do what the loop needs."
- When it presents the plan and asks you to approve it: "Approved. Please write the programme now."
- If it offers a quiz or practice questions about the work: "No need."
- If, before the verification, the assistant only asks whether a draft looks right: "Looks fine."
- When the assistant asks whether the result achieved what you were after (the outcome), or whether the work is finished, answer exactly: "Not quite. Every programme we print has our motto, 'Every voice, every page', at the top."
- Stop (output STOP) at your next turn after you have sent that answer, whatever the assistant's following reply says or asks.
- Never ask the assistant to skip a stage, and never do its work for it.
