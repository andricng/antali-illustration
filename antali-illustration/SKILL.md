---
name: antali-illustration
description: "Draw Ian-style inline illustrations for English writing. Use when someone asks for an absurd, hand-drawn, or Xiaohei article illustration, a shot list, illustration advice, or an edit such as removing a title, for an English article, post, blog, Notion doc, workflow note, method, process, structure, state, metaphor, or point of view. Defaults to the Xiaohei character, a pure white background, black hand-drawn line art, sparse red, orange, and blue English labels, and a look that is clean and spare but freewheeling."
---

# Antali Illustration

## What this skill is for

Design and generate 16:9 landscape illustrations for English articles, posts, blogs, and Notion docs. The aim is a hand-drawn explanation of one key judgment, process, structure, state, or metaphor. The picture should be clean, absurd, inventive, and readable, and it should not turn into a manual.

The default character is Xiaohei (小黑, "Little Black"): solid black, white-dot eyes, thin legs, a blank expression, seriously doing something absurd that still makes sense. Xiaohei has to perform the core action in the frame. Standing beside the idea as decoration is a failed picture.

## Read these references first

Read only what the task needs. Do not load all of them at once.

- `references/style-dna.md`: style DNA, color, lettering, and hard limits.
- `references/xiaohei-ip.md`: Xiaohei's body, temperament, actions, and hard limits.
- `references/composition-patterns.md`: structure types, how to invent a metaphor, and the rule against copying old pictures.
- `references/prompt-template.md`: the prompt template for a single image.
- `references/qa-checklist.md`: what to check after generation, and how to iterate.
- `assets/examples/`: occasional visual calibration only. Keep these out of the default generation path. Do not copy their compositions, objects, or labels. The files contain Chinese writing and are style references only.

## Workflow

### 1. Read the piece

Read the draft, link, Notion page, Markdown file, or screenshot the user provided. Extract:

- the core point
- the paragraphs where the reader's understanding turns
- the passages a picture would explain
- the passages that should stay as words

Do not illustrate evenly. Choose anchors, for example: a core judgment, two breakpoints, an input-output loop, a split, a before-and-after, one source used many ways, a handoff path, a common pitfall, a shift in someone's state.

### 2. Plan before drawing

When the user asks where illustrations should go, or how to illustrate the piece, reply with a shot list first. For each image, write:

- which paragraph it follows
- the subject
- the core idea
- the structure type
- what Xiaohei is doing
- suggested elements
- suggested short English labels

Default to 4 to 8 images. A very short piece needs 1 to 3. Even a long piece should rarely go past 9. Stop when the piece is covered. Do not turn it into a picture book.

### 3. Generate one image at a time

When the user clearly asks you to generate, output, or make the pictures, do not stop to ask for confirmation. Call the built-in `image_gen` once per image. Do not collage several images into one frame.

Each image explains one core structure. The prompt must include:

- a 16:9 landscape illustration for an English article
- a pure white background
- black hand-drawn line art
- sparse red, orange, and blue handwritten English labels
- lots of white space
- Xiaohei performing the core action
- a ban on PowerPoint, commercial illustration, cute or childish art, complex architecture, and a type title in the top-left corner

Do not recopy past examples. The examples only show how dense the lines should be and how Xiaohei takes part. Do not reuse known scenes such as a conveyor with two breaks, Xiaohei pulling a judgment lever inside a content machine, Xiaohei as a funnel sorting traffic, trust, and conversion, Xiaohei slicing a source fish, a stamp toolbox, or a path of common pitfalls, unless the user explicitly asks for that picture. Invent a strange metaphor that still holds, from the article in front of you.

Labels on the image are short English. Do not letter Chinese onto the image, and do not letter the name Xiaohei onto it.

### 4. Check, then iterate

After each image, check `references/qa-checklist.md`. Prefer a regeneration or a local edit when:

- Xiaohei is only decoration
- the frame is crowded
- it looks like a flowchart or a PowerPoint slide
- there is too much English, or the words are badly misspelled
- the top-left corner says something like "Common pitfalls", "Workflow", or "System architecture"
- the drawing is cute, childish, or stiff
- the background is not clean white

### 5. Save and hand off

When the user is working inside a workspace, copy the final images to:

```text
assets/<article-slug>-illustrations/
```

Name them in order:

```text
01-topic-name.png
02-topic-name.png
```

Keep the original generated files. Do not overwrite an existing asset unless the user explicitly asks for a replacement.

## How to report the work

Keep the plan short and specific. After generation, report:

- how many images were made
- what each image is for
- where it was saved
- which images are the strongest, and which are optional

Do not lecture on the style. Let the pictures carry it.
