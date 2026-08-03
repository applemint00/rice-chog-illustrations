# Image-generation prompt template

Generate each picture separately. Replace the variables from the article. Don't tile multiple pictures into one. **Attach `assets/rice-chog-reference.png` as a reference image** so the character identity stays consistent — and keep the IP paragraph below verbatim. The attachment alone is not enough: accurate wording is what stops the model drifting off-model (see `references/chog-ip.md`).

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure FLAT white background — NO glow, halo, aura, gradient, or colored wash bleeding into the background; color appears ONLY inside discrete objects. Minimalist black hand-drawn line art. Slightly wobbly marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Handwriting style:
Every label and annotation must be hand-lettered doodle scrawl — loose, wobbly, uneven letter sizes and drifting baselines, drawn with the SAME marker and the SAME stroke weight as the artwork. Never a font, never a typeface, never clean or evenly-spaced computer lettering. If the text looks typed, it is wrong.

Recurring IP character required:
Rice Chog — copy the ATTACHED reference exactly.
- LINE: very thick, bold, rounded black marker outline, even weight everywhere — a fat felt-tip pen. Never thin pen lines. Slightly wobbly, hand-inked.
- HEAD-CROWN: the whole head is ONE big chunky rounded STAR — a plump sea-star or a kid's sun drawing — with ~9-10 short, rounded, stubby points. The star outline IS the head; one continuous fat bulge. Never sharp thin spikes, never a spiky hedgehog.
- BODY: hollow white inside, only the black outline — never filled black. The interior stays PLAIN: no circle, ring, spot, button, or belly marking of any kind. A small rounded lump tucked under the big head, with two stubby looping arms and two short stubby legs ending in tiny oval feet.
- FACE, grouped low-center of the head: two hollow donut eyes (open O rings — never solid dots), a tiny solid nose dot below and between them, two short cheek dashes. No mouth.
- PROPORTION: small, chubby, top-heavy. The head dominates. Never a tall empty body.
Match the reference for identity; change ONLY the arm/leg pose. Show emotion with small symbols near the head (?, !, sweat drop), never by altering the face. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Deadpan, charming but never cute. No real logos.

Any OTHER figures in the scene — a crowd, users, teams, opponents, people, agents, bystanders — must ALSO be drawn as Rice Chogs (same very thick marker outline, same plain hollow body, same chunky rounded star-head, same donut eyes), never as generic human silhouettes, stick figures, or icon-people. Keep them all clearly the same species.

Figure scale:
{Pick exactly ONE and state it here — (a) ONE main Rice Chog drawn clearly BIG, with every other Chog a clearly SMALLER mini-Chog; or (b) ALL Chogs drawn at the SAME small size as equal mini-Chogs, for a crowd or a group of peers. Never an ambiguous in-between size.}

Theme:
{illustration theme}

Structure type:
{Workflow / System slice / Before-after / Character state / Concept metaphor / Method layers / Map-route / Mini comic panels}

Core idea:
{the one thing this picture must express}

Composition:
{concrete scene: where Chog is, what it's doing, main objects, how information flows}

Suggested elements:
{element1} / {element2} / {element3} / {element4}

English handwritten labels:
{label1} / {label2} / {label3} / {label4} / {optional label5}

Color use:
Black for main line art and Rice Chog. Orange for main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or feedback/system state. Be shot-specific: name exactly which label or element takes each accent color, and say when a color isn't needed (e.g. "Red only on 'wait in line'. No blue needed").

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten English labels (each 1-3 words). Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean. Keep Rice Chog a very thick hollow marker outline — not solid black, not thin-lined, and with no marking inside the body. Keep the background flat white with no glow or wash, and all lettering hand-scrawled rather than typed.
```

## Image-edit prompts

Remove a top-left title:

```text
Edit the provided image. Remove only the handwritten title "{text to delete}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: character, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

Push the absurdity / recenter Chog:

```text
Regenerate this illustration with the same core meaning and simple layout, but make Rice Chog more central to the conceptual action. Chog should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, hollow marker outline, and not cute.
```

Pull the character back on-model:

```text
Edit the provided image. Redraw only Rice Chog so it matches the attached reference: a very THICK, bold, rounded marker outline of even weight everywhere (never thin pen lines), a hollow white body whose interior is PLAIN — no circle, ring, spot, button, or belly marking of any kind — a big chunky rounded star-head with ~9-10 thick blunt rounded points (not thin spikes) taking up most of the figure, hollow donut eyes (rings with white centres, not filled dots), small solid nose dot, two short thick cheek dashes, no mouth, a small chubby U-shaped body underneath, thick looping arms and short stubby looped legs. Keep the pose, composition, labels, and everything else exactly as they are.
```

Flatten a glowing or washed background:

```text
Edit the provided image. Make the background pure FLAT white: remove every glow, halo, aura, gradient, soft shadow, and colored wash bleeding out of the objects. Color must remain ONLY inside discrete drawn objects, with hard edges and no bleed. Preserve the character, labels, line work, composition, and aspect ratio exactly.
```

Redo typed-looking lettering:

```text
Edit the provided image. Redraw every label and annotation as hand-lettered doodle scrawl — loose, wobbly, uneven letter sizes with drifting baselines, drawn in the same marker and at the same stroke weight as the artwork. Keep the exact same words, positions, and colors. It must not look like a font or typeface.
```

Thicken lines that came out thin:

```text
Edit the provided image. Redraw all line work with a much thicker, bolder, rounded marker stroke of even weight — Rice Chog especially. Keep the same shapes, poses, labels, colors, and composition; only the line weight changes. No thin pen lines anywhere.
```
