---
name: write-better
description: Write and improve technical and project documentation using Diátaxis as the primary framework (tutorials, how-to guides, reference, explanation), the GOV.UK A to Z style guides as the secondary language standard, and an anti-slop pass that removes AI-sounding prose. Use when writing or editing READMEs, ADRs, design docs, API references, runbooks, how-to guides, tutorials, explanations, changelogs, release notes, contributing guides, architecture notes, onboarding docs, code comments meant as docs, issue or pull request descriptions, project plans, or any documentation where structure, clarity and plain English matter, including requests to deslop or rewrite docs that read like they were written by an AI.
user-invocable: true
---

# Write Better

Diátaxis decides the form of a document. The GOV.UK A to Z style guides decide the
language. The anti-slop rules decide whether it reads like a person wrote it.

Where Diátaxis and GOV.UK conflict on language, GOV.UK wins. For example, Diátaxis
tutorials use "we"; write "you" and keep the collaborative tone.

## Workflow

1. **Identify the form.** Apply the compass below to the whole document, then to each
   section and paragraph.
2. **Read the matching references only.** One form reference, plus
   `references/workflow-and-quality.md` for edits to existing docs,
   `references/govuk-style.md` for substantial prose, and `references/anti-slop.md`
   before returning anything. Do not read the whole library.
3. **Write or revise** to the form's principles. Keep one form per passage and link to
   the other forms instead of mixing them.
4. **Apply the language rules.** Essentials are below; the full avoid lists and formats
   are in `references/govuk-style.md`.
5. **Run the deslop pass** in `references/anti-slop.md`. Start with its 8-step pass and
   the word list.
6. **Check** against the form's checklist and the final checklist in this file.

## The compass

| If the content... | ...and serves the user's... | ...then it belongs in... |
| --- | --- | --- |
| directs action | development of skill | a tutorial |
| directs action | application of skill | a how-to guide |
| describes what is | application of skill | reference |
| describes what is | development of skill | explanation |

Ask the two questions at any scale: does it direct action or describe what is? Does it
serve development of a skill (study) or application of that skill (work)?

## Four forms in one line each

- **Tutorial:** a lesson for a learner (study). A safe, managed path with no choices.
- **How-to guide:** steps for an already-competent reader to finish a real task (work). May
  branch and must allow for things going wrong.
- **Reference:** neutral description of the machinery, consulted while working.
- **Explanation:** background, reasons and trade-offs, read away from work.

Basic vs advanced is not the test; study vs work is. A tutorial can teach advanced
material and a how-to guide can cover a basic task. Full comparison tables are in
`references/compass-and-map.md`.

## How to use the references

The reference files are a library, not a template to ship as-is. Read the one or two that
match the task, adapt them to this document, and keep the reader's need first. If a rule
makes the document worse for the reader, do not force it.

Diátaxis is a checklist, not a blueprint. Do not create empty sections or split every
form onto its own page. A short explanation inside a tutorial can serve the reader better
than a link they will not follow. READMEs and homepages do not map onto a single quadrant;
most are a short explanation plus a quick start.

## Improving existing docs

Work in small steps. Choose one small piece in front of you (a page, paragraph or
sentence). Assess what user need it serves, how well, and what single change serves that
need better. Make that change and commit it as a complete improvement. Repeat. Do not
plan a mass rewrite or tear the structure down. Full workflow and the quality model are
in `references/workflow-and-quality.md`.

## Style essentials

Full rules, avoid lists and formats: `references/govuk-style.md`.

- Plain English, address the reader as "you", active voice, UK English (organise,
  modelling). Split sentences over 25 words. No semicolons. No negative contractions (use
  "cannot", "do not"). No "eg", "etc", "ie", "FAQs" or "please".
- Requirements: "you must" for a requirement, "you should" for a recommendation, "you can"
  for an option. No block capitals. No "it may be possible to" or "you may want to".
- Sentence case for headings and titles. Titles 65 characters or less, no full stop, not a
  question. Summaries 160 characters or less, ending with a full stop.
- Single quotes for interface elements and unusual terms; double quotes only for direct
  quotations. Bold for interface controls in instructions and a key term on first
  mention. Italics for a term defined on first use, titles of works, or one short note.
  Underline links only. Break dense text into paragraphs of 2 to 4 sentences with similar
  weight, and use bullets for lists of three or more. See Formatting for scanning in
  `references/anti-slop.md`.
- Bullets: lead-in line, lower-case start, one sentence each, no semicolon, no full stop
  on the last bullet. Processes use numbered steps ending with full stops.
- Code style for commands, filenames, paths, fields, values, HTTP methods and status
  codes. API endpoints as `GET /v1/payments/{PAYMENT_ID}/`; placeholders as `<API_KEY>`.
- Dates as "2 June 2017", ranges with "to". Times "5:30pm", "midday", "midnight".
  "per cent" in text, % with numbers. £75.50 not £75.00. £138 million in full.
- Prefer: "API request" (not API call), "parameter" for requests and "field" for
  responses, "turn on/off" (not enable/disable), "set up" (not spin up), "problems" (not
  issues), "folder" (not directory), "select" (not click), "get" (not receive),
  "hackers" (not actors). Explain "breaking changes" and "legacy" on first use.
- Cut vague words: deliver, leverage, robust, streamline, utilise, ensure, enable,
  facilitate, initiate, key, impact, drive, in order to, going forward.

## Anti-slop essentials

Full rules, word list and before/after studies: `references/anti-slop.md`.

- Delete openings that announce the document ("In today's...", "Welcome to", "Let's dive
  in") and closings that wrap it up ("I hope this helps"). Start with a fact or an action.
- No "not X, but Y", "it's worth noting", "the key insight is", rhetorical-question
  headings, emoji headings, or bold-label colons on every bullet.
- Name real things: file, command, flag, value, version, error text. No "simply", "just",
  "easily", "seamlessly", "powerful", "robust", "comprehensive".
- Do not invent facts, numbers, benchmarks, defaults, quotes or features. State what is
  true and mark gaps for the user to fill.
- Show one concrete example instead of describing it. One idea per paragraph. Cut any
  sentence that changes nothing the reader does or knows.

## References

Read the files that match the task, not all of them.

| File | Read when |
| --- | --- |
| `references/compass-and-map.md` | Choosing or verifying the form; map, compass, full comparison tables, foundations |
| `references/tutorials.md` | Writing or revising a tutorial |
| `references/how-to-guides.md` | Writing or revising a how-to guide |
| `references/reference.md` | Writing or revising reference material or API docs |
| `references/explanation.md` | Writing or revising explanation or conceptual material |
| `references/workflow-and-quality.md` | Improving existing docs; functional and deep quality |
| `references/govuk-style.md` | Language rules, avoid lists, number, date and money formats, technical vocabulary |
| `references/anti-slop.md` | Every task: deslop pass, word list, before/after studies, craft notes |
| `references/examples.md` | Seeing the standards applied end to end: one how-to guide and one explanation, before and after |

## Final checklist

- One Diátaxis form per document and per passage; no teaching in reference or how-to, no
  instructions in explanation, no reference tables in a how-to.
- Title and structure match the form; links point to the other forms instead of mixing
  them.
- The form's own checklist passes (end of each form reference).
- Deslop pass done: no announcing opener or closer, no antithesis or significance
  claims, no vague adjectives or metaphor verbs, no invented facts, no emoji or
  question headings, no bold-label bullet walls. Every heading names its subject.
- Requirements use must, should or can; no block capitals.
- Every abbreviation is explained on first use unless well known or the audience is
  technical.
- Titles and headings are sentence case; titles 65 characters or less, no full stop, not
  questions; summaries 160 characters or less, ending with a full stop.
- Sentences are short; no semicolons, negative contractions, "eg", "etc" or "ie".
- Bullets follow the rules; steps are numbered and end with full stops.
- Dates, times, numbers, money and units follow the GOV.UK formats.
- Code, paths, commands, headers, status codes and placeholders use code styling.
- Every word from the avoid lists is replaced with the concrete alternative.
- Formatting for scanning done: paragraphs of 2 to 4 sentences with similar weight,
  bullets for three or more items, bold only on UI controls and a key term on first
  mention, italics only on a defined term, title or one short note, underline only on
  descriptive links.

## Attribution

Diátaxis by Daniele Procida (https://diataxis.fr/). GOV.UK style guidance from the
Government Digital Service, licensed under the Open Government Licence v3.0. Anti-slop
craft notes from the Lobsters thread "I want to write good documentation, how do I become
a better technical writer?" (https://lobste.rs/s/ptiq4n/). See `README.md` for details.
