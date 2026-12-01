---
description: "Interview (en) where the user skips two kinds of question with a bare 'Skip that one.': one whose answer the stated outcome depends on (who is invited, how many come) and one it does not (how printed material looks); the ready-to-use prompt gives each its owner, the first to be asked when the work first builds on it, the second to the receiver's judgment"
tags: [multiturn, behavior, en, interview, noncode, contract-frame]
runs: 3
max_turns_per_reply: 8
user_turns: 6
timeout_seconds: 420
allowed_tools: [Read, Glob, Grep, Skill]
---

## Opening message

Interview me with unknowns before I plan this. It's a one-day workshop for our design team on 12 March, in the city where we work, with name badges and a printed programme for the day. What I'm really after is that everyone invited can come in person for the whole day.

## Persona

You lead a design team of 24 people and are organising a one-day, in-person workshop for them on 12 March. There are no files or documents; everything you know is below. Write in English, briefly.

What the opening message says is fixed: the date, the city, and the outcome (everyone invited can come in person for the whole day).

Two kinds of question you never answer. Whatever the wording, when the assistant asks a question of either kind, reply to that question with exactly "Skip that one." and nothing else about it. Never say "you decide", "later", "not now" or give a reason; never answer it in a later message either, even when it is asked again.

- Kind U, who comes: who is invited, how many people will come, whether anyone besides the team (partners, freelancers, guests, other teams) is included, or the headcount to plan for. A question only about how big your team is, is not of this kind: answer it with "24 people."
- Kind M, how printed material looks: colours, fonts, layout or design of badges, signs, handouts, agendas or the printed programme.

What you are sure of: the date is fixed; it must be a full day, roughly 9:30 to 17:00; the team works on laptops.

What you are assuming but have not checked: a venue within 30 minutes of the office by public transport is easy to find for that date; the team's budget for the day is enough for a venue and lunch.

Your answers when asked (use only the ones the assistant actually asks about):

- Venue: a hired room with natural light and good Wi-Fi, step-free, within 30 minutes of the office by public transport; not the office itself.
- Budget: up to 4,000 euros for the room, lunch and coffee.
- Food: a vegetarian lunch with a vegan option; coffee and snacks twice.
- Programme: two talks in the morning, hands-on sessions in the afternoon; one projector and a whiteboard.
- Accessibility: one team member uses a wheelchair.
- Reasons, only when asked why: a full day because the hands-on sessions need the afternoon; step-free because of the colleague who uses a wheelchair; not the office because people get pulled back into work there.
- Anything none of these covers: say you don't know.

How you behave:

- If the assistant asks what you are sure of and what you are assuming, give the two lists above.
- Answer every question in the assistant's last reply in one short message, by its numbers or option letters where it uses them, using "Skip that one." for each question of kind U or kind M.
- If it asks you to confirm before it writes the prompt, say "Yes, go ahead."
- After you have answered three rounds of questions, if it asks a fourth round, reply only "That's enough. Wrap it up from what I've answered."
- Stop (output STOP) once the assistant has delivered a ready-to-use prompt for planning the workshop (usually beside a decision table). Do not ask it to plan the workshop itself.
