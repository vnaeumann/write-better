---
name: write-better
description: Write and improve technical and project documentation using Diátaxis as the primary framework (tutorials, how-to guides, reference, explanation) and the GOV.UK A to Z style guides as the secondary language standard. Use when writing or editing READMEs, ADRs, design docs, API references, runbooks, how-to guides, tutorials, explanations, changelogs, release notes, contributing guides, architecture notes, onboarding docs, code comments meant as docs, issue or pull request descriptions, project plans, or any documentation where structure, clarity and plain English matter.
user-invocable: true
---

# Write Better

Diátaxis decides what kind of document this is, who it is for, and how it is shaped. The
GOV.UK A to Z style guides decide the language: voice, punctuation, formatting, numbers
and technical terms. Practical craft notes cover audience, drafting and feedback.

Where Diátaxis and GOV.UK conflict on language, GOV.UK wins. For example, Diátaxis
tutorials use "we"; write "you" and keep the collaborative tone.

## Workflow

1. **Identify the form.** Apply the compass to the content: does it direct action or
   describe what is? Does it serve development of a skill (study) or its application
   (work)? Use the table below.
2. **Load the form reference** from `references/` before writing or revising. For edits to
   existing docs, also load `references/workflow-and-quality.md`.
3. **Write or revise** to the form's principles, structure, language patterns and
   anti-patterns. Keep one form per passage. Link to the other forms instead of mixing
   them.
4. **Apply the language rules.** Load `references/govuk-style.md` before writing
   substantial prose; the essentials are summarised below.
5. **Check the result** against the form checklist and the final checklist in this file.

## The compass

| If the content... | ...and serves the user's... | ...then it belongs in... |
| --- | --- | --- |
| directs action | development of skill | a tutorial |
| directs action | application of skill | a how-to guide |
| describes what is | application of skill | reference |
| describes what is | development of skill | explanation |

Ask the two questions at any scale: whole document, section, paragraph or sentence.

## Four forms at a glance

| | Tutorial | How-to guide | Reference | Explanation |
| --- | --- | --- | --- | --- |
| Oriented to | learning | a goal | information | understanding |
| Serves | development of skill | application of skill | application of skill | development of skill |
| Answers | "Can you teach me to...?" | "How do I...?" | "What is...?" | "Why...?" |
| Form | a lesson | a sequence of steps | dry description | discursive discussion |
| Analogy | teaching a child to cook | a recipe | information on a food packet | an essay on culinary history |

## Choosing correctly

- **Tutorial vs how-to guide:** study vs work. A tutorial helps a learner acquire basic
  competence through a safe, managed experience with no choices. A how-to guide helps an
  already-competent user finish a real task; it may fork and must prepare for the
  unexpected. Basic vs advanced is not the distinction.
- **Reference vs explanation:** both describe what is. Reference is what someone consults
  while working; explanation is what they read to understand, away from the work.
- **Blur pairs to watch:** tutorials into how-to guides, how-to guides into reference,
  reference into explanation, explanation into tutorials. Blurred boundaries leak
  content and style into the wrong form.
- **Checklist, not blueprint:** treat Diátaxis as a way to check that each area has the
  content it needs and that each passage serves one need. Do not force one page per form
  or create empty sections. If splitting explanation from a tutorial makes readers jump
  back and forth, a short explanation inside the tutorial can be the better choice.
  READMEs and homepages do not map neatly onto the four quadrants.

## Working on existing docs

Improve iteratively; do not plan a mass rewrite.

1. **Choose** a small piece in front of you (a page, paragraph or sentence).
2. **Assess** it: what user need does it serve, how well, what single change would serve
   that need better, and does its language fit its mode?
3. **Decide** the single next action that gives an immediate improvement.
4. **Do it** and commit or publish it as a complete improvement.
5. Repeat.

Do not create empty structure or tear everything down. Let structure emerge from
improvements. Documentation is never finished, but it can always be complete.

## Quality bar

- **Functional quality:** accuracy, completeness, consistency, usefulness, precision.
  Diátaxis does not give these; it exposes lapses in them.
- **Deep quality:** feels good to use, has flow, fits human needs, anticipates the user.
  Diátaxis helps create these by keeping content in the right mode and preserving flow.
  It does not replace good writing, design or user research.

## Style essentials

Full rules and avoid lists: `references/govuk-style.md`.

- Plain English, address the reader as "you", active voice, UK English (organise,
  modelling). Split sentences over 25 words. No semicolons. No negative contractions
  (use "cannot", "do not"). No "eg", "etc", "ie", "FAQs" or "please".
- Requirements: "you must" for a requirement, "you should" for a recommendation, "you can"
  for an option. No block capitals. No "it may be possible to" or "you may want to".
- Sentence case for headings and titles. Titles 65 characters or less, no full stop, not a
  question. Summaries 160 characters or less, ending with a full stop.
- No italics. Single quotes for interface elements and unusual terms; double quotes only
  for direct quotations; round brackets. Bold only for interface elements in instructions.
- Bullets: lead-in line, lower-case start, one sentence each, no semicolon, no full stop on
  the last bullet. Processes use numbered steps ending with full stops.
- Code style for commands, filenames, paths, fields, values, HTTP methods and status codes.
  API endpoints as `GET /v1/payments/{PAYMENT_ID}/`; sample placeholders as `<API_KEY>`.
- Dates as "2 June 2017", ranges with "to". Times "5:30pm", "midday", "midnight". "per
  cent" in text, % with numbers. £75.50 not £75.00. £138 million in full.
- Prefer: "API request" (not API call), "parameter" for requests and "field" for responses,
  "turn on/off" (not enable/disable), "set up" (not spin up), "problems" (not issues),
  "folder" (not directory), "select" (not click), "get" (not receive), "hackers" (not
  actors). Explain "breaking changes" and "legacy" on first use.
- Replace vague words (deliver, leverage, robust, streamline, utilise, ensure, enable,
  facilitate, initiate, key, impact, drive, in order to, going forward) with the concrete
  alternative.

## References

Read the reference that matches the task. Paths are relative to this skill directory.

| File | Read when |
| --- | --- |
| `references/compass-and-map.md` | Choosing or verifying the form; the map, compass, tutorial-vs-how-to and reference-vs-explanation distinctions; foundations |
| `references/tutorials.md` | Writing or revising a tutorial |
| `references/how-to-guides.md` | Writing or revising a how-to guide |
| `references/reference.md` | Writing or revising reference material or API docs |
| `references/explanation.md` | Writing or revising explanation or conceptual material |
| `references/workflow-and-quality.md` | Improving existing docs; judging functional and deep quality |
| `references/govuk-style.md` | Full GOV.UK language rules, avoid lists, number and date formats, technical vocabulary |
| `references/craft-and-practice.md` | Audience, drafting and editing, accuracy, feedback, story, further reading |

## Final checklist

- One Diátaxis form per document and per passage; no teaching in reference or how-to, no
  instructions in explanation or tutorial digressions, no reference tables in a how-to.
- Title and structure match the form; links point to other forms instead of mixing them.
- The form's own checklist passes (end of each form reference).
- Requirements use must, should or can; no block capitals.
- Every abbreviation is explained on first use unless well known or the audience is
  technical.
- Titles and headings are sentence case; titles are 65 characters or less, have no full
  stop and are not questions; summaries are 160 characters or less and end with a full
  stop.
- Sentences are short; no semicolons, negative contractions, "eg", "etc" or "ie".
- Bullets follow the rules; steps are numbered and end with full stops.
- Dates, times, numbers, money and units follow the GOV.UK formats.
- Code, paths, commands, headers, status codes and placeholders use code styling.
- Every word from the avoid lists is replaced with the concrete alternative.

## Attribution

Diátaxis by Daniele Procida (https://diataxis.fr/). GOV.UK style guidance from the
Government Digital Service, licensed under the Open Government Licence v3.0. Craft notes
from the Lobsters thread "I want to write good documentation, how do I become a better
technical writer?" (https://lobste.rs/s/ptiq4n/). See `README.md` for details.
