# Test shot — consistency check

Run this ONE prompt in an image generator (Gemini / ChatGPT / Nano-Banana etc.) **with `assets/rice-chog-reference.png` attached as a reference image**. Judge: does the chunky star-head, donut-eyed, hollow marker-line Chog stay on-model? Does it read weird-first, clear-in-1-second?

Topic chosen fresh (NOT copying the reference art's harness or funnel).

---

**Theme:** Capture-to-asset — don't just read an input, press it into something you reuse.

**Structure type:** Concept metaphor.

**Core idea:** One raw input goes through Chog's little press and comes out as several reusable, differently-shaped pieces.

**Ready-to-paste prompt:**

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure FLAT white background — NO glow, halo, aura, gradient, or colored wash bleeding into the background; color appears ONLY inside discrete objects. Minimalist black hand-drawn line art. Slightly wobbly marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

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
Capture-to-asset: one raw input becomes several reusable pieces.

Structure type:
Concept metaphor.

Core idea:
Chog feeds a single crumpled sheet of paper into a small hand-cranked press; out the other side come three different clean shapes (a card, a strip, a little block), each stamped.

Composition:
On the left, deadpan Chog stuffs one crumpled paper into the top of a low-tech hand-crank press in the center. Chog turns the crank. On the right, three neat different-shaped stamped pieces slide out onto a small ledge. One orange arrow shows the flow left-to-right through the press.

Suggested elements:
crumpled paper / hand-crank press / three output shapes / small ledge

English handwritten labels:
one input / press / reuse x3

Color use:
Black for main line art and Rice Chog. Orange for the flow arrow through the press. Red only if marking the single input. No blue needed.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. At most 5-8 short handwritten English labels. No title in the top-left corner. Do not write the structure type on the image. Not a formal diagram, slide, or dense explainer. Keep Rice Chog as a hollow outline, not solid black.
```

---

If the character drifts (solid fill, thin pointy head, filled dot eyes, thin limbs, too cute), re-run with the "recenter Chog" / "pull the character back on-model" edit prompts in `references/prompt-template.md`.
