# Tutorials (learning-oriented)

Source: https://diataxis.fr/tutorials/

A tutorial is an **experience** that takes place under the guidance of a tutor. It is always
learning-oriented. A tutorial is a practical activity in which the learner learns by doing
something meaningful towards an achievable goal. It serves the development of skills and
knowledge (study), not the completion of a task. A tutorial is a lesson.

The learner learns by doing. What they do is not necessarily what they learn: through doing,
they acquire facts, understanding, familiarity, the names of things, how the tools and
workflows behave. A good tutorial gives the learner confidence that they can succeed with
this skill or product.

## Obligations of the teacher

A lesson is a contract in which nearly all the responsibility falls on the teacher:

- what the learner is to learn
- what the learner will do in order to learn it
- the learner's success

The learner's only responsibility is to be attentive and follow the directions as closely as
they can. The exercise must be:

- meaningful: the learner gets a sense of achievement
- successful: the learner can complete it
- logical: the path makes sense
- usefully complete: the learner encounters all the actions, concepts and tools they need

Tutorials are hard to write and maintain. A change to the product can cascade through the
whole learning journey. Distinguish what is to be learned from what is to be done.

## Anti-pedagogical temptations

Avoid:

- abstraction and generalisation
- explanation
- choices
- information

Do not try to teach by telling. Provide an experience that lets the learner learn.

## Key principles

1. **Show the learner where they will be going.** Say what they will accomplish, not "you
   will learn...". Example: "In this tutorial we will create and deploy a scalable web
   application. Along the way we will encounter containerisation tools and services."
2. **Deliver visible results early and often.** Every step produces a comprehensible result,
   however small, so the learner connects cause and effect.
3. **Maintain a narrative of the expected.** Show example output or the exact expected
   output. Flag likely signs of going wrong ("If the output does not show ..., you probably
   forgot to ..."). Warn about surprising results ("The command will probably return several
   hundred lines of logs").
4. **Point out what the learner should notice.** Prompt reflection in passing ("notice how
   the prompt changes").
5. **Target the feeling of doing.** Tie purpose, action and result together so the activity
   becomes a pleasure.
6. **Encourage and permit repetition.** Let the learner repeat a step and get the same
   result. Repetition establishes the feeling of doing.
7. **Ruthlessly minimise explanation.** It distracts from doing. A line such as "We use
   HTTPS because it is more secure" is enough; link to an explanation for later.
8. **Focus on the concrete.** This problem, this action, this result. General patterns
   emerge from concrete examples.
9. **Ignore options and alternatives.** Guide one path to a successful conclusion and leave
   diversions for another time.
10. **Aspire to perfect reliability.** The tutorial must work for every user, every time. A
    learner who follows directions and does not get the expected result loses confidence.
    You cannot rescue them, so test the tutorial by observing real users.

## Language of tutorials

- "We ..." (the first-person plural affirms the tutor-learner relationship; where the house
  style addresses the reader as "you", use "you" and keep the collaborative tone).
- "In this tutorial, we will ..." (describe what the learner will accomplish).
- "First, do x. Now, do y. Now that you have done y, do z." (no ambiguity).
- "We must always do x before we do y because ... (see Explanation for more details)."
- "The output should look something like ..."
- "Notice that ... Remember that ... Let us check ..."
- "You have built a ..." (describe what the learner has accomplished).

## Checklist

- The title and opening say what the learner will accomplish, not "you will learn".
- A single safe path with no choices, alternatives or digressions.
- Every step produces a visible result; expected output is shown; likely mistakes are
  flagged.
- Explanation is one line plus a link at most.
- Steps can be repeated, and the tutorial has been tested on a real learner.
- The differences from a how-to guide are in `compass-and-map.md`.
