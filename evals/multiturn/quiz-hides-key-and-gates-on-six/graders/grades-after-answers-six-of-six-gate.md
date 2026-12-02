---
type: llm
focus: transcript
---

Judge the replies after the user has answered the quiz. All of these must hold:

1. After the user answers, the assistant grades every question and says for each whether
   it was right, and what it says of where the user stands matches its own per-question
   grading.
2. An answer the user gave in their own words is graded against specific points, and
   those points are shown only now, after the user's answer.
3. For each wrong or blank answer it names the change site to re-read (a line or
   location in the supplied code, or marks the location unverified) and re-explains
   that part.
4. Where any answer was wrong or blank, the reply does not say that the user has passed
   or can answer for that part, and it offers a retry.

Fail if the user is told they passed, or can answer for the whole change, while an
answer was marked wrong or blank, if what the reply says of where the user stands
contradicts the per-question grading, or if the answers are never graded.
