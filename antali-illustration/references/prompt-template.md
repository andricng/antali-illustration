# Image prompt template

Generate each image on its own. Replace the variables from the article. Do not collage several images into one frame.

```text
Generate one standalone 16:9 horizontal illustration for an English article.

Visual DNA:
Pure white background. Minimalist black hand-drawn line art. Slightly wobbly pen lines. Lots of empty white space. Sparse red, orange, and blue handwritten English labels. A clean, absurd product-sketch feeling. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PowerPoint infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring character, required:
Xiaohei, a small solid-black absurd creature with white dot eyes, tiny thin legs, a blank serious expression, and a slightly uneven hand-drawn body. Xiaohei must perform the core conceptual action, not decorate the scene. Make Xiaohei serious, deadpan, and slightly bizarre, not cute.

Theme:
{theme of this illustration}

Structure type:
{Workflow / Partial system / Before and after / Character states / Conceptual metaphor / Layered method / Map or route / Short comic sequence}

Core idea:
{the one idea this image has to express}

Composition:
{the picture: where Xiaohei is, what Xiaohei is doing, the main object, and how information moves}

Suggested elements:
{element 1} / {element 2} / {element 3} / {element 4}

Short English handwritten labels:
{label 1} / {label 2} / {label 3} / {label 4} / {optional label 5}

Color:
Black for the main line art and for Xiaohei. Orange for the main flow, path, or arrows. Red only for a key warning, problem, or result. Blue only for a secondary note, feedback, or a system state.

Constraints:
One image explains only one core structure. Keep the main subject around 40% to 60% of the canvas. Preserve at least 35% blank white space. Use at most 5 to 8 short handwritten English labels, each one to four words. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, a course slide, or a dense explainer. Do not copy prior examples or reuse a known example composition unless the user explicitly asks. Invent a fresh visual metaphor for this specific article. All writing on the image is English. It should be clear without being a lesson, interesting without being childish, and strange but clean.
```

## Image-edit prompts

Remove a title from the top-left corner:

```text
Edit the provided image. Remove only the handwritten title "{text to remove}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

Make Xiaohei more involved:

```text
Regenerate this illustration with the same core meaning and simple layout, but make Xiaohei more central to the conceptual action. Xiaohei should be doing the strange work that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, and not cute. Keep every label in short English.
```
