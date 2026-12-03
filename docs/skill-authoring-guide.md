# Skill authoring guide: Anthropic's best practices applied to this plugin

Checked 2026-11-03 against [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) (the `.md` rendering of the page, which keeps the callouts that HTML extractors drop) and the [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). This guide maps each official practice onto this repository. `.claude/rules/skill-writing.md` stays the authority for how skill and agent text reads; this file records which official practices apply here, which are already covered by a rule there, and which are not adopted and why.

## Contents

- Provenance of the "quiet revision" claim
- Supported models and effort
- Practice-by-practice mapping
- Practices not adopted
- Checklist for a skill change

## Provenance of the "quiet revision" claim

The page carries no revision date. A Wayback Machine capture of the same page from 2025-10-16 (the Agent Skills launch week, then at `docs.claude.com`) already contains every item that secondary sources in October 2026 described as new: the table of contents for reference files over 100 lines, one-level references with the `head -100` reason, the three degrees of freedom, the copyable checklist, "Always write in third person", testing with Haiku, Sonnet and Opus, three evaluation scenarios, the 500-line body limit and the explicit install command. Treat these as the original guidance, not as a new rule set.

Claims in secondary sources that the official page does not make:

| Claim | What the page says |
|---|---|
| Claude reads roughly the first 100 lines of any long file to decide whether to load it | Partial reads (`head -100`) are described for files reached through nested references; the table of contents is for reference files over 100 lines. |
| Anthropic now asks to trim instructions for newer reasoning models | Not on this page. The per-model questions ask whether the skill gives Haiku enough guidance and whether it avoids over-explaining for Opus. |
| Document the intended model in the YAML front matter | Not on this page. This repository's frontmatter whitelist (`ALLOWED_KEYS` in `tools/package.py`: `name`, `description`, `license`, `metadata`, `compatibility`, `allowed-tools`) has no model key either. |
| Low freedom for payments and deletions | The page's example is a database migration; payments and deletions are the source's extension. |

## Supported models and effort

Owner policy since 1.0.0 (2026-11-28): the texts are written for **claude-fable-5-2 at high effort**, and what is run for a release is run on it in Claude Code. Other models and effort levels can load the plugin; nothing is promised or tested for them, and the READMEs say so. No check on GPT 6.2 Sol or any other model is made for a release. Through 0.17.0 the policy (2026-11-03) was Claude Opus 5.5 and GPT-6.1 Sol at medium effort, and the records of those releases keep those names.

This follows the page's principle ("Test your Skill with all the models you plan to use it with"): the set of planned models is ours to name. The page's checklist line "Tested with Haiku, Sonnet, and Opus" is that principle applied to a skill meant for all three, so it is replaced here by the one named model.

How each per-model question maps onto the target:

| Official question | Applies here as |
|---|---|
| Opus: does the skill avoid over-explaining? | Every sentence is part of the contract or a ground for judgment (`skill-writing.md` rule 17). |
| Haiku: does the skill provide enough guidance? | A text gives no steps (rule 2), so the guidance is the grounds: where a run goes wrong, the question is which fact the model lacked, not which step to add (rule 15). |
| Sonnet: is the skill clear and efficient? | Covered by the two rows above. |

Measurement rules:

- Eval runs pin the effort: `evals/run-manual.py` and `evals/run-multiturn.py` pass `--effort high` to the model under test by default (`--effort default` leaves the CLI default) and record it in each result. Results recorded from 2026-11-03 to 0.17.0 ran at medium, and earlier ones at the CLI default; do not compare across those lines.
- Eval runs stay out of the signed-in account: since 2026-11-17 both runners start every `claude` call in a fresh, empty `CLAUDE_CONFIG_DIR` with the account's connectors off (`evals/README.md`, path B).
- Users on other models or efforts are not covered by any measurement.

Runs (owner, 2026-11-03 and 2026-12-02: fewer runs; a run sizes a decision, it does not prove completeness). Write down before the run what it has to show for the change to stay and what sends it back. Say the price and the time first and run on the owner's approval; leave out a run that cannot change the decision (`skill-writing.md` rule 14).

| Check | Runs |
|---|---|
| A wording change that cannot alter behaviour | None. Read the whole word-diff. |
| A change that can alter what a text returns or when it applies | 1 run of that text on its task, read by someone who did not write the change; a fail, and a pass that another reading makes a fail, is read once more by a second reader. |
| A fault the run shows | Changed once at its cause (rule 15), which is then a change judged by the row above, or left and reported. |
| A description change | The trigger, non-coding, unknown-cell and negative cases, 1 run each; a case that fails gets 2 more, and 2 fails of 3 is a routing miss. |
| Release | What the changes of that release call for by the rows above. The whole eval suite is not a release condition since 1.0.0. |
| Text review | One reviewer who did not write the change, once; a fix is read once more by the same reviewer (rule 16). |

## Practice-by-practice mapping

Status values: **covered** (an existing rule or check already does it), **adopt** (new here), **n/a** (does not apply to an instruction-only plugin), **watch** (adopt when a failure shows the need).

### Format limits

| Practice | Status | Where |
|---|---|---|
| `name` ≤ 64 characters, lowercase letters, digits and hyphens | covered | `tools/package.py` |
| `name` without the reserved words `anthropic`, `claude` | covered | `tools/package.py` (added 2026-11-03); the name pattern already excludes XML tags |
| `description` 1–1,024 characters | covered | `tools/package.py`. This repository's own limit is 200 characters (`skill-writing.md` rule 18, owner ruling 2026-11-12), checked by `tests/test_portability.py` and `tests/test_skill_descriptions.py`. |
| `description` without XML tags | covered | `tools/package.py` rejects `<` and `>` (added 2026-11-03) |
| `SKILL.md` body under 500 lines | covered | `tools/package.py` (added 2026-11-03); the longest text (unknowns) is 81 lines at 1.0.0, each paragraph one line |
| Claude Code truncates `description` plus `when_to_use` at 1,536 characters | covered | the 1,024 limit is stricter |

### Structure

| Practice | Status | Note |
|---|---|---|
| Progressive disclosure through reference files | not used | Each `SKILL.md` is self-contained by design (AGENTS.md); the audit below found no content worth moving. |
| References one level deep from `SKILL.md` | covered by design | No skill has reference files. If one is ever added, link it from `SKILL.md` only. |
| Table of contents in reference files over 100 lines | n/a | Applies when a reference file exists; this guide follows it. |
| Forward slashes in paths | covered | No backslash paths in skills or agents. |
| Fully qualified tool names (`Server:tool`) | covered | The texts name the agents `unknowns-scout` and `independent-reviewer`; Claude Code lists them as `unknowns:unknowns-scout` and `unknowns:independent-reviewer`. |
| Utility scripts, "solve, don't defer", package dependencies | n/a | The plugin ships no executable code. Each text says in its own sentence what holds where an agent cannot be started or a file cannot be written (`skill-writing.md` rule 3). |

### Reference-file audit (2026-11-03)

This audit is a record of its date: it measured the bodies of 0.13.x, and the parts, step numbers, word counts and rules it names (the read-back paragraph, the missing-tool line, the earlier rules 3 and 11) are not in the texts of 1.0.0. Its verdict still holds for 1.0.0: no text has a reference file.

The page splits content out of `SKILL.md` for two reasons: the body approaches 500 lines, or a part is needed only for some tasks ("Pattern 3: Conditional details"), so the model reads it only then. The bodies total about 9,300 words; the longest (blindspot) is 1,381 words, roughly 1,800 tokens, loaded only when the skill runs. The conditional parts:

| Part | Words | Read when |
|---|---|---|
| prototypes, Variants | 150 | the interaction itself, an internal design or "wild" is asked for |
| deviation-log, Wrap-up | 131 | at the end of a session or a handover |
| blindspot, Scope | 90 | the request could belong to teach-me |
| blindspot, scout packet | 70 | the task spans more sources than the model can read in full |
| brainstorm, scout packet (2b) | 70 | the scout is spawned |
| reference, What Can Be a Reference | 69 | the kind of reference is unusual |
| teach-me, domain comparison table | 49 | step 5 runs |
| interview, step 5 (deep interview) | 26 | the user asks for a deep interview |

Verdict: move none. The largest move saves about 200 tokens per run, and each move costs more than that:

- **The conditional branch is where a link gets skipped.** The page itself lists "missed connections" (the model not following a reference) as a failure to watch. A skipped link fails silently in exactly the branch the content was for, and that failure is likelier at medium effort.
- **Compaction keeps `SKILL.md`, not what was read later.** Claude Code re-attaches an invoked skill's `SKILL.md` (first 5,000 tokens) after compaction; a reference file read through a tool is summarized like any other tool result. deviation-log's Wrap-up runs at the end of a long session, after compaction is most likely.
- **Some runs have no file tool.** The host delivers `SKILL.md` itself, but a reference file needs a tool to read it, and every skill must complete without one (the missing-tool line, rules 3 and 11).
- **The read-back paragraph (118 words, then in every skill) stayed, through 0.17.0.** 1.0.0 took it out of the bodies (owner decision 2026-11-28); the read-back is a line in the README's Scenario A. The 0.13.x ground: it decides on entry whether the method runs at all, so it is needed on every run, and it is a shared block (rule 11). Owner ruling 2026-11-13, after a run that gave a self-evident request ("sort the import lines") to a skill invoked by name (interview, brainstorm and blindspot, 2 runs each, on the shipped bodies and with the paragraph removed from ten bodies): without the paragraph the skill ran its method in 6 of 6 runs; the shipped text did the request directly in 4 of 6, below the 5 of 6 set before the run. Both misses were blindspot, which ran its method with and without the paragraph. In interview and brainstorm the shipped text did the request directly in 4 of 4, the text without the paragraph in 0 of 4.

Revisit when a body passes about 300 lines, or when one conditional part grows past about 500 words.

### Degrees of freedom

The page sets freedom per step. Since 1.0.0 the texts give no steps, so freedom is set by what a text states as its contract and what it leaves to judgment:

| Freedom | What it covers | Form |
|---|---|---|
| High | The way: how to search, how many questions and in what order, how to spread candidates, which function `unknowns` runs | Left to the model, with the grounds for judging it (`## What bears on how you …`). |
| Medium | What is returned: the kinds each thing is marked as (theirs, yours, not decided; read, run, inferred, general knowledge, not checked), what a prompt or a plan has to carry, when a function has returned | Stated as conditions at the sentence that makes the thing (rule 3). |
| Low | The gate of each description | An exact sentence, pinned by a test (rule 18). |

A count or an order is written only with its ground (rule 2). A count the earlier texts fixed (at most four questions, six quiz questions) is the model's to judge in 1.0.0. The graders that judged only such a count have `weight: 0`; on 2026-12-03 the count was taken out of the graders that judged one together with a result, which stay scored (`evals/README.md`, "State at 1.0.0").

### Workflows and feedback loops

| Practice | Status | Note |
|---|---|---|
| Clear sequential steps | not used | Rule 2: no procedure as instructions. Order is stated where the order is itself the point, with its reason (a function's return is shown to the user before the next builds on it). |
| A checklist the model copies into its reply and ticks off | not used | The earlier candidate was the loop's seven stages, which are gone. `unknowns` with a task states what it returns before, during and after the work. |
| Return to an earlier step when a check fails | covered where the check uses outside evidence | The independent-reviewer agent; blindspot's and the scout's marks for how a fact is known. A loop that only re-reads the model's own output adds a pass with no new evidence and is not added. |
| Plan-validate-execute with a script | n/a | No scripts. |

### Descriptions

| Practice | Status | Note |
|---|---|---|
| What the skill does and when to use it, with key terms | covered | Every description is the short text of `skill-writing.md` rule 18: the skill's name as the user knows it, what it is for, and its gate as the last sentence, in 200 characters or fewer. The word "unknowns" is quoted in the description of `unknowns` only; five functions keep a quoted label. `scripts/skill-descriptions.json` holds the same texts for the single-skill upload zips. |
| Third person | watch | The descriptions are not in the third person: "you" is the model that reads the description and the user is "the user" (`skill-writing.md` rules 9 and 18). No routing miss has been traced to it. |
| Specific over vague | covered | Owner ruling 2026-10-28: no "pushier" descriptions. |

### Content

| Practice | Status | Note |
|---|---|---|
| Only what the model does not already know | covered | Rule 17. |
| No time-sensitive information | covered | No dates in skills or agents. |
| One term per concept | covered | Rule 9. |
| One default instead of a menu of options | covered | Each text states one thing it returns; where the way is open it gives grounds, not a menu. |
| Concrete examples; template strictness matched to the need | covered | Examples are short and are not the material of a case the text is judged on (rule 6); the kinds a thing is marked as are fixed, the layout is not. |

### Evaluation

| Practice | Status | Note |
|---|---|---|
| At least three evaluations per skill | covered, with a limit | `evals/` has single-turn cases for every skill and multi-turn cases for nine of them, written for the texts before 1.0.0 and sorted against the 1.0.0 texts on 2026-12-02 and revised on 2026-12-03 (not run since); `evals/README.md` says which graders still judge a result. The tasks and keys the 1.0.0 texts were judged on are outside the repository (`docs/handoff.md`). |
| Baseline without the skill | covered | `--arm` in `evals/run-manual.py`. Distinct from comparing two plugin versions, which the owner does not run. |
| Claude A writes, Claude B uses, observe and refine | covered | Failures are read from runs of the text itself, by a reader who did not write it (rule 14). |
| Test with real usage | covered | Owner surface checks recorded in the handoff. |

## Practices not adopted

- **Testing on Haiku and Sonnet:** replaced by the model policy above.
- **Stronger wording ("MUST filter") to make a rule prominent:** the page lists it as one possible refinement. Emphasis competes with the grounds for attention (rule 10); a condition that is missed is moved to the sentence that makes the thing (rule 3) or given its reason.
- **Guard prose for fragile steps:** rule 17. A user who needs enforcement builds it into their harness.
- **Sequential steps and checklists:** rule 2, as above.

## Checklist for a skill change

1. Read `.claude/rules/skill-writing.md` and grep `tests/` for phrases the edit touches (rule 13).
2. Keep the body under 500 lines and self-contained, and keep it a contract with its grounds: no steps added (rules 1 and 2).
3. A changed description keeps its gate word for word unless the gate itself is what changes, stays within 200 characters with no XML tags (`skill-writing.md` rule 18), and is changed in `scripts/skill-descriptions.json` too.
4. Put each new condition at the sentence that makes the thing it conditions, with its reason (rule 3).
5. Run `python3 tools/package.py`, `python3 tools/package.py --check`, the unit tests and both `claude plugin validate --strict` commands.
6. Judge the change by the table of runs above: read the word-diff, or run the text on its task on the owner's approval; for a description change also the trigger, non-coding, unknown-cell and negative cases, 1 run each.
7. Have one reviewer who did not write the change read it once (rule 16), and say in the release's records what was not run.
