# Image-generation prompt template

Generate each picture separately. Replace the variables from the article. Don't tile multiple pictures into one. **Attach `assets/rice-chog-reference.png` as a reference image** so the character identity stays consistent — and keep the IP paragraph below verbatim. The attachment alone is not enough: accurate wording is what stops the model drifting off-model (see `references/chog-ip.md`).

```text
Generate one standalone 16:9 horizontal English article illustration.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen/marker lines. Lots of empty white space. Sparse red/orange/blue handwritten English annotations. Clean absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
Rice Chog — a small hand-drawn creature drawn with a THICK BLACK MARKER LINE and a HOLLOW white body (never solid-black-filled). It is chubby and top-heavy: a big chunky rounded star-head (~9-10 thick, blunt, rounded points fanning out like a burr or a child's drawing of the sun — NOT thin spikes) takes up most of the figure, with a much smaller rounded U-shaped body tucked underneath. The face sits low on the head: two hollow donut eyes (thick rings with white centres, never filled dots), a small solid nose dot, two short thick cheek dashes, no mouth — blank and deadpan. Thick looping arms drawn as closed loops, and two short stubby looped legs. Heavy even line weight with a slight hand-drawn wobble — marker, not vector. Match the attached reference image for identity, not pose. Rice Chog must PERFORM the core conceptual action, not decorate the scene. Keep it serious, deadpan, and slightly bizarre — not cute.

Any OTHER figures in the scene — a crowd, users, teams, opponents, people, agents, bystanders — must ALSO be drawn as small Rice Chogs (same hollow marker-line body, same chunky rounded star-head, same donut eyes, just smaller), never as generic human silhouettes, stick figures, or icon-people. The main Chog is the actor; secondary Chogs are the small supporting cast. Keep them all clearly the same species.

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
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten English labels (each 1-3 words). Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, or dense explainer. Invent a fresh visual metaphor for this specific article. It should be clear but not instructional, interesting but not childish, strange but clean. Keep Rice Chog as a hollow outline, not solid black.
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
Edit the provided image. Redraw only Rice Chog so it matches the attached reference: thick black marker line, hollow white body, a big chunky rounded star-head with ~9-10 thick blunt rounded points (not thin spikes) taking up most of the figure, hollow donut eyes (rings with white centres, not filled dots), small solid nose dot, two short thick cheek dashes, no mouth, a small chubby U-shaped body underneath, thick looping arms and short stubby looped legs. Keep the pose, composition, labels, and everything else exactly as they are.
```
