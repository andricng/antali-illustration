# Antali Illustration

> Turn a judgment, a process, a state, or a metaphor in an English article into a white-background, hand-drawn picture that is absurd and still clean.
>
> 16:9 landscape | Xiaohei (小黑, "Little Black") | pure white line art | sparse red, orange, and blue English notes | Codex skill

Adapted from [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) by Ian.

---

## What this repository is

Antali Illustration is a Codex skill. It tells an AI agent how to draw inline illustrations for English articles, posts, blogs, Notion docs, and writing about methods.

The job is to find the moment where the reader's understanding turns, then turn one judgment, process, structure, state, or metaphor into one memorable 16:9 hand-drawn explanation.

The default character is Xiaohei: a solid-black figure with white-dot eyes, thin legs, and a blank expression. Xiaohei is an absurd worker who is seriously taking part in how the system runs.

In one line: **the agent should draw the one conceptual move the article is making.**

---

## Who it is for

A good fit if you:

- write in English and need illustrations in the body of the piece
- publish knowledge, methods, or AI-workflow writing
- want an abstract judgment drawn as a concrete metaphor
- want an illustration style that is lighter and stranger than a slide, and recognizable as your own
- produce content with Codex and want one visual language you can reuse

A poor fit if you want:

- commercial illustration, a brand key visual, or polished flat art
- a traditional slide infographic, a complex architecture diagram, or a formal flowchart
- a children's cartoon, a cute character brand, or a sticker style
- a long passage, a full explanation, or a whole lesson squeezed into one image
- a strictly editable vector source file

---

## What it produces

By default:

- 16:9 landscape illustrations for the body of a piece
- a shot list of 4 to 8 images for one article
- for each image: the subject, the core idea, the structure type, what Xiaohei is doing, and suggested short English labels
- final PNGs, saved in the workspace at `assets/<article-slug>-illustrations/`

Not produced by default:

- PPTX, PDF, or Keynote
- an editable SVG, HTML, or canvas figure
- a commercial poster or cover key visual
- an infographic made of long text

---

## Visual style

The skill keeps Ian's hand-drawn style:

- a pure white background, with no paper grain, beige, shadow, or gradient
- black hand-drawn line art, thin and slightly wobbly
- lots of white space, with the subject occupying about 40% to 60% of the frame
- sparse red, orange, and blue handwritten English notes
- one image, one core action, structure, state, or metaphor
- Xiaohei performs the core action
- absurd, inventive, and clean

---

## Examples

These pictures contain Chinese writing. They are style references only. Use them to judge line density, white space, how little color is used, and the way Xiaohei takes part. Do not copy their objects, their layouts, or their Chinese words. Invent a new metaphor from the article you are illustrating, and write short English labels.

### Two breakpoints

![Two breakpoints](examples/images/01-two-breakpoints.png)

### Sort by purpose

![Sort by purpose](examples/images/02-sort-by-purpose.png)

### One fish, many uses

![One fish, many uses](examples/images/03-one-fish-many-uses.png)

### The handoff path

![The handoff path](examples/images/04-handoff-path.png)

### The information well

![The information well](examples/images/05-information-well.png)

### The idea press

![The idea press](examples/images/06-idea-press.png)

### Content fermentation

![Content fermentation](examples/images/07-content-fermentation.png)

### The trust bridge

![The trust bridge](examples/images/08-trust-bridge.png)

---

## Install

Clone this repository:

```bash
git clone https://github.com/andricng/antali-illustration.git
cd antali-illustration
```

Copy the skill into the Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./antali-illustration "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Antali Illustration is adapted from Ian's original, [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations).

After it is installed, use it in Codex like this:

```text
Use $antali-illustration to design and generate 5 absurd Xiaohei illustrations for this English article.
```

---

## How to use

### Plan the illustrations only

```text
Use $antali-illustration. Do not generate images yet.
Read the article below and decide where an illustration would help. Produce a shot list of about 5.
For each image, write where it goes, the subject, the core idea, the structure type, what Xiaohei is doing, and the suggested English labels.

<paste the article here>
```

### Generate illustrations for an article

```text
Use $antali-illustration to make 4 absurd Xiaohei illustrations for the article below.
Requirements: 16:9 landscape, a pure white background, black hand-drawn line art, and sparse red, orange, and blue handwritten English notes.

<paste the article here>
```

### One image for a single idea

```text
Use $antali-illustration to make one inline illustration for this idea: "Trust is not something you shout. It is paved, one piece of evidence at a time."
The picture should be absurd but clean, and Xiaohei has to carry the core action.
```

### Remove a title or a wrong label

```text
Use $antali-illustration to edit this image. Remove the "Workflow" title from the top-left corner, and leave everything else as it is.
```

More examples are in [examples/prompts.md](examples/prompts.md).

---

## Workflow

The skill works like this:

1. Read the article, the Markdown, the Notion page, the screenshot, or the subject the user gave.
2. Pull out the core point, the turns in the argument, the structure of any process, and the passages a picture can carry.
3. Write a shot list first. Each image gets one anchor.
4. Choose one structure type for each image: Workflow, partial system, before and after, character states, conceptual metaphor, layered method, map or route, or a short comic sequence.
5. Invent a low-tech metaphor that is absurd and still holds.
6. Give the core action to Xiaohei.
7. Call the image model once per image.
8. Check the picture against the QA list: white background, white space, Xiaohei's action, short English labels, and a result that is a sketch on paper.
9. Save the final PNGs, and report what each one is for and where it lives.

---

## Repository layout

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── examples/
│   ├── images/
│   │   ├── 01-two-breakpoints.png
│   │   ├── 02-sort-by-purpose.png
│   │   └── ...
│   └── prompts.md
└── antali-illustration/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── examples/
    └── references/
        ├── style-dna.md
        ├── xiaohei-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

The folder to install into Codex is:

```text
antali-illustration/
```

The README, LICENSE, NOTICE, and examples at the root are the GitHub documentation. `examples/images/` is the short set shown above. `antali-illustration/assets/examples/` is the fuller set shipped inside the skill, for an occasional style check. Both sets contain Chinese handwriting, and both are style references only.

---

## Notes

- Shorter English labels are more stable.
- One core structure per image. Do not turn the article into a manual.
- Xiaohei has to carry the core action. If the picture still works with Xiaohei removed, Xiaohei was only decoration.
- Use the examples to calibrate line density, white space, color restraint, and how Xiaohei takes part. Do not copy the composition.
- Image models misspell words, invent labels, drift in style, and add extra titles. Check the result.
- If the English is badly wrong, cut the number of labels and generate again.

---

## Related projects

- [Ian Handdrawn PPT](https://github.com/helloianneo/ian-handdrawn-ppt) — a skill for Chinese hand-drawn, technical, slide-style page images
- [Awesome Claude Code Skills](https://github.com/helloianneo/awesome-claude-code-skills) — a curated collection of Claude Code skills, agents, and plugins
- [Obsidian + Claude AI Second Brain](https://github.com/helloianneo/obsidian-ai-second-brain) — a guide to a personal knowledge base in Obsidian with Claude

---

## About the author

**Ian (伊恩)** — Product designer / AI builder

More than ten thousand GitHub stars, and more than ten thousand Dribbble followers. He makes playful things with AI, and he explores AI and freedom.

- Website: [ianneo.xyz](https://www.ianneo.xyz)
- X/Twitter: [@ianneo_ai](https://x.com/ianneo_ai)
- GitHub: [helloianneo](https://github.com/helloianneo)
- Indie Builders community: [ianneo.xyz/ib](https://ianneo.xyz/ib)

To get in touch, add him on WeChat and say what it is about. The WeChat ID is `ianneoxyz`.

---

## License

MIT License. Copyright (c) 2026 Ian. See [LICENSE](LICENSE).

Adapted from Ian Xiaohei Illustrations by Ian. See [NOTICE.md](NOTICE.md).
