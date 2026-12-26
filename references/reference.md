# Reference (information-oriented)

Source: https://diataxis.fr/reference/

Reference guides are technical descriptions of the machinery and how to operate it.
Reference material is information-oriented. It contains propositional or theoretical
knowledge that a user consults at work.

The only purpose of a reference guide is to describe, as succinctly as possible, and in an
orderly way. Tutorials and how-to guides are led by the user's needs; reference is led by
the product it describes. For software, reference describes the software itself: APIs,
classes, functions, options, limits, error messages.

Users need reference material for truth and certainty: a firm platform while they apply
their skill. Good technical reference gives users confidence to do their work.

## Reference as description

- Reference material describes the machinery. It should be austere. One consults it; one
  hardly reads it.
- There should be no doubt or ambiguity. It should be wholly authoritative.
- It is like a map: it tells you what you need to know about the territory without you
  having to check the territory yourself.
- Reference should not show how to perform tasks, but it can and often must describe how
  something works or the correct way to use it.
- Auto-generated reference can keep material faithfully accurate to the code, but
  auto-generated material alone is not enough documentation.

## Key principles

1. **Describe and only describe.** Neutral description is the key imperative: austere,
   uncompromising, neutral, objective, factual, structured according to the machinery
   itself. Description does not come naturally; writers drift into explaining, instructing,
   discussing and opining. Link to how-to guides, explanation and tutorials instead.
2. **Adopt standard patterns.** Consistency is what makes reference usable. Put the
   information where the reader expects it, in a familiar format. Do not use reference
   material to show off vocabulary or style.
3. **Respect the structure of the machinery.** The structure of the documentation should
   mirror the structure of the product. If a method belongs to a class in a module, show the
   same relationship. Do not force an unnatural structure; let the logical and conceptual
   arrangement of the code guide the documentation.
4. **Provide examples.** Examples illustrate without turning into explanation or
   instruction. An example of a command's use can show it and its context succinctly.

## Language of reference

State facts about the machinery and its behaviour:

> Django's default logging configuration inherits Python's defaults. It is available as
> `django.utils.log.DEFAULT_LOGGING` and defined in `django/utils/log.py`.

List commands, options, operations, features, flags, limitations and error messages:

> Subcommands are: a, b, c, d, e, f.

Give warnings where appropriate:

> You must use a. You must not apply b unless c. Never d.

## Food packet analogy

A food packet gives facts to help you decide what to do: ingredients, storage, weight,
"May contain traces of wheat". You do not want opinions, speculation, instructions or
interpretation mixed in with that information, and you do not expect recipes or marketing
claims there. You expect standard presentation so you can find what you need quickly and
rely on it. The same seriousness applies to all reference documentation.

## Checklist

- Document consists of description and lists/tables, not steps or opinions.
- Organised by the structure of the product or API, not by user tasks.
- Uses consistent, standard patterns across all reference pages.
- Examples illustrate; they do not teach or give instructions.
- Anything instructional or explanatory links out to the right form.
