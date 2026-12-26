# Write like a person: anti-slop rules and craft

Source: Lobsters discussion, "I want to write good documentation, how do I become a better
technical writer?" (December 2026)
https://lobste.rs/s/ptiq4n/i_want_write_good_documentation_how_do_i

The GOV.UK rules in `govuk-style.md` make prose correct. These rules make it read like a
competent person wrote it, not like an AI assistant. Run the deslop pass at the end of
every writing or editing task.

## Contents

- The deslop pass
- Structural tells
- Sentence tells
- Word list
- Formatting tells
- Content tells
- Formatting for scanning
- Before and after studies
- The positive standard
- Audience and accuracy
- Drafting, editing and feedback
- Using frameworks without forcing them
- Further reading

## The deslop pass

Read the draft from the top and fix, in this order:

1. Delete openings that announce the document and closings that wrap it up. The first
   sentence must state a fact, a requirement or an action.
2. Check every heading: it names the subject in plain words. No questions, emoji, or
   "Why this matters", "The bottom line", "Dive deep", "Best practices".
3. Search for the word list below. Replace or delete each hit.
4. Rewrite "not X, but Y" constructions and significance claims as direct statements.
5. Replace vague instructions with the file, command, flag, value or version.
6. Check for inventing: facts, numbers, benchmarks, defaults, user counts, quotes, features.
   Delete or mark as a placeholder for the user to fill.
7. Read the first sentence of every paragraph. If it only announces what comes next, delete
   it or merge it into the sentence that follows.
8. Read it aloud or through text-to-speech. Anything awkward to say gets rewritten.

## Structural tells

- Opening filler: "In today's fast-paced world", "In the ever-evolving landscape of",
  "Welcome to the documentation for", "Whether you're a beginner or an expert". Delete.
- Announcing: "In this section, we'll explore", "Let's dive in", "This guide will walk you
  through", "Here's everything you need to know". State the thing instead.
- Closing filler: "In conclusion", "To sum up", "I hope this helps", "Happy coding",
  "With these tools in hand, you're ready to". Delete.
- Symmetric scaffolding: every section in threes, every list the same length, every
  paragraph built as topic sentence plus two examples plus summary. Let the content
  decide the shape; vary paragraph and list length.
- Vague or cute headings: "Why This Matters", "The Magic Behind X", "Unlocking Y",
  "Diving Deep", "The Bottom Line", "A Word on", "Everything You Need to Know", "Best
  Practices" when the section is rules. Name the subject: "Retry behaviour", "Token
  expiry", "Set up the test database".
- Rhetorical questions used as headings or paragraph openers: "Ever wondered why...?",
  "Why does this matter?", "What does this mean for you?". Answer directly.
- FAQ sections padding obvious questions, and "TL;DR" blocks that repeat the document.
- Callouts with emoji or labels such as "💡 Pro Tip", "⚠️ Important", "🚀 Quick Start".
  Use plain headings and GOV.UK callouts only when the content needs one.

## Sentence tells

- Antithesis: "It's not just X, it's Y", "This isn't about X. It's about Y", "Not merely
  X, but Y". State Y directly.
- Significance declarations: "This is the key insight", "What makes this powerful is",
  "The real beauty is", "This changes everything", "It's worth noting that", "It's
  important to remember". Delete the frame and keep the fact, if it is one.
- Hedging: "It's important to note", "keep in mind", "generally speaking", "in most
  cases", "may potentially", "it depends" without saying on what. Say the condition.
- Marketing adjectives: powerful, robust, seamless, intuitive, comprehensive, cutting-edge,
  modern, effortless, streamlined, flexible, scalable, rich, world-class, best-in-class,
  next-generation, blazing fast, game-changing, revolutionary. Replace with the measurable
  fact or delete.
- Softening adverbs before instructions: "simply", "just", "easily", "obviously", "of
  course", "trivially", "quickly". Delete. GOV.UK also bans easy, simple and quick.
- Metaphor verbs: drive, unlock, harness, supercharge, revolutionise, transform, elevate,
  delve into, navigate, embark on, dive into, explore (when it means "explain"). Use the
  literal verb: run, set, add, remove, read, measure, explain.
- Triads: "fast, reliable and secure" without evidence. Give the number or cut the list.
- Passive voice hiding who acts: "the configuration should be updated". Say "run `cmd` to
  update `config.yaml`".

## Word list

| Avoid | Use instead |
| --- | --- |
| leverage, utilise | use |
| ensure | make sure |
| enable | let, or turn on |
| facilitate | run, provide, or say what you do |
| deliver | make, create, provide |
| initiate | start, begin |
| robust, comprehensive | name what it covers, or delete |
| seamless, effortless | describe what the reader does not have to do, or delete |
| streamline | simplify, remove steps |
| empower | allow, give permission |
| drive | cause, lead to, encourage |
| impact (verb) | affect, have an effect on |
| key (adjective) | important, or delete |
| in order to | to |
| going forward | from now on, in future |
| at scale | say the number: "10,000 requests a second" |
| best practices | the actual rule, or who recommends it and why |
| it depends | the condition it depends on |
| various, several, appropriate | the specific list, count or value |
| etc, and so on (in a list) | finish the list or say "for example" |
| note that, remember that | delete; state the fact |

The full GOV.UK avoid list is in `govuk-style.md`.

## Formatting tells

- Emoji in headings, labels or bullets. Remove them.
- Title Case Or ALL CAPS in headings. Use sentence case.
- Bold-label bullets on every line ("**Clarity:** ...", "**Speed:** ..."). Write the
  sentence. See "Formatting for scanning" for where bold belongs.
- A bold callout or horizontal rule between every section. Use headings and paragraphs.
- "Note:", "Tip:", "Pro tip", "Remember:" stacked on ordinary sentences. Only use a
  callout when a warning prevents data loss or harm.
- Numbered steps for things that are not sequential; bullets for a single item. Use one
  bullet minimum, but choose the list type that matches the content.
- Decorative badges, version banners and "Last updated" lines that go stale. Keep only
  badges that show real, current status.
- A table when two sentences would be clearer, or two sentences when a table would.

## Content tells

- Invented facts: default values, limits, version numbers, benchmarks, error messages,
  supported platforms, customer counts, quotes or features. Never invent them. Read the
  code or config, or ask, or mark the gap `[confirm: ...]` for the user.
- Generic advice that fits any project: "write clean code", "handle errors gracefully",
  "follow security best practices". Drop it or replace it with the rule for this project.
- Explaining basics the audience already knows: expanding API, HTTP, CSS or SQL for
  developers. Use the audience's vocabulary and explain only what is new to them.
- Restating the title in the first sentence, or repeating the same instruction in three
  places. State it once, link to it after that.
- Overpromising scope: "This covers everything you need", "the complete guide". Say what
  the document covers and what it leaves out.

## Formatting for scanning

GOV.UK keeps formatting plain: bold for interface controls, no italics. This house style
extends it in a few places so long pages stay easy to scan. Use formatting to help the
reader find things, not to decorate.

### Paragraphs

- One idea per paragraph, usually 2 to 4 sentences and about 40 to 80 words.
- Give paragraphs in a section similar weight. Do not put a two-line paragraph next to a
  ten-line wall of text.
- Keep the flow of sentences steady. Mix short and medium sentences, but do not swing
  from a three-word fragment to a 30-word chain in one paragraph.
- Start every paragraph with its point. The first sentence must carry information.
- Break the paragraph as soon as it becomes a list of three or more things. Use bullets
  after a lead-in line.
- Leave a blank line between paragraphs. No bold or italic blocks of text.

### Bold

Use bold in three places only:

- interface controls in instructions: "Select **Save**", "Enter the key in **Settings**"
- the first mention of a key term the reader must remember, once per page (overview and
  reference pages only)
- the header row of a table, when the table has no styling of its own

Never bold whole sentences, emphasis, every bullet lead-in, or headings.

### Italics

Use italics in three places only:

- a term being defined on first use: "a saved *session*"
- titles of books, papers and reports: *On Writing Well*
- one short note or caveat on its own line, at most once per page

Never italicise code, commands, file paths, UI labels or passages longer than one
sentence.

### Underline

- Underline links only. Link text describes the destination: "the [MIT
  licence](https://github.com/fitri-hy/MWA-Electron/blob/main/LICENSE)".
- Never underline for emphasis. Where links do not render, give the URL or say where the
  link goes.

### Lists, headings and tables

- Bullets for three or more parallel items. Numbered steps for a sequence.
- Make bullets parallel: each starts with the same kind of phrase and covers one item.
- Headings every 3 to 5 paragraphs on a long page. Sentence case, no full stop.
- A table when comparing two or more items across two or more attributes. Otherwise use
  prose or bullets.

## Before and after studies

### 1. Opening filler

Before: "In today's fast-paced software landscape, managing environment variables securely
is more important than ever. In this guide, we'll explore how to configure secrets for
your service."

After: "Store API keys in environment variables instead of committing them to the
repository. This guide sets up secrets for the `payments` service."

### 2. Antithesis and significance

Before: "This isn't just a caching layer. It's the key insight that unlocks performance."

After: "The cache serves repeated requests in 30ms instead of 400ms."

### 3. Marketing adjectives and bold-label bullets

Before:

- **Fast:** Our robust, blazing-fast engine delivers seamless results.
- **Flexible:** Powerful configuration options adapt to any workflow.

After:

- Processes 10,000 rows in 2 seconds on a 2-core container.
- Set the batch size in `config.yaml`. The default is `500`.

### 4. Vague instruction

Before: "Simply configure the appropriate settings and you're good to go!"

After: "Set `retry.attempts` to `3` in `config.yaml`, then restart the worker."

### 5. Emoji heading and "let's dive in"

Before:

## 🚀 Quick Start

Let's dive in! First, we'll install the CLI.

After:

## Install the CLI

Run `npm install -g write-better`.

### 6. Rhetorical question heading

Before: "### Why does this matter?"

After: "### Why the queue drops duplicate jobs" (or delete the section if the answer is
in the previous paragraph).

### 7. Invented claim

Before: "Loved by thousands of teams, 10 times faster than the alternatives."

After: delete. If the project has a measured result, give the number and the conditions:
"Benchmarked on the 2026-11-02 release: 1.8 seconds to index 100,000 files."

### 8. Hedged fact

Before: "It's worth noting that it's important to keep in mind that tokens expire after
one hour."

After: "Tokens expire after one hour."

## The positive standard

- Lead with the fact or action. The first sentence must tell the reader something or ask
  them to do something.
- Name real things: files, commands, flags, values, versions, error messages.
- One idea per paragraph. Vary paragraph and sentence length.
- Show one concrete example instead of three sentences describing the example.
- Cut any sentence that changes nothing the reader does or knows.
- Prefer the plain word. Keep the audience's jargon and define it once.
- Give the number and the condition. Drop "various", "several", "appropriate".
- Write for a tired, hurried reader facing an immediate need.
- State what is unknown instead of guessing. Mark gaps for the user to fill.
- After drafting, check whether the first paragraph only announces the document. If it
  does, delete it.

## Audience and accuracy

- Write for the reader's gap: the knowledge and skills they need for the task, minus what
  they already have. Over-explaining and under-explaining are both easy mistakes.
- A guide should tell the reader when and why to reach for a tool, feature or API, not
  only what it does. Aim for a mental model the reader can use: "if I have X problem, I
  might reach for Y".
- Never write from memory. Check facts, versions, vendor and author names, defaults and
  exact error text. Companies are singular ("X is", not "X are").
- Use the right term even when it is not the word you would use informally. Being right
  matters more than sounding casual.
- Use jargon only when the audience shares it, and keep a glossary when the field has a
  lot of it.

## Drafting, editing and feedback

- Write without fear; edit without mercy. Get the draft down, then tighten it in a second
  pass.
- Read your writing aloud, or have text-to-speech read it. Awkward phrasing becomes
  obvious, and what you instinctively want to say is often better than what you wrote.
- Structure for busy readers when it helps: situation, complication, question, answer
  (Barbara Minto's SCQA). Use it as a pattern, not a formula.
- Documentation tells a story, even reference material. Flawed docs string together facts
  without a narrative.
- Choosing what to leave out matters most. Know the purpose and the audience first.
- Write the docs your future self would love to find. In code comments and design notes,
  explain why over how.
- If writing the docs reveals complexity in the product that has no reason to exist, that
  is a product problem. Fix the product.
- The reader's brain is the runtime. Watch real readers use the docs, like a usability
  test.
- Work with good copy editors, reviewers and translators when you can. They catch unclear
  explanations, wrong assumptions and bad ordering, not only typos. Reviewing other
  people's drafts teaches as much as being reviewed.
- Use a linter such as Vale to enforce the house style on every change.
- Read widely and dissect documentation you admire: the Rust Book, K&R, Stripe docs,
  OpenBSD manuals, Go standard library docs, Brian Kernighan's writing.

## Using frameworks without forcing them

- References are a library, not a template to ship as-is. Read the one or two that match
  the task, then adapt them to this document.
- Diátaxis is most useful as a taxonomy: it fixes the goal and audience of each kind of
  documentation and keeps a document focused. After choosing the goal, the quality of
  the writing matters more than the framework's finer points.
- Treat Diátaxis as an internal checklist (does this area have tutorial content,
  explanation, reference and guides?) without forcing one page per form. Some teams
  found splitting every form onto separate pages made readers jump back and forth.
  Sometimes the best place for a short explanation is inside the tutorial, where the
  reader is getting hands-on experience. Many readers do not follow links.
- Homepages and READMEs do not map neatly onto the four quadrants. That is a limit of
  the map, not a reason to force them into it.
- When code holds the API reference and the examples, the external docs can concentrate
  on learning and goal-oriented content.

## Further reading

Named in the Lobsters thread:

- *On Writing Well*, William Zinsser
- *Style: The Basics of Clarity and Grace*, Joseph Williams and Gregory Colomb
- *Learning Technical Writing Using the Engineering Method*, Norman Ramsey
- *Technical Writing One*, Google (developers.google.com/tech-writing)
- *Docs for Developers*
- *Every Page Is Page One*, Mark Baker
- *Write Useful Books*, Rob Fitzpatrick
- *Refactoring English*, Michael Lynch
- *Don't Make Me Think*, Steve Krug
- *The Sense of Style*, Steven Pinker
- "How to Write a Great Research Paper", Simon Peyton Jones
