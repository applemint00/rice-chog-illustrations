# QA Checklist

## Must pass

- Is 16:9 horizontal.
- Background is clean white.
- Rice Chog is present.
- Chog is a hollow marker OUTLINE, not solid-black-filled.
- The chunky rounded star-head silhouette is recognizable — thick blunt points, not thin spikes.
- Eyes are hollow donut rings with white centres, not filled dots.
- Proportions stay top-heavy: head clearly larger than the small U-shaped body; limbs are thick loops, not thin lines.
- Chog carries the core action, not just decoration.
- **Every other figure is a mini-Chog** — crowds, users, teams, opponents, bystanders, agents all carry the same crown and hollow outline. No generic human silhouettes, stick figures, or user/account icons.
- Secondary Chogs stay smaller than the main Chog, so the actor still reads as the protagonist.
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
- Human/user icons appeared: re-prompt "every other figure is a small Rice Chog with the same crown and hollow outline, never a person icon or stick figure — keep them smaller than the main Chog".

## Delivery test

A good picture should first read as "a little weird", then be understood in ~1 second.

If the first impression is a tutorial page rather than an absurd product sketch on blank paper, it fails.
