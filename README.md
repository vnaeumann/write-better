# write-better

A skill for writing and improving technical and project documentation. It combines:

- **Diátaxis** (primary): decides what kind of document you are writing and how to shape it.
  Four forms — tutorials, how-to guides, reference and explanation — plus the compass, map,
  workflow and quality model.
- **GOV.UK style guides** (secondary): decide the language. The A to Z style guide and the
  Technical A to Z style guide give rules for voice, plain English, punctuation, dates,
  numbers, money, links, titles and technical vocabulary.
- **Anti-slop pass**: removes AI-sounding prose with a word list, before/after studies
  and an 8-step deslop pass, plus craft notes on audience, accuracy, drafting and
  feedback from working technical writers.

Where Diátaxis and GOV.UK conflict on language, GOV.UK wins. For example, Diátaxis
tutorials use "we"; the skill writes "you" and keeps the collaborative tone.

## Before and after

Two paragraphs from the README of [fitri-hy/MWA-Electron](https://github.com/fitri-hy/MWA-Electron) (MIT), rewritten:

![Before: two paragraphs from the MWA-Electron README with profession emoji and filler. After: the same opening rewritten in short paragraphs, a bullet list, bold, italics and underlined links](assets/before-after.png)

The worked examples, with what changed, are in [`references/examples.md`](references/examples.md).

## Contents

```
write-better/
├── SKILL.md                            # workflow, compass, summary rules, checklist
├── README.md
├── LICENSE
├── THIRD-PARTY-NOTICES.md
├── assets/
│   └── before-after.png                # README image: one 2-paragraph rewrite
└── references/
    ├── compass-and-map.md              # map, compass, form distinctions, foundations
    ├── tutorials.md                    # learning-oriented form
    ├── how-to-guides.md                # goal-oriented form
    ├── reference.md                    # information-oriented form
    ├── explanation.md                  # understanding-oriented form
    ├── workflow-and-quality.md         # iterative workflow, functional vs deep quality
    ├── govuk-style.md                  # full GOV.UK language rules and avoid lists
    ├── anti-slop.md                    # deslop pass, word list, before/after studies, craft
    └── examples.md                     # 2 worked examples: how-to guide and explanation
```

`SKILL.md` is the entry point. The agent loads only the reference files it needs for the
task.

## Install in your harness

The skill uses the open `SKILL.md` format (Agent Skills). The file layout is the same
everywhere; only the directory changes.

The paths below were checked against each harness's documentation in December 2026.
Harnesses change their discovery rules often. If a path does not work, check your
harness's current docs or use the generic fallback below.

### Option 1: the shared `.agents/skills` directory

`~/.agents/skills/` (global) and `.agents/skills/` (project) are read by most current
harnesses: OpenAI Codex, Cursor, Gemini CLI, Windsurf, OpenCode, GitHub Copilot, Amp, Zed,
Kiro CLI, Google Antigravity, Goose and Kilo Code. Install once here and these harnesses
all find it.

Windows PowerShell:

```powershell
# Global: every project on this machine
git clone https://github.com/vnaeumann/write-better.git "$HOME\.agents\skills\write-better"

# Or project-local: shared with the repo
New-Item -ItemType Directory -Force -Path ".agents\skills" | Out-Null
git clone https://github.com/vnaeumann/write-better.git ".agents\skills\write-better"
```

macOS and Linux:

```bash
git clone https://github.com/vnaeumann/write-better.git ~/.agents/skills/write-better
# or project-local
git clone https://github.com/vnaeumann/write-better.git .agents/skills/write-better
```

Claude Code and Cline do not read `.agents/skills` by default for their own skill
entries. Use Option 2 for them.

### Option 2: one checkout, symlinked into each harness

Keep one checkout of the repo (for example `C:\Users\you\projects\write-better`) and link
it into each harness's global skills directory. Every edit or `git pull` applies to all
harnesses at once. Symlinked skill folders are supported by Claude Code, Codex and
OpenCode; the other harnesses read the link target as an ordinary folder.

Windows PowerShell:

```powershell
$repo = "$HOME\projects\write-better"
git clone https://github.com/vnaeumann/write-better.git $repo

$links = @(
  "$HOME\.config\opencode\skills\write-better",   # OpenCode
  "$HOME\.claude\skills\write-better",             # Claude Code
  "$HOME\.agents\skills\write-better",             # Codex, Cursor, Gemini CLI, Windsurf, Copilot, Amp, Zed, Kiro CLI, Antigravity, Goose, Kilo Code
  "$HOME\.cline\skills\write-better",              # Cline
  "$HOME\.cursor\skills\write-better",             # Cursor (optional, .agents is enough)
  "$HOME\.codeium\windsurf\skills\write-better",   # Windsurf (optional, .agents is enough)
  "$HOME\.copilot\skills\write-better",            # GitHub Copilot (optional, .agents is enough)
  "$HOME\.kiro\skills\write-better",               # Kiro (optional, .agents is enough for the CLI)
  "$HOME\.kilo\skills\write-better"                # Kilo Code (optional, .agents is enough)
)

foreach ($link in $links) {
  New-Item -ItemType Directory -Force -Path (Split-Path $link) | Out-Null
  if (-not (Test-Path $link)) {
    New-Item -ItemType SymbolicLink -Path $link -Target $repo | Out-Null
  }
}
```

Creating a symbolic link on Windows needs Developer Mode or an elevated shell. If that is
not available, `git clone` the repo directly into the harness directory instead.

macOS and Linux:

```bash
repo="$HOME/projects/write-better"
git clone https://github.com/vnaeumann/write-better.git "$repo"
mkdir -p ~/.config/opencode/skills ~/.claude/skills ~/.agents/skills ~/.cline/skills
ln -sfn "$repo" ~/.config/opencode/skills/write-better
ln -sfn "$repo" ~/.claude/skills/write-better
ln -sfn "$repo" ~/.agents/skills/write-better
ln -sfn "$repo" ~/.cline/skills/write-better
```

### Where each harness looks and how to call the skill

| Harness | Personal or global path | Project path | Invoke |
| --- | --- | --- | --- |
| OpenCode | `~/.config/opencode/skills/write-better/` | `.opencode/skills/write-better/` | `@write-better` in a prompt, or automatic |
| Claude Code | `~/.claude/skills/write-better/` | `.claude/skills/write-better/` | `/write-better`, or automatic |
| OpenAI Codex | `~/.agents/skills/write-better/` | `.agents/skills/write-better/` | `$write-better`, or pick from `/skills` |
| Cursor | `~/.cursor/skills/write-better/` or `~/.agents/skills/write-better/` | `.cursor/skills/write-better/` or `.agents/skills/write-better/` | `/` in agent chat, or automatic |
| Windsurf | `~/.codeium/windsurf/skills/write-better/` or `~/.agents/skills/write-better/` | `.windsurf/skills/write-better/` or `.agents/skills/write-better/` | `/write-better`, `@mention`, or automatic |
| Gemini CLI | `~/.gemini/skills/write-better/` or `~/.agents/skills/write-better/` | `.gemini/skills/write-better/` or `.agents/skills/write-better/` | automatic, check `/skills list` |
| GitHub Copilot | `~/.copilot/skills/write-better/` or `~/.agents/skills/write-better/` | `.github/skills/write-better/`, `.claude/skills/write-better/` or `.agents/skills/write-better/` | automatic in agent mode |
| Cline | `~/.cline/skills/write-better/` | `.cline/skills/write-better/` (also `.clinerules/skills/`, `.claude/skills/`) | `/write-better`, or automatic |
| Amp | `~/.config/agents/skills/write-better/` or `~/.agents/skills/write-better/` | `.agents/skills/write-better/` | automatic, or `amp skill add <repo>` |
| Zed | `~/.agents/skills/write-better/` | `.agents/skills/write-better/` | `/write-better`, or automatic |
| Kiro | `~/.kiro/skills/write-better/` | `.kiro/skills/write-better/` | `/write-better`, or automatic |
| Kilo Code | `~/.kilo/skills/write-better/` | `.kilo/skills/write-better/` | automatic |
| Google Antigravity | `~/.gemini/config/skills/write-better/` | `.agents/skills/write-better/` | `/` or automatic |
| Goose | `~/.agents/skills/write-better/` (also `~/.config/agents/skills/`, `~/.claude/skills/`) | `.goose/skills/write-better/` or `.claude/skills/write-better/` | automatic |

Path notes:

- **OpenCode** also reads `~/.claude/skills`, `~/.agents/skills`, `.claude/skills` and
  `.agents/skills`. Add custom skill sources with the `skills` array in `opencode.json` or
  `opencode.jsonc`.
- **Claude Code** supports symlinked skill folders. Plugin distribution is also possible
  by adding a `.claude-plugin/plugin.json` to the skill folder.
- **OpenAI Codex** reads `.agents/skills` from the working directory up to the repo root,
  plus `~/.agents/skills` and the admin path `/etc/codex/skills`. Older guides mention
  `~/.codex/skills`; current docs use `.agents/skills`.
- **Cursor** also reads `.claude/skills` and `.codex/skills` for compatibility.
- **Windsurf** discovers `.agents/skills` and `~/.agents/skills` as well as its own
  directories.
- **Gemini CLI** discovers `SKILL.md` at the root of the skills directory or exactly one
  folder deep. You can also run `gemini skills install <repo-url> --consent`.
- **GitHub Copilot** reads `.github/skills`, `.claude/skills` and `.agents/skills` in the
  repo, and `~/.copilot/skills` or `~/.agents/skills` personally.
- **Cline** gives global skills precedence over project skills with the same name.
- **Amp** accepts `amp skill add <github-repo-or-path>` (add `--global` for all projects)
  and `amp skills list`.
- **Zed** discovers skills only as direct children of the skills directory, not in nested
  group folders.
- **Kiro** IDE reads `.kiro/skills` and `~/.kiro/skills`; Kiro CLI 3.7.1 and later also
  read `.agents/skills` and `~/.agents/skills`.
- **Google Antigravity** uses `.agents/skills` in projects and `~/.gemini/config/skills`
  globally for the App, CLI and IDE. The CLI also reads `~/.gemini/skills`.
- **Goose** also discovers `.goose/skills`, `.claude/skills`, `~/.claude/skills` and
  `~/.config/agents/skills`.

### Generic fallback: no skill support

If your harness does not load `SKILL.md` skills, add a line to its always-on instructions
or system prompt pointing at the file:

```text
When writing or editing technical or project documentation, read
<path-to-write-better>/SKILL.md and follow it.
```

Common always-on files:

| Harness | Always-on file |
| --- | --- |
| OpenCode | `AGENTS.md` (project) or `~/.config/opencode/AGENTS.md` (global) |
| Claude Code | `CLAUDE.md` |
| OpenAI Codex | `AGENTS.md` |
| Cursor | `.cursor/rules/` or `AGENTS.md` |
| Windsurf | `.windsurfrules` |
| Gemini CLI | `GEMINI.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cline | `.clinerules` |
| Zed | `AGENTS.md` |
| Kiro | `.kiro/steering/` |

## Usage

Ask for the skill by name, or use your harness's invocation syntax:

```
@write-better write a how-to guide for rotating our API keys
@write-better review docs/architecture.md and fix what does not work
@write-better this tutorial mixes in too much explanation, clean it up
@write-better write the reference for the payments endpoint
@write-better turn these release notes into a proper explanation of the new sync engine
@write-better deslop this README; it reads like an AI wrote it
```

The agent also loads the skill automatically when a task matches its description (writing
or editing READMEs, ADRs, design docs, runbooks, tutorials, how-to guides, reference,
explanation, changelogs, contributing guides and similar).

## How it works

1. Identify the form with the compass: does the content direct action or describe what is?
   Does it serve development of a skill (study) or its application (work)?
2. Load the reference for that form and write or revise to its principles.
3. Apply the GOV.UK language rules.
4. Run the deslop pass: remove announcing openers and closers, antithesis, significance
   claims, vague adjectives, metaphor verbs, emoji or question headings and invented facts.
5. Check against the form checklist and the final checklist in `SKILL.md`.
6. For existing docs, improve one small, complete step at a time.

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

The original work in this repository is released under the [MIT + NO CLAUDE License
(MITNC-1.0)](https://github.com/the-shop/mitnc) (see `LICENSE`). It is a source-available
license: MIT-style permissions for everyone except Anthropic, PBC and its affiliates.
GitHub shows it as `Other` / custom license. The package-metadata identifier is
`LicenseRef-MITNC-1.0`.

Material adapted from third-party sources keeps its own license:

- Diátaxis-derived references (`compass-and-map.md`, `tutorials.md`, `how-to-guides.md`,
  `reference.md`, `explanation.md`, `workflow-and-quality.md`, and the Diátaxis summary in
  `SKILL.md`): © Daniele Procida, CC BY-SA 4.0.
- GOV.UK-derived references (`govuk-style.md` and the style essentials in `SKILL.md`):
  © Crown copyright, Open Government Licence v3.0.
- The quoted "Before" text in Example 3 and the before/after image: fitri-hy/MWA-Electron,
  MIT License.

See `THIRD-PARTY-NOTICES.md` for the file list and attribution details.
