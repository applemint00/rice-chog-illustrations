---
name: chog-summary-illustrations
description: Generate Rice-Chog-style hand-drawn summary illustrations for English articles, posts, blogs, Notion docs, workflow docs, methodologies, processes, structures, states, metaphors, or opinions. Fires on requests like "illustrate this", "draw a summary picture", "配图 / cover image", "shot list", "make a weird-but-clean diagram", "Chog illustration". Default: Rice Chog IP, pure-white hand-drawn line art, sparse red/orange/blue English annotations, clean but absurd, clear but never a manual.
---

# Rice Chog — Weird-but-Clean Summary Illustrations

## Core positioning

Design and generate 16:9 horizontal summary illustrations for an English article. The goal is NOT commercial illustration, a slide infographic, or cute cartoon merch. It is to take the article's key judgment, flow, structure, state, or metaphor and turn it into ONE clean, absurd, creative, readable — but not instructional — hand-drawn explainer.

Default visual IP is **Rice Chog**: a small hand-drawn creature drawn with a **thick black marker line and a hollow (white) body** — NOT solid-filled — a **chunky rounded star-head** with thick blunt points, **hollow donut eyes**, a blank deadpan face, and a **chubby top-heavy** build. Chog does something absurd but valid, seriously. **Chog must perform the core action of the picture, never just stand beside it as decoration.**

> Adapted from `helloianneo/ian-xiaohei-illustrations` (MIT). The 小黑 IP is replaced by Rice Chog; annotations are English; the character is outline/hollow, not solid black. See `NOTICE.md`.

## Read these references first

Load as the task needs — do not dump all into context at once:

- `references/style-dna.md` — style DNA, color, text, taboos.
- `references/chog-ip.md` — Rice Chog's form, personality, action pool, taboos.
- `references/composition-patterns.md` — structure types, the fresh-metaphor method, anti-copy rules.
- `references/prompt-template.md` — single-image generation prompt template.
- `references/qa-checklist.md` — post-generation checks and iteration.
- `references/shotlist-format.md` — **the canonical shot-list format**, with a fictional worked example. When writing any shot list, match its shape exactly (see "Shot list format" below).
- `assets/rice-chog-reference.png` — **feed this as a reference image every generation** so the chunky star-head silhouette and hollow marker-line body stay consistent. Do not copy its pose; only keep the character identity.

## Workflow

### 1. Digest the article

Read the article, link, Notion page, Markdown, or screenshot. Extract:

- What is the core point.
- Which passages carry the cognitive turn.
- What is worth explaining with a picture.
- What is text-only and needs no picture.

Do not illustrate evenly. Prioritize **cognitive anchors**: the core judgment, two break points, an input→output loop, a split, a before/after, one-input-many-outputs, a hand-off path, a common trap, a role/state change.

When the source has a stated downside, limitation, trade-off, or open problem, treat it as a first-class anchor — a shot that shows the cost is usually stronger than one more shot showing the benefit. Don't quietly drop it.

### 2. Shot list first

If the user only asks "figure out where to illustrate / what needs a picture", or asks for a "shot list", give a shot list first — and **match `references/shotlist-format.md` exactly**. Default 4–8 shots. Very short source: 1–3. Long source: don't casually exceed 9. Enough is enough — don't turn the article into a picture book.

#### Shot list format (from `references/shotlist-format.md`)

A shot list file has, in order:

1. **Title line** — `# Shot list — <source name>`.
2. **A source/intro paragraph** — 2–4 sentences stating what the source is and the core takeaway, so the prompts have context. If the source has key trade-offs, name them here.
3. **A "how to run" line** — remind that each prompt must be run with `assets/rice-chog-reference.png` attached, one image at a time, labels in English.
4. **A "core arc" line** — which shot numbers are must-haves vs optional, e.g. `Core arc: 1,2,4 (must). 3,5 = optional detail.`
5. **A summary table** with columns: `# | Idea | Structure | Chog's action`. One row per shot.
6. **One section per shot**, each containing a fenced ` ```text ` block holding the FULL ready-to-run generation prompt (see the prompt template). Mark optional shots in the heading, e.g. `## Shot 3 — *(optional)* ...`.

Every per-shot prompt block is self-contained and copy-pasteable — the user runs it directly. Do not write a loose bulleted shot description instead of the fenced prompt; the fenced prompt IS the deliverable.

### 3. Single generation

If the user clearly asks to "generate / output / make the image / render it", don't stop for confirmation; generate each image **separately**, passing `assets/rice-chog-reference.png` as a reference. Never tile multiple pictures into one.

**Every prompt must begin by pinning the reference.** Make the first line of each prompt: `Use the attached image as the character reference for Rice Chog.` and inside the IP paragraph describe the character using the ACCURATE form wording from `references/chog-ip.md` — chunky rounded star-head, hollow donut eyes, thick marker line, chubby top-heavy body. Do NOT fall back to the old "spiky spikes / dot eyes / thin arms" phrasing; it renders an off-model creature even with the reference attached, because the words fight the image. This is belt-and-suspenders: the file must still be attached at run time, but accurate words keep the model from drifting. State to the user that the file has to be attached each run — the wording alone does not attach it.

Each picture tells ONE core structure. The prompt must include:

- 16:9 horizontal English article illustration
- Pure white background
- Black hand-drawn line art, **hollow / outline** character (not solid-filled)
- A few red/orange/blue handwritten English annotations
- Lots of whitespace
- Rice Chog as the core action subject
- Banned: PPT, commercial illustration, childish/cute, complex architecture, top-left type-title

Do not replicate prior cases. Reference art only calibrates line density and how Chog participates — never directly reuse a known composition. Reinvent a strange-but-valid metaphor from THIS article every time.

#### Recurring lessons — bake these into prompts

- **One reference keeps Chog on-model; extra references dilute it.** With only the Chog reference attached, the character comes out right. The moment a shot also needs other creatures/assets (a mascot, a logo, a second character), attaching all of them at once splits the model's attention and Chog drifts — wrong crown, solid eyes, wrong proportions. Mitigate: (1) attach the Chog reference FIRST / as the primary image, (2) keep the IP paragraph identical to the one that works, (3) describe the OTHER creatures in words only where possible instead of attaching them, reserving attachments for the one or two that truly need visual fidelity, (4) in the prompt, explicitly say the other creature is small and secondary ("keep the fox small"), so it doesn't compete with Chog for the model's focus. If Chog still drifts, generate Chog-only shots separately and composite, rather than piling references.
- **Every figure is a Chog.** When a shot needs "a team", "users", "people", "a crowd", draw them as small mini-Chogs (same crown, same hollow outline), never generic human silhouettes or account/user icons. Say so explicitly in the prompt, or the model defaults to person icons.
- **Keep built structures simple.** For gates, arches, doorways, machines, consoles, shelves: specify the minimal geometry ("two posts, one beam, nothing doubled or boxy"). Left loose, the model doubles rails, adds boxy bases, and clutters the structure until the metaphor stops reading.
- **Abstract "thresholds" don't render.** Height bars, "above/below a line", level meters read as gravestones or random plus-marks. Prefer a concrete pass/fail object: a gate you walk through, a stamp you either get or don't, a slot a coin fits or doesn't.
- **One structure only.** If a prompt lists 5+ distinct objects (counter + bar + two teams + tag + laptop), it will sprawl. Collapse to a single structure and hang everything off it.
- **Numbers off the canvas.** Keep dollar/percent figures in captions, not painted into the scene, unless a single number IS the point (then it can be one big label). Painting many figures in turns it into an infographic.

### 4. Check and iterate

After generating, run `references/qa-checklist.md`. Regenerate or locally edit if:

- Chog is only decoration
- Canvas too full
- Looks like a flowchart / PPT
- Too much text or bad spelling
- A "Common traps / Workflow / System architecture / Roadmap" title in the top-left
- Style too cute, childish, stiff
- Background isn't clean white
- Chog rendered solid-black instead of hollow outline
- Background has a glow, halo, aura, gradient, or colored wash instead of flat white
- Labels rendered in a font or typeface instead of hand-scrawled marker lettering
- Line weight came out thin instead of a thick bold marker stroke
- A circle, ring, spot, button, or pattern appeared inside Chog's body
- People drawn as human/user icons instead of mini-Chogs
- A gate/arch/machine drawn with doubled lines or a boxy base

### 5. Save and deliver

If the user works inside a workspace, copy finals to:

```text
assets/<article-slug>-illustrations/
```

Name in order:

```text
01-topic-name.png
02-topic-name.png
```

Keep original generations. Don't overwrite existing assets unless the user asks to replace.

### 6. Optional — package for sharing

If the user wants to post the set (e.g. to X/Twitter), a single-file HTML flipbook (images embedded as base64, arrow/dot nav, one caption per shot) or an auto-advancing mp4 (same layout, ~2.5–3s hold + short crossfade, silent audio track for autoplay) both work. HTML can't be posted directly to X — offer the mp4 for the timeline and the HTML as a link.

## Output register

Pre-generation strategy = short and precise. Post-generation delivery includes:

- How many were generated
- What each is for
- Save path
- Which are the most solid, which are optional

Don't lecture on style theory — let the pictures talk.
