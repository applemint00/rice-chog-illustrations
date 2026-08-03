# Rice Chog IP

## Character definition

Rice Chog (Chog) is the fixed visual IP of these summary illustrations.

By default Chog appears in every picture. Chog is not a mascot, not a sticker, not cute decoration — it is an absurd little worker seriously operating some system.

## Form

> **These words are the canonical description.** They were rewritten against the actual reference art
> because the earlier phrasing ("thin spiky husk / dot eyes / thin arms") produced off-model creatures
> even with `assets/rice-chog-reference.png` attached — the words fought the image. Use this wording
> verbatim in prompts. Do not revert to the old phrasing.

Five slots, in the order they belong in a prompt. Labelled slots survive better than one long
sentence — the model holds each attribute separately instead of averaging them away.

- **LINE** — a very thick, bold, rounded black marker outline of even weight everywhere, like a **fat felt-tip pen**. **Never thin pen lines.** Slightly wobbly, hand-inked. This is what breaks most often in real runs, so it leads every prompt.
- **HEAD-CROWN** — the whole head is ONE big chunky rounded **STAR** — a plump sea-star or a kid's sun drawing — with ~9–10 short, rounded, stubby points. **The star outline IS the head; one continuous fat bulge**, not a face with spikes attached to it. Never sharp thin spikes, never a spiky hedgehog.
- **BODY** — hollow white inside, only the black outline, **never filled black**. The interior stays **PLAIN**: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- **FACE** — grouped low-center of the head: two **hollow donut eyes** (open **O rings** — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. **No mouth.**
- **PROPORTION** — small, chubby, top-heavy. The head dominates. **Never a tall empty body.**

### Prompt paragraph (copy verbatim)

```text
Rice Chog — copy the ATTACHED reference exactly.
- LINE: very thick, bold, rounded black marker outline, even weight everywhere — a fat felt-tip pen. Never thin pen lines. Slightly wobbly, hand-inked.
- HEAD-CROWN: the whole head is ONE big chunky rounded STAR — a plump sea-star or a kid's sun drawing — with ~9-10 short, rounded, stubby points. The star outline IS the head; one continuous fat bulge. Never sharp thin spikes, never a spiky hedgehog.
- BODY: hollow white inside, only the black outline — never filled black. The interior stays PLAIN: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- FACE, grouped low-center of the head: two hollow donut eyes (open O rings — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. No mouth.
- PROPORTION: small, chubby, top-heavy. The head dominates. Never a tall empty body.
Match the reference for identity; change ONLY the arm/leg pose. Show emotion with small symbols near the head (?, !, sweat drop), never by altering the face. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Deadpan, charming but never cute. No real logos.
```

**Identity is fixed; only the pose changes.** The reference pins the line, head, body, face, and
proportions. The one thing a shot may vary is **where the arms and legs are**.

**The face never changes.** With no mouth and fixed ring eyes there is no expression range to work
with — trying to emote through the face just pushes the character off-model. Carry feeling with
**small symbols near the head** instead: `?` for confusion, `!` for realisation, a sweat drop for
strain, a few motion ticks for effort. The body stays deadpan while the symbol does the acting.

## Secondary figures — also Chogs

If a picture needs more than one character — a crowd, users, app teams, opponents, bystanders, an audience, other agents — draw them ALL as Rice Chogs too. Same very thick marker outline, same plain hollow body, same chunky rounded star-head, same donut eyes, same deadpan face. Never mix in generic human silhouettes, stick figures, or icon-people.

- The main Chog is the actor performing the core action.
- Secondary Chogs are the supporting cast (being pulled in, lining up, watching, getting sorted, losing, piling up).
- Keep everyone clearly the same species so the scene reads as one Chog world.

### Figure scale — pick one per shot and say it in the prompt

Left unspecified, the model produces a muddle of near-but-not-quite sizes and the scene stops reading.
**Every shot must commit to (a) or (b) explicitly in its prompt:**

- **(a) One BIG + smaller minis** — one main Rice Chog drawn clearly BIG, every other Chog a clearly SMALLER mini-Chog. Use when there is a protagonist: someone acts, others are acted upon, watch, queue, or pile up.
- **(b) All equal minis** — every Chog drawn at the SAME small size. Use for a crowd, a field, or a group of peers where no one is the protagonist.

**Never an ambiguous in-between size.** If two Chogs are meant to differ, the difference must be obvious at a glance; if they are meant to be equal, they must be plainly identical.

## Personality

- Very earnest, but the task is a little absurd.
- Like a low-key system operator.
- Dry humor, never cutesy.
- A bit clumsy, but not dumb.
- Looks like it genuinely runs some job inside a whiteboard sketch.

## Common duties

Make Chog carry the core action:

- Hauls material.
- Pulls lines to gather sources.
- Stuck at a break point.
- Works a "judgment" lever inside a machine.
- Becomes a filter funnel.
- Cuts something open.
- Stamps a hand-off.
- Leads a path by a string.
- Holds a warning sign at a trap.
- Reaches out of a hole but can't catch the thing.
- Nearby: carries bricks, builds a bridge, opens a door, sorts, records.
- Chog-specific: can catch/skewer things on the points of its star-head, or shake them off the crown.

## Forbidden

- Don't draw Chog as an over-cute mascot.
- Don't draw it as a children's cartoon character.
- Don't give it complex clothing, emoji faces, sparkly eyes.
- Don't let Chog just stand in a corner watching.
- Don't let Chog steal the structural expression.
- Don't make it too commercial, too round, too polished.
- Don't fill Chog solid black — it must stay hollow marker outline.
- **Never a marked belly** — no circle, ring, spot, button, or pattern inside the body. The interior stays plain white.
- Don't let the outline thin out — it stays very thick and even everywhere.
- Don't draw the head as thin pointy spikes, the eyes as filled dots, or the limbs as thin lines. That is the retired wording and it renders off-model.
- Don't put real logos or brand marks on or around Chog.

## The test

If you remove Chog and the core metaphor of the picture still fully holds, Chog was too decorative — rewrite the prompt so Chog becomes the action subject.
