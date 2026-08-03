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
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen/marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
Rice Chog — a small hand-drawn creature drawn with a THICK BLACK MARKER LINE and a HOLLOW white body (never solid-black-filled). It is chubby and top-heavy: a big chunky rounded star-head (~9-10 thick, blunt, rounded points fanning out like a burr or a child's drawing of the sun — NOT thin spikes) takes up most of the figure, with a much smaller rounded U-shaped body tucked underneath. The face sits low on the head: two hollow donut eyes (thick rings with white centres, never filled dots), a small solid nose dot, two short thick cheek dashes, no mouth — blank and deadpan. Thick looping arms drawn as closed loops, and two short stubby looped legs. Match the attached reference image for the character's identity, but not its pose. Rice Chog must PERFORM the core action, not decorate.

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
