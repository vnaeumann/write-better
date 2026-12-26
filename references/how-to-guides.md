# How-to guides (goal-oriented)

Source: https://diataxis.fr/how-to-guides/

How-to guides are directions that guide the reader through a problem or towards a result.
They are goal-oriented. A how-to guide helps the user get something done correctly and
safely, guiding their action. It is concerned with work: navigating a real-world problem
field from one side to the other.

Examples: "How to calibrate the radar array", "How to use fixtures in pytest", "How to
configure reconnection back-off policies". "How to build a web application" is not a
how-to guide: it is too open-ended. A good list of how-to guides also shows what the
product can do and is often the most-read part of the documentation.

## Write from the user's perspective, not the machinery's

A how-to guide represents something a person needs to get done. It is defined by the user's
need, not by the operations a tool can perform. It shows what a human must do, with the
tools at hand, to get the result they need.

Weak: "To shut off the flow of water, turn the tap clockwise." "To deploy the desired
database configuration, select the appropriate options and press **Deploy**."

What the user needs to know is how much water to run for a given purpose, or which
database configuration options fit a particular real-world need. Tools appear in a how-to
guide as the means to the user's end. A guide may cut across several tools or parts of a
system because the human project defines what it covers.

## What how-to guides are not

- Not tutorials. They are often confused; the user needs are different (work, not study).
- Not merely procedural. Real problems do not always have a linear solution. A guide may
  need to fork, overlap, and rely on the user's judgement.

## Key principles

1. **Focus on the goal.** A how-to guide is focused on tasks or problems, assumes the user
   knows what they want to achieve, contains action and only action, with no digression,
   explanation or teaching. Link to explanation or reference instead.
2. **Address real-world complexity.** A guide that only works in exactly one narrow case is
   rarely valuable. Keep it open to the range of real cases so the user can adapt it.
3. **Omit the unnecessary.** Practical usability is more helpful than completeness. A
   how-to guide does not need to be end-to-end; start and end at a meaningful place and let
   the reader join it to their own work.
4. **Provide a set of instructions.** Describe an executable solution to a real problem, in
   the form of a contract: if this is your situation, these steps will get you through it.
   Actions include thinking and judgement as well as physical steps.
5. **Describe a logical sequence.** Order matters. If two operations can be done in either
   order, put first the one that sets up the user's environment or thinking.
6. **Seek flow.** Ground the sequence in the user's activities and thinking. Avoid asking
   the user to switch contexts or hold unresolved thoughts for long. Pace and rhythm matter.
7. **Name the guide exactly.** Good: "How to integrate application performance monitoring".
   Bad: "Integrating application performance monitoring" (is it about how, or whether?).
   Very bad: "Application performance monitoring" (how, what, or whether?). Search engines
   also benefit from clear titles.

## Language of how-to guides

- "This guide shows you how to ..." (state the problem or task).
- "If you want x, do y. To achieve w, do z." (conditional imperatives.)
- "Refer to the x reference guide for a full list of options." (do not include every option.)

## Recipe analogy

A recipe is a model how-to guide. It states what will be achieved and addresses a specific
question ("How do I make ...?" or "What can I make with ...?"). It is not responsible for
teaching. A competent cook can follow a recipe to make something correctly. It requires
basic competence, so it is not a substitute for a cooking lesson. Someone trying to make a
dish does not want the history of the dish in the middle of the recipe. A good recipe
excludes teaching and discussion and focuses only on how.

## Checklist

- Title says "How to ..." or otherwise names the task.
- Written from the user's need, not the tool's feature list.
- No explanation, no teaching, no full reference tables; links instead.
- Ordered steps that account for real-world branches and judgement.
- Starts and ends at meaningful points without padding for completeness.
