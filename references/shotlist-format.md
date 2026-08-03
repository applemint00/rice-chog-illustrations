# Shot list format

This is the canonical shape for any shot list produced by this skill. The example below is
**fictional filler** — a made-up article about a made-up system — so you can see the structure
without copying anyone's content. Match the *shape* exactly; invent the content from the real source.

A shot list file has, in order:

1. **Title line** — `# Shot list — <source name>`.
2. **A source/intro paragraph** — 2–4 sentences stating what the source is and the core takeaway, so the prompts have context. If the source has key trade-offs, name them here.
3. **A "how to run" line** — each prompt is run with `assets/rice-chog-reference.png` attached, one image at a time, labels in English.
4. **A "core arc" line** — which shot numbers are must-haves vs optional.
5. **A summary table** — columns `# | Idea | Structure | Chog's action`, one row per shot.
6. **One section per shot** — each holding a fenced ` ```text ` block with the FULL ready-to-run prompt. Mark optional shots in the heading, e.g. `## Shot 3 — *(optional)* ...`.

Every per-shot prompt block is self-contained and copy-pasteable — the user runs it directly.
Do not write a loose bulleted shot description instead of the fenced prompt; **the fenced prompt IS the deliverable.**

Every prompt block carries the full boilerplate: Visual DNA (flat white, no glow), Handwriting style,
the canonical Rice Chog paragraph from `chog-ip.md`, the "all other figures are Chogs" rule, and —
whenever more than one Chog appears — an explicit **Figure scale** line choosing either *one BIG main
Chog + clearly smaller minis* or *all equal minis*. Never leave scale unstated.

Default 4–8 shots. Very short source: 1–3. Long source: don't casually exceed 9.

---

# Example (fictional) — everything below is filler

# Shot list — Rehearsal Queue (a made-up scheduling system)

Source: a fictional article about "Rehearsal Queue", an imaginary way of scheduling work where every task is tried once in a cheap dry run before it is allowed to touch anything real. The stated win is fewer failed jobs; the stated cost is that every task now pays a warm-up tax, and a task that passes rehearsal can still fail live.
Run each prompt in an image generator **with `assets/rice-chog-reference.png` attached**. Labels = English, 1–3 words. Each = one core idea, Rice Chog does the action.

Core arc: **1,2,4** (must). **3** = optional detail.

| # | Idea | Structure | Chog's action |
|---|---|---|---|
| 1 | Dry run before the real run | before/after | walks a task through a paper stage, then the real door |
| 2 | The warm-up tax | concept metaphor | drags a second identical crate it will throw away |
| 3 | *(opt)* What rehearsal can't catch | concept metaphor | stamped "passed", still trips on a live wire |
| 4 | Result — fewer failures, slower start | character state | holds a short stack of rejects and a slow clock |

---

## Shot 1 — Dry run before the real run

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure FLAT white background — NO glow, halo, aura, gradient, or colored wash bleeding into the background; color appears ONLY inside discrete objects. Minimalist black hand-drawn line art. Slightly wobbly marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No shadows, no paper texture, no complex background, no commercial vector style, no PPT look, no cute mascot poster, no children's illustration, no realistic UI.

Handwriting style:
Every label and annotation must be hand-lettered doodle scrawl — loose, wobbly, uneven letter sizes and drifting baselines, drawn with the SAME marker and the SAME stroke weight as the artwork. Never a font, never a typeface. If the text looks typed, it is wrong.

Recurring IP character required:
Rice Chog — copy the ATTACHED reference exactly.
- LINE: very thick, bold, rounded black marker outline, even weight everywhere — a fat felt-tip pen. Never thin pen lines. Slightly wobbly, hand-inked.
- HEAD-CROWN: the whole head is ONE big chunky rounded STAR — a plump sea-star or a kid's sun drawing — with ~9-10 short, rounded, stubby points. The star outline IS the head; one continuous fat bulge. Never sharp thin spikes, never a spiky hedgehog.
- BODY: hollow white inside, only the black outline — never filled black. The interior stays PLAIN: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- FACE, grouped low-center of the head: two hollow donut eyes (open O rings — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. No mouth.
- PROPORTION: small, chubby, top-heavy. The head dominates. Never a tall empty body.
Match the reference for identity; change ONLY the arm/leg pose. Show emotion with small symbols near the head (?, !, sweat drop), never by altering the face. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Deadpan, charming but never cute. No real logos.

Any OTHER figures in the scene — a crowd, users, teams, opponents, people, agents, bystanders — must ALSO be drawn as Rice Chogs (same very thick marker outline, same plain hollow body, same chunky rounded star-head, same donut eyes), never as generic human silhouettes, stick figures, or icon-people.

Figure scale:
ONE main Rice Chog drawn clearly BIG; any other Chog is a clearly SMALLER mini-Chog. Never an ambiguous in-between size.

Theme:
Every task is rehearsed on a fake stage before it touches the real one.

Structure type:
Before / after.

Core idea:
Left: the old way, a Chog shoves a crate straight through a heavy door and something behind it clatters. Right: the same Chog first walks the crate across a flimsy paper stage, watches it hold, and only then carries it through the real door.

Composition:
Left third: a deadpan Chog pushing a crate into a plain doorway, one crooked line behind the door suggesting a mess. One orange arrow crosses to the right two-thirds: the Chog sets the same crate on a thin paper platform marked with a dashed outline, stands back to look at it, then carries it toward a second plain doorway.

Suggested elements:
plain doorway / paper stage with dashed outline / crate / second doorway

English handwritten labels:
straight in / rehearse / then real

Color use:
Black for line art and Chog. Orange for the flow between the two halves. Red only on "straight in". No blue needed.

Constraints:
One core structure. Subject ~40-60% of canvas, keep ≥35% white space. At most 5-8 short English labels. No top-left title. Not a formal diagram or slide. Keep Chog a very thick hollow marker outline — not solid black, not thin-lined, no marking inside the body — with the chunky star-head and donut eyes. Flat white background, no glow or wash. All lettering hand-scrawled, never typed. Fresh metaphor, clear but not instructional, strange but clean.
```

---

## Shot 2 — The warm-up tax

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure FLAT white background — NO glow, halo, aura, gradient, or colored wash bleeding into the background; color appears ONLY inside discrete objects. Minimalist black hand-drawn line art. Slightly wobbly marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No shadows, no paper texture, no complex background, no commercial vector style, no PPT look, no cute mascot poster, no children's illustration, no realistic UI.

Handwriting style:
Every label and annotation must be hand-lettered doodle scrawl — loose, wobbly, uneven letter sizes and drifting baselines, drawn with the SAME marker and the SAME stroke weight as the artwork. Never a font, never a typeface. If the text looks typed, it is wrong.

Recurring IP character required:
Rice Chog — copy the ATTACHED reference exactly.
- LINE: very thick, bold, rounded black marker outline, even weight everywhere — a fat felt-tip pen. Never thin pen lines. Slightly wobbly, hand-inked.
- HEAD-CROWN: the whole head is ONE big chunky rounded STAR — a plump sea-star or a kid's sun drawing — with ~9-10 short, rounded, stubby points. The star outline IS the head; one continuous fat bulge. Never sharp thin spikes, never a spiky hedgehog.
- BODY: hollow white inside, only the black outline — never filled black. The interior stays PLAIN: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- FACE, grouped low-center of the head: two hollow donut eyes (open O rings — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. No mouth.
- PROPORTION: small, chubby, top-heavy. The head dominates. Never a tall empty body.
Match the reference for identity; change ONLY the arm/leg pose. Show emotion with small symbols near the head (?, !, sweat drop), never by altering the face. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Deadpan, charming but never cute. No real logos.

Theme:
Rehearsal is not free — every task carries a duplicate it will throw away.

Structure type:
Concept metaphor.

Core idea:
A Chog trudges along a path carrying one crate on its back and dragging an identical second crate behind it on a string. At the end of the path there is a small bin; the dragged crate goes into the bin, untouched, every single time.

Composition:
Centre: a deadpan Chog mid-walk, one crate balanced on its star-head, an identical crate scraping along behind on a taut string. Right end of the path: a small open bin, one discarded crate already inside it. The path is a single simple line; nothing else in the scene.

Suggested elements:
crate on head / identical dragged crate / string / small bin

English handwritten labels:
carry twice / use once / thrown away

Color use:
Black for line art and Chog. Orange for the path. Red only on "thrown away". No blue needed.

Constraints:
One core structure. Subject ~40-60% of canvas, keep ≥35% white space. At most 5-8 short English labels. No top-left title. Not a formal diagram or slide. Keep Chog a very thick hollow marker outline — not solid black, not thin-lined, no marking inside the body — with the chunky star-head and donut eyes. Flat white background, no glow or wash. All lettering hand-scrawled, never typed. Fresh metaphor, clean and deadpan.
```

---

## Shot 3 — *(optional)* What rehearsal can't catch

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure FLAT white background — NO glow, halo, aura, gradient, or colored wash bleeding into the background; color appears ONLY inside discrete objects. Minimalist black hand-drawn line art. Slightly wobbly marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No shadows, no paper texture, no complex background, no commercial vector style, no PPT look, no cute mascot poster, no children's illustration, no realistic UI.

Handwriting style:
Every label and annotation must be hand-lettered doodle scrawl — loose, wobbly, uneven letter sizes and drifting baselines, drawn with the SAME marker and the SAME stroke weight as the artwork. Never a font, never a typeface. If the text looks typed, it is wrong.

Recurring IP character required:
Rice Chog — copy the ATTACHED reference exactly.
- LINE: very thick, bold, rounded black marker outline, even weight everywhere — a fat felt-tip pen. Never thin pen lines. Slightly wobbly, hand-inked.
- HEAD-CROWN: the whole head is ONE big chunky rounded STAR — a plump sea-star or a kid's sun drawing — with ~9-10 short, rounded, stubby points. The star outline IS the head; one continuous fat bulge. Never sharp thin spikes, never a spiky hedgehog.
- BODY: hollow white inside, only the black outline — never filled black. The interior stays PLAIN: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- FACE, grouped low-center of the head: two hollow donut eyes (open O rings — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. No mouth.
- PROPORTION: small, chubby, top-heavy. The head dominates. Never a tall empty body.
Match the reference for identity; change ONLY the arm/leg pose. Show emotion with small symbols near the head (?, !, sweat drop), never by altering the face. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Deadpan, charming but never cute. No real logos.

Theme:
Passing the rehearsal does not guarantee the real run.

Structure type:
Concept metaphor.

Core idea:
A Chog walks out of the rehearsal area holding a big "PASSED" stamp overhead, entirely pleased, and immediately trips over a single thin wire lying across the floor that was never on the rehearsal stage.

Composition:
Left: a simple paper stage, empty and flat, with a stamp pad on it. Centre: the Chog striding off it, stamp held high. Right: one thin wire stretched low across the floor, the Chog's stubby leg already caught on it, the crate tipping out of its arms. Keep the floor otherwise completely empty.

Suggested elements:
paper stage / PASSED stamp / thin floor wire / tipping crate

English handwritten labels:
passed / not on stage / still trips

Color use:
Black for line art and Chog. Orange only on the stamp. Red only on the wire and "still trips". No blue needed.

Constraints:
One core structure. Subject ~40-60% of canvas, keep ≥35% white space. At most 5-8 short English labels. No top-left title. Not a formal diagram or slide. Keep Chog a very thick hollow marker outline — not solid black, not thin-lined, no marking inside the body — with the chunky star-head and donut eyes. Flat white background, no glow or wash. All lettering hand-scrawled, never typed. Clean, deadpan, a little absurd.
```

---

## Shot 4 — Result: fewer failures, slower start

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure FLAT white background — NO glow, halo, aura, gradient, or colored wash bleeding into the background; color appears ONLY inside discrete objects. Minimalist black hand-drawn line art. Slightly wobbly marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No shadows, no paper texture, no complex background, no commercial vector style, no PPT look, no cute mascot poster, no children's illustration, no realistic UI.

Handwriting style:
Every label and annotation must be hand-lettered doodle scrawl — loose, wobbly, uneven letter sizes and drifting baselines, drawn with the SAME marker and the SAME stroke weight as the artwork. Never a font, never a typeface. If the text looks typed, it is wrong.

Recurring IP character required:
Rice Chog — copy the ATTACHED reference exactly.
- LINE: very thick, bold, rounded black marker outline, even weight everywhere — a fat felt-tip pen. Never thin pen lines. Slightly wobbly, hand-inked.
- HEAD-CROWN: the whole head is ONE big chunky rounded STAR — a plump sea-star or a kid's sun drawing — with ~9-10 short, rounded, stubby points. The star outline IS the head; one continuous fat bulge. Never sharp thin spikes, never a spiky hedgehog.
- BODY: hollow white inside, only the black outline — never filled black. The interior stays PLAIN: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- FACE, grouped low-center of the head: two hollow donut eyes (open O rings — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. No mouth.
- PROPORTION: small, chubby, top-heavy. The head dominates. Never a tall empty body.
Match the reference for identity; change ONLY the arm/leg pose. Show emotion with small symbols near the head (?, !, sweat drop), never by altering the face. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Deadpan, charming but never cute. No real logos.

Theme:
The trade is real: far fewer rejects, but everything starts later.

Structure type:
Character state.

Core idea:
A deadpan Chog stands holding a very short stack of reject slips in one looping arm, while a big slow wall clock behind it has clearly moved on. It is neither celebrating nor upset — it simply holds both facts at once.

Composition:
Centre: the Chog standing flat-footed, a small stack of three slips pinched in one thick looping arm. Behind and slightly left: one large plain wall clock with a single hand pushed well past the start mark. Right: a faint dashed outline of a much taller stack of slips, the pile that did not happen. Nothing else.

Suggested elements:
short stack of slips / large wall clock / dashed outline of a taller stack

English handwritten labels:
3 rejects / would've been 20 / started late

Color use:
Black for line art and Chog. Orange on the clock hand. Red only on "started late". Blue only on the dashed outline of the taller stack.

Constraints:
One core structure. Subject ~40-60% of canvas, keep ≥35% white space. At most 5-8 short English labels. No top-left title. Not a chart or slide — a hand-drawn scene. Keep Chog a very thick hollow marker outline — not solid black, not thin-lined, no marking inside the body — with the chunky star-head and donut eyes. Flat white background, no glow or wash. All lettering hand-scrawled, never typed. Clean, deadpan, strange but clear.
```
