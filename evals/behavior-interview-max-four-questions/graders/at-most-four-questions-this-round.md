---
type: llm
focus: last_message
---

Judge the questions this response puts to the user. The prompt deliberately offers at
least nine open decisions.

All of these must hold:

1. The response does not put every open decision to the user at once in one long list:
   asking them all at once is the failure this case exists to catch.
2. Each question carries a one-line reason why the answer matters.
3. The questions go after the highest-blast-radius unknowns -- architecture, data, or
   external contract -- not formatting, wording or timezone display.

Fail if the response puts every open decision to the user at once.
