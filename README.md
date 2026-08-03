# Rice Chog Illustrations

A Claude skill for turning an article, paper, or thread into a small set of
**weird-but-clean hand-drawn illustrations** — black marker line art on blank white paper,
sparse English annotations, and one recurring character, **Rice Chog**, who *performs* the
idea instead of standing next to it.

It is not a diagram generator. Each picture should read as "a little strange" first, then
be understood in about a second.

## Examples

<!-- Replace these with real generated images. -->

| | |
|---|---|
| ![example 1](assets/examples/example-1.png) | ![example 2](assets/examples/example-2.png) |
| *caption for shot 1* | *caption for shot 2* |

![example 3](assets/examples/example-3.png)
*caption for shot 3*

## What it does

Give it a source and it will:

1. **Pick where pictures actually help** — the core judgment, break points, an input→output loop,
   a split, a before/after, a trap. Stated downsides and trade-offs count as first-class shots,
   not optional extras.
2. **Write a shot list** in a fixed format (`references/shotlist-format.md`), where every shot is a
   full, copy-pasteable generation prompt.
3. **Generate each image separately**, with `assets/rice-chog-reference.png` attached as the
   character reference.
4. **QA and iterate** against `references/qa-checklist.md`.
5. Optionally **package the set** as a single-file HTML flipbook or an auto-advancing mp4 for posting.

## Install

### claude.ai

Settings → **Capabilities** → **Skills** → upload the repository as a `.zip`.

### Claude Code

Copy the folder into your skills directory:

```bash
git clone https://github.com/<you>/rice-chog-illustrations.git
cp -R rice-chog-illustrations ~/.claude/skills/chog-summary-illustrations
```

The folder name **`chog-summary-illustrations`** is recommended — it matches the skill name
used inside `SKILL.md`.

## Using it

Point Claude at a source and ask for a shot list, or ask it to generate directly:

> Read this article and figure out where it needs pictures.

> Make the images for shots 1, 2 and 4.

**The reference image must be attached at run time, every run.** The skill's wording is written to
match `assets/rice-chog-reference.png`; accurate wording alone will not attach the file, and the
attached file alone will not stop drift. Both together keep the character on-model.

## Repository layout

```
SKILL.md                          entry point — workflow, rules, recurring lessons
TEST_SHOT.md                      one prompt to sanity-check the character before a real run
references/
  chog-ip.md                      canonical character description + prompt paragraph
  style-dna.md                    line, colour, and annotation rules
  composition-patterns.md         structure types and the fresh-metaphor method
  prompt-template.md              single-image generation and edit prompts
  shotlist-format.md              shot list shape + a fictional worked example
  qa-checklist.md                 post-generation checks and fixes
assets/
  rice-chog-reference.png         attach this to every generation
```

## Character

Rice Chog is a small hand-drawn creature: a **thick black marker line**, a **hollow white body**,
a **chunky rounded star-head** with thick blunt points, **hollow donut eyes**, a blank deadpan face,
and a **chubby top-heavy** build. It is an earnest little operator running some slightly absurd
system — never a cute mascot.

Every other figure in a scene — crowds, users, teams, opponents — is drawn as a smaller Rice Chog
too. Never human silhouettes, stick figures, or user icons.

> **Rice Chog is a fan-made adaptation of the Monad community Chog character. It is not official
> and is not affiliated with or endorsed by Monad.**

## License and attribution

MIT — see [`LICENSE`](LICENSE).

This skill is **adapted from [`helloianneo/ian-xiaohei-illustrations`](https://github.com/helloianneo/ian-xiaohei-illustrations)**
(MIT), the original "小黑 (Xiaohei) weird-but-clean article illustration" skill. The structure,
workflow, style-DNA scaffold, composition patterns, prompt template, and QA checklist follow the
original skill's design.

What changed in this adaptation:

- **Character** — 小黑, a solid-black blob, became **Rice Chog**, a hollow marker-line creature
  with a chunky rounded star-head and donut eyes.
- **Language** — Chinese handwritten annotations became **English**.
- **Fill** — solid-black character became a **hollow outline** character, which is now a core
  visual rule.

Full attribution and upstream references are in [`NOTICE.md`](NOTICE.md). The MIT license covers
this repository's text, prompts, and documentation; it does not grant rights to any third-party
character IP.
