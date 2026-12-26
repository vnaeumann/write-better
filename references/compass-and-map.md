# The Diátaxis map, compass and distinctions

Sources:
- https://diataxis.fr/ (home)
- https://diataxis.fr/start-here/
- https://diataxis.fr/application/
- https://diataxis.fr/map/
- https://diataxis.fr/compass/
- https://diataxis.fr/tutorials-how-to/
- https://diataxis.fr/reference-explanation/
- https://diataxis.fr/theory/
- https://diataxis.fr/foundations/

Diátaxis is a pragmatic, systematic approach to technical documentation. It identifies four
distinct user needs and four corresponding forms of documentation, placed in a systematic
relationship. It addresses documentation content (what to write), style (how to write it)
and architecture (how to organise it). It imposes no implementation constraints.

The four forms: **tutorials**, **how-to guides**, **reference** and **explanation**.

## Contents

- The map
- Blur and collapse
- The compass
- Tutorials vs how-to guides
- Reference vs explanation
- The journey around the map
- Foundations (why four forms)

## The map

Diátaxis describes a two-dimensional structure, not a list. Two axes cross:

- Vertical: the nature of skill. **Practical expression** (directs action, doing) vs
  **conceptual grasp** (describes what is, thinking).
- Horizontal: our relation to skill. **Development of skill** (study, becoming good) vs
  **application of skill** (work, being good).

The two axes cover the whole territory and define exactly four quadrants:

| | Directs action | Describes what is |
| --- | --- | --- |
| Serves development of skill | Tutorials | Explanation |
| Serves application of skill | How-to guides | Reference |

Form summaries (from the map and start-here pages):

| | Tutorials | How-to guides | Reference | Explanation |
| --- | --- | --- | --- | --- |
| What they do | introduce, educate, lead | guide | state, describe, inform | explain, clarify, discuss |
| Answer the question | "Can you teach me to...?" | "How do I...?" | "What is...?" | "Why...?" |
| Oriented to | learning | goals | information | understanding |
| Purpose | a learning experience | achieve a particular goal | describe the machinery | illuminate a topic |
| Form | a lesson | a series of steps | dry description | discursive explanation |
| Analogy | teaching a child to cook | a recipe in a cookbook | information on a food packet | an article on culinary social history |

Expectations and guidance: a clear structure tells the reader what a piece of content is
for, tells the author how it should be written, and shows where it belongs.

Why structure matters: without a generalised architecture, authors tend to structure
documentation around product features, which rarely works and produces inconsistency.

## Blur and collapse

There is a natural affinity between neighbouring forms and a tendency for boundaries to
blur:

- tutorials blur into how-to guides (both direct action)
- how-to guides blur into reference (both serve application of skill)
- reference blurs into explanation (both describe what is)
- explanation blurs into tutorials (both serve development of skill)

When boundaries blur, content and style leak into the wrong forms, and structure becomes
harder to maintain. In the worst case the forms collapse into each other and none of the
user needs is served. The most damaging and common conflation is tutorial vs how-to guide.

## The compass

The map shows the territory; the compass tells you where a piece of content belongs. Ask
two questions:

1. Does the content direct action (practical steps, doing) or describe what is
   (theoretical or propositional knowledge, thinking)?
2. Does it serve development of skill (study, acquisition) or application of skill (work)?

| If the content... | ...and serves the user's... | ...then it belongs in... |
| --- | --- | --- |
| directs action | development of skill | a tutorial |
| directs action | application of skill | a how-to guide |
| describes what is | application of skill | reference |
| describes what is | development of skill | explanation |

Use the compass flexibly. Ask it about a whole document, a section, a paragraph or a
sentence. It works both when creating documentation (clarifying intent) and when reviewing
existing documentation (exposing problems).

## Tutorials vs how-to guides

The distinction is often missed. Both are practical guides with ordered steps, both assume
the reader has the machinery at hand, and both promise success if the steps are followed.
But they serve different needs:

- **Tutorial**: the user is at study. Its obligation is to provide a successful learning
  experience. It is learning-oriented.
- **How-to guide**: the user is at work. Its obligation is to help the user accomplish a
  task. It is task-oriented.

Example: a medical student practising suturing on skin pads under a tutor is a tutorial.
A clinical manual listing the steps and checks for an appendectomy is a how-to guide.

| | Tutorial | How-to guide |
| --- | --- | --- |
| Purpose | help the pupil acquire basic competence | help the already-competent user perform a task correctly |
| Focus | a learning experience; what the learner does | directs the user's work |
| Path | carefully managed path to a conclusion | aims for the result; the real-world path cannot be managed |
| Familiarity | familiarises the learner with tools, language, processes | assumes familiarity with them |
| Setting | contrived, safe learning environment | the real world |
| The unexpected | eliminates it | prepares for it and alerts the user |
| Choices | single line, no choices or alternatives | typically forks and branches ("if this, then that") |
| Safety | must be safe; always possible to start again | cannot promise safety; sometimes one chance |
| Responsibility | lies with the teacher | lies with the user |
| Questions | learner may not know what to ask | user is assumed to ask the right questions |
| Basics | explicit about basic things (where, how, how long) | relies on implicit and bodily knowledge |
| Scope | concrete and particular; teaches general skills and principles | general; user completes a particular task |

Basic vs advanced is not the distinction. A tutorial can be advanced (a course on
difficult neonatal intubations for experienced anaesthetists) and a how-to guide can be
basic (a routine paperwork procedure). The difference is the need served: study or work.

## Reference vs explanation

Both belong to the "describes what is" half: theoretical and propositional knowledge, not
steps. They differ by study vs work:

- **Reference**: what a user consults to apply knowledge and skill while working.
- **Explanation**: what a user turns to in order to develop knowledge and skill (study).

Rules of thumb (useful but not reliable enough on their own):

- If it is boring and unmemorable, it is probably reference.
- Lists of things (classes, methods, attributes) and tables of information are usually
  reference.
- If you can imagine reading it in the bath, it is probably explanation.
- The answer to "Can you tell me more about <topic>?" is usually explanation.

The real test: would someone turn to this while getting something done (reference), or
after stepping away from work to think about it (explanation)?

Beware reference drifting into explanation. Examples are fine in reference, but they tend
to grow into explanation (why, what if, how it came to be). Explanatory material sprinkled
into reference interrupts the reference and stops the explanation from developing properly.

## The journey around the map

A user's cycle of interaction with a product moves through the forms, though not in a fixed
order and often entering anywhere through search:

1. Learning-oriented: learning a skill by doing it.
2. Goal-oriented: putting the skill to work.
3. Information-oriented: consulting reference for facts not in the head.
4. Explanation-oriented: away from work, reflecting to understand the whole.

Then the cycle begins again for a new skill or a deeper level.

## Foundations (why four forms)

You do not need this theory to use Diátaxis. The reasoning: skill contains **practical
expression** and **conceptual grasp**; a practitioner stands in a relation of
**development** or **application** of skill. The two axes define the territory completely,
which is why there are exactly four quadrants rather than three or five. Words like
action/theory, doing/thinking, study/work, becoming good/being good are clusters of meaning
around the same distinctions. Use whichever words fit the case; exact rigid terminology
matters less than the distinctions.

## Applying Diátaxis

- It is pragmatic. Do not wait to understand it before applying it; understanding comes
  from applying it and reflecting on the work.
- Start with the four kinds, then use the compass and workflow. Refer back to the detailed
  pages when a real question comes up.
- You can use any part of it that helps and ignore the rest.
