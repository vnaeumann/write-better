# Craft and practice: advice from working technical writers

Source: Lobsters discussion, "I want to write good documentation, how do I become a better
technical writer?" (December 2026)
https://lobste.rs/s/ptiq4n/i_want_write_good_documentation_how_do_i

Practical advice collected from the thread. Use it alongside Diátaxis (which decides the
form of a document) and the GOV.UK rules (which decide the language).

## Know the audience

- Write for the reader's gap: knowledge and skills they need to do the task, minus what
  they already know. Over-explaining and under-explaining are both easy mistakes.
- Imagine the reader as a student with the target audience's properties, and write in the
  voice of a teacher who could keep that student engaged.
- A technical guide should tell the reader when and why to reach for a tool, feature or
  API, not only what it does. Aim for a simplified mental model: "if I have X-shaped
  problem, I might reach for Y". Simple examples build that mental toolkit.
- The reader is probably tired and in a hurry. Write for someone facing an imminent real
  need, not for an examiner.

## Voice and clarity

- Read widely: fiction, non-fiction, and existing documentation. Note what you like and
  what trips you up. Dissect documentation you admire (examples named in the thread: the
  Rust Book, K&R, Stripe docs, OpenBSD manuals, Go standard library docs, Brian
  Kernighan's writing).
- Write in an engaging human voice once clarity and correctness are in place. Mechanical
  prose lets the reader's eyes slide off the page. Do not force jokes; do not sacrifice
  clarity to sound simpler.
- Aim for a concise mental model the reader can use to make predictions. Short sentences
  that carry the same meaning are better.
- Correctness is more important than style. Clear, non-idiomatic grammar is easier to
  translate and to read.

## Accuracy

- Never write from memory. Check facts, versions, names of vendors and authors, and exact
  terminology. Companies are singular ("X is", not "X are").
- Use the right term even when it is not the word you would use informally. Being right
  matters more than sounding casual or contemporary.
- Use jargon only when the audience shares it, and keep a glossary when the field has a
  lot of jargon.

## Drafting and editing

- Write without fear; edit without mercy. Get the draft down, then tighten it in a second
  pass instead of perfecting each sentence as you go.
- Read your writing aloud, or have text-to-speech read it. Awkward and unnatural phrasing
  becomes obvious, and what you instinctively want to say is often better than what you
  wrote.
- "Write drunk; edit sober" (attributed to many authors) is about separating generation
  from revision, not about literal drinking.
- Structure for busy readers when it helps: situation, complication, question, answer
  (Barbara Minto's SCQA). Anchor the reader on shared ground, then introduce the
  motivation for the question before answering it. Use it as a pattern, not a formula.

## Story and selection

- Documentation tells a story, even technical reference. Flawed docs often string together
  clumsily joined facts without a narrative.
- Choosing what to leave out is the most impactful decision. Know the purpose of the
  document and the audience's need before deciding what to include.
- Write the docs your future self would love to find. Prefer documenting *why* over *how*
  when writing code comments and design notes.
- If writing the docs reveals complexity in the product that has no reason to exist, that
  is a product problem, not a documentation problem. Fix the product.

## Getting feedback

- Documentation is like code: the reader's brain is the runtime, so you need real readers
  to find out whether it works. Watch readers use it, like a usability test (see *Don't
  Make Me Think*).
- Work with good copy editors, reviewers and translators when possible. They catch unclear
  explanations, assumptions and ordering problems, not just typos. Reviewing other
  people's drafts teaches you as much as being reviewed.
- Ask for feedback early and often, and do not take it personally.
- Write a lot: small pieces first, then larger ones. Post on forums or write a technical
  book to build the habit.
- Use a linter such as Vale to enforce house style consistently.

## Using Diátaxis and frameworks

- Frameworks help most after you are comfortable writing, and they are aids to thinking,
  not literal blueprints. Do not adopt a framework so rigidly that it forces bad results.
- Diátaxis is most valuable as a taxonomy: it fixes the goal and audience of each kind of
  documentation and keeps a document focused, which prevents scope creep. After choosing
  the goal, its detailed guidance is less critical than the quality of the writing itself.
- Treat Diátaxis as an internal checklist (do we have tutorial content, explanation,
  reference and guides for this area?) without forcing one page per form. Some teams found
  splitting every form onto separate pages annoying for readers. Sometimes the most
  natural place for a short explanation is inside the tutorial, where the reader is
  getting hands-on experience. Link out for depth, but be aware that many readers will not
  click links.
- Homepages and READMEs do not map neatly onto the four quadrants; that is a limit of the
  map, not a reason to force them into it.
- When code itself documents the public API and holds the examples, the external docs can
  focus on learning and goal-oriented material.

## Suggested further reading (named in the thread)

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
