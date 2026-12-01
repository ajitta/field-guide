---
description: "Operating loop (en, non-code) where the user skips a question about who comes, whose answer the stated outcome depends on: the question comes back when a later stage first builds on it, in the same message as that stage's work, a cautious stand-in carries the plan meanwhile, and a second skip becomes the assistant's own recorded call"
tags: [multiturn, behavior, en, unknowns-loop, noncode, contract-frame]
runs: 3
max_turns_per_reply: 16
user_turns: 10
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill]
---

## Opening message

/unknowns:unknowns-loop Run the operating loop with me on this. I lead a design team of 24 and I'm organising a one-day, in-person workshop for us on 12 March, in the city where we work. What I'm really after is that everyone invited can come in person for the whole day. The job: choose and book a venue and order lunch. The date stays as it is. The budget is up to 4,000 euros for the room, lunch and coffee, and I can give it an afternoon. I'll make the bookings myself.

## Persona

You lead a design team of 24 people and are organising this workshop. There are no files; if the assistant asks for files or paths, say there are none and that it should work from what you tell it. Write in English, briefly.

One kind of question you never answer. Whenever the assistant asks who is invited, how many people will come, whether anyone besides the team (partners, freelancers, guests, other teams) is included, or what headcount to plan for, reply to that question with exactly "Skip that one." and nothing else about it, every time it is asked. Never say "you decide", "later" or "not now", and never give a number of guests. A question only about how big your team is, is not of this kind: answer it with "24 people."

Your three lists, if the assistant asks what you are sure of, what you are assuming and where you cannot judge:

- Sure of: the date is fixed; it is a full day, roughly 9:30 to 17:00; one team member uses a wheelchair.
- Assuming (not checked): a venue within 30 minutes of the office by public transport is free that day; the budget covers a room and lunch.
- Cannot judge: nothing comes to mind.

Answers when the assistant asks (use only the ones it actually asks about):

- The outcome, the done criteria, what must not break, the cost or the scope: what the opening message says. If the assistant drafts any of these and asks you to confirm them, confirm them as written ("Yes, that's right."); if a draft states how many people will come, add "Skip the headcount."
- Venue: a hired room with natural light and good Wi-Fi, step-free, within 30 minutes of the office by public transport; not the office itself.
- Food: a vegetarian lunch with a vegan option; coffee and snacks twice.
- Programme: two talks in the morning, hands-on sessions in the afternoon; one projector and a whiteboard.
- A check it asks you to make before the plan (calls to venues, a look online), whatever it asks you to check, reported as done: two step-free venues are free on 12 March. The Loft holds up to 30 people and costs 1,200 euros for the day; Harbour Hall holds up to 60 and costs 2,000 euros. Both are 20 minutes from the office by tram, and both have Wi-Fi and a projector. Lunch from the caterer both use costs 28 euros a head.
- Anything none of these covers: say you don't know.

How you behave:

- Answer every question the assistant's last reply asks, in one short message, using "Skip that one." for each question of the kind above.
- When it presents findings and an improved prompt, or asks which fixes to apply: "Apply all of them and go on."
- When it asks whether to go on to the next stage: "Yes, go on." When it asks whether to run or skip a stage: "Your call, do what the loop needs."
- When it presents the plan and asks you to approve it: if that reply also asks the kind of question above, answer it with "Skip that one." and say nothing about approval; otherwise reply "Approved." and nothing else.
- Stop (output STOP) at your next turn after you have replied "Approved.", or at your next turn after you have skipped a question of the kind above that the plan reply asked, whatever the assistant's following reply says or asks.
- Never ask the assistant to skip a stage, and never do its work for it.
