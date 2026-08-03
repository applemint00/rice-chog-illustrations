# QA Checklist

## Must pass

- Is 16:9 horizontal.
- Background is **flat** white — no glow, halo, aura, gradient, or colored wash. Color sits only inside discrete objects.
- Lettering is hand-scrawled marker doodle, not a font — wobbly, uneven, same stroke weight as the drawing.
- Rice Chog is present.
- Line weight is **very thick and even everywhere** — bold rounded marker, never thin pen lines.
- Chog is a hollow marker OUTLINE, not solid-black-filled.
- Chog's body interior is **plain** — no circle, ring, spot, button, or belly marking.
- The chunky rounded star-head silhouette is recognizable — thick blunt points, not thin spikes.
- Eyes are hollow donut rings with white centres, not filled dots.
- Proportions stay top-heavy: head clearly larger than the small U-shaped body; limbs are thick loops, not thin lines.
- Chog carries the core action, not just decoration.
- **Every other figure is a mini-Chog** — crowds, users, teams, opponents, bystanders, agents all carry the same crown and hollow outline. No generic human silhouettes, stick figures, or user/account icons.
- Figure scale committed to one option: either **one BIG main Chog + clearly smaller minis**, or **all equal minis**. No ambiguous in-between sizes.
- Identity unchanged from the reference — only the arm/leg pose differs.
- Feeling is carried by a small symbol near the head (`?`, `!`, sweat drop), never by a changed face.
- No real logos or brand marks anywhere.
- No copied old composition — a fresh metaphor for this article.
- Absurd, creative, interesting.
- Clean and roomy — subject not over ~60% of canvas.
- One picture, one core structure.
- Labels are few, short, English, readable.
- Orange only for main path/arrows.
- Red only for key points, problems, reminders, results.
- Blue only for secondary notes, feedback, system state.

## Failure signals

Regenerate or locally edit if:

- A "Common traps / Workflow / System architecture / Roadmap" title in the top-left.
- Chog looks like a mascot, emoji, or cute cartoon.
- Chog rendered solid black instead of hollow outline.
- **Background has a glow, halo, aura, gradient, or colored wash** bleeding out of an object instead of flat white.
- **Labels rendered in a font or typeface** instead of loose hand-scrawled marker lettering.
- **Line weight came out thin** — Chog or the scene in thin pen lines instead of a thick bold marker stroke.
- **A circle, ring, spot, button, or pattern appeared inside Chog's body** — the belly must stay plain hollow white.
- Head drawn as thin pointy spikes, eyes as filled dots, or limbs as thin lines (retired wording drift).
- **People drawn as human/user icons or stick figures instead of mini-Chogs.**
- **A gate, arch, doorway, machine, or console drawn with doubled lines or a boxy base** — built structures must stay minimal (e.g. two posts, one beam, nothing doubled).
- An abstract "threshold" (height bar, above/below line, level meter) that reads as a gravestone or random plus-marks instead of a concrete pass/fail object.
- Looks like a PPT, course slide, or formal flowchart.
- Too many elements / arrows / nodes.
- Text turns into long paragraphs.
- Background has paper grain, shadow, gradient, beige, noise.
- Realistic UI screenshot or techy interface.
- Bad spelling or unreadable labels.
- Too stiff, no absurd metaphor.
- Too similar to the reference examples.

## Iteration

- Too plain: make Chog the action subject; add one strange-but-valid metaphor.
- Too complex: cut nodes; keep one action and 3–5 short labels.
- Too cute: emphasize deadpan, blank serious expression, not cute, not mascot.
- Too PPT: drop title, frames, tidy grid, extra arrows; make it a hand-drawn scene.
- Too like an example: keep the core meaning, swap the main object and Chog's action.
- Bad text: prefer a local edit; if many errors, regenerate with fewer labels.
- Chog went solid: re-prompt "hollow marker outline, white body, not filled".
- Chog went off-model (thin spikes / filled eyes / thin limbs): re-attach the reference AND paste the canonical prompt paragraph from `chog-ip.md` verbatim — the attachment alone does not hold it.
- Structure got cluttered: re-prompt the built object with explicit minimal geometry ("two posts, one beam, nothing doubled or boxy").
- Human/user icons appeared: re-prompt "every other figure is a Rice Chog with the same thick outline and star-head, never a person icon or stick figure".
- Background glowed or washed: use the "flatten a glowing or washed background" edit prompt in `prompt-template.md`.
- Labels look typed: use the "redo typed-looking lettering" edit prompt.
- Lines came out thin: **the most common residual failure.** Fix with a local edit first — the "thicken lines that came out thin" prompt in `prompt-template.md` — rather than regenerating, since everything else is usually right. If it keeps recurring across shots, move the LINE slot to the very top of the IP paragraph and re-run.
- Belly got a marking: use the "pull the character back on-model" edit prompt — it now names the plain-interior rule.
- Sizes read as a muddle: restate the figure-scale choice explicitly — "one BIG main Chog, all others clearly smaller" or "all Chogs the same small size".

## Delivery test

A good picture should first read as "a little weird", then be understood in ~1 second.

If the first impression is a tutorial page rather than an absurd product sketch on blank paper, it fails.
