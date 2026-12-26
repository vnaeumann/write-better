# write-better

A skill for writing and improving technical and project documentation. It combines:

- **Diátaxis** (primary): decides what kind of document you are writing and how to shape it.
  Four forms — tutorials, how-to guides, reference and explanation — plus the compass, map,
  workflow and quality model.
- **GOV.UK style guides** (secondary): decide the language. The A to Z style guide and the
  Technical A to Z style guide give rules for voice, plain English, punctuation, dates,
  numbers, money, links, titles and technical vocabulary.
- **Craft notes**: practical advice on audience, accuracy, drafting, editing and feedback
  from working technical writers.

Where Diátaxis and GOV.UK conflict on language, GOV.UK wins. For example, Diátaxis
tutorials use "we"; the skill writes "you" and keeps the collaborative tone.

## Contents

```
write-better/
├── SKILL.md                            # workflow, compass, summary rules, checklist
├── README.md
├── LICENSE
└── references/
    ├── compass-and-map.md              # map, compass, form distinctions, foundations
    ├── tutorials.md                    # learning-oriented form
    ├── how-to-guides.md                # goal-oriented form
    ├── reference.md                    # information-oriented form
    ├── explanation.md                  # understanding-oriented form
    ├── workflow-and-quality.md         # iterative workflow, functional vs deep quality
    ├── govuk-style.md                  # full GOV.UK language rules and avoid lists
    └── craft-and-practice.md           # audience, drafting, accuracy, feedback, reading
```

`SKILL.md` is the entry point. The agent loads only the reference files it needs for the
task.

## Installation

For OpenCode, copy or clone this folder into a skills directory:

```bash
# global: available in every project
git clone <your-repo-url> ~/.config/opencode/skills/write-better

# or per project
mkdir -p .opencode/skills
git clone <your-repo-url> .opencode/skills/write-better
```

The folder name must match the skill name in `SKILL.md` (`write-better`). The skill format
is the common `SKILL.md` layout, so other tools that load skills from a skills directory
(for example Claude Code under `.claude/skills/`) can use the same folder.

## Usage

Ask for the skill by name, or `@write-better` where your agent supports skill mentions:

```
@write-better write a how-to guide for rotating our API keys
@write-better review docs/architecture.md and fix what does not work
@write-better this tutorial mixes in too much explanation, clean it up
@write-better write the reference for the payments endpoint
@write-better turn these release notes into a proper explanation of the new sync engine
```

The agent can also load the skill automatically when a task matches its description (writing
or editing READMEs, ADRs, design docs, runbooks, tutorials, how-to guides, reference,
explanation, changelogs, contributing guides and similar).

## How it works

1. Identify the form with the compass: does the content direct action or describe what is?
   Does it serve development of a skill (study) or its application (work)?
2. Load the reference for that form and write or revise to its principles.
3. Apply the GOV.UK language rules.
4. Check against the form checklist and the final checklist in `SKILL.md`.
5. For existing docs, improve one small, complete step at a time.

## Sources and attribution

- Diátaxis by Daniele Procida: https://diataxis.fr/ (all substantive pages, including start
  here, applying Diátaxis, tutorials, how-to guides, reference, explanation, the compass,
  workflow, map, quality, tutorials vs how-to guides, reference vs explanation, theory and
  foundations). Licensed under CC BY-SA 4.0.
- GOV.UK A to Z style guide and Technical A to Z style guide:
  - https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/a-to-z-style-guide/
  - https://guidance.publishing.service.gov.uk/writing-to-gov-uk-standards/style-guides/technical-a-to-z/
  - Content adapted under the Open Government Licence v3.0.
- "I want to write good documentation, how do I become a better technical writer?",
  Lobsters, December 2026: https://lobste.rs/s/ptiq4n/i_want_write_good_documentation_how_do_i

The reference files are condensed summaries for agent use, not verbatim copies. Read the
original sources for the full text.

## License

The original text of this skill is released under CC BY-SA 4.0. Material adapted from
Diátaxis is © Daniele Procida, CC BY-SA 4.0. Material adapted from GOV.UK guidance is
© Crown copyright, Open Government Licence v3.0. See `LICENSE`.
