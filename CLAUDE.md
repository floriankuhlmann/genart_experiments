# CLAUDE.md — Generative Art Experiments

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

`genart_experiments` is a personal sandbox for generative art sketches and experiments. Each experiment is self-contained and explores visual output through code — procedural generation, simulations, mathematical patterns, noise, shaders, or creative coding in general.

There is no single "application" to build or maintain. The goal is rapid creative iteration and archiving of experiments.

---

## Repository Structure

```
genart_experiments/
├── CLAUDE.md               # This file
├── README.md               # Human-facing overview (optional)
├── experiments/            # One subdirectory per experiment
│   ├── 001_name/           # Numbered + named for easy sorting
│   │   ├── sketch.js       # Main sketch file (or main.py, etc.)
│   │   ├── README.md       # Short description of the experiment
│   │   └── output/         # Saved frames, screenshots, or videos
│   └── 002_name/
│       └── ...
├── shared/                 # Reusable utilities shared across experiments
│   ├── noise.js
│   ├── color.js
│   └── math_utils.py
└── tools/                  # Helper scripts (e.g. batch render, export)
```

> This structure is a convention, not yet enforced. Adapt as the project grows.

---

## Language & Framework Conventions

This repo may use multiple languages and frameworks depending on the experiment. Common choices:

| Use case              | Preferred tool                        |
|-----------------------|---------------------------------------|
| Browser-based sketches| [p5.js](https://p5js.org/)            |
| Python generative art | `matplotlib`, `cairo`, `PIL`/`Pillow` |
| Shaders / GPU art     | GLSL via [GLFW](https://www.glfw.org/) or WebGL |
| 3D / simulation       | `three.js` or `blender` Python API    |

**No single stack is mandated.** Each experiment folder may use a different language or framework. Document the choice in the experiment's own `README.md`.

---

## Starting a New Experiment

1. Create a new folder under `experiments/` with a zero-padded number and short name:
   ```
   experiments/003_perlin_flow/
   ```
2. Add a `README.md` inside with:
   - One-sentence description
   - Language / framework used
   - How to run it
3. Write the sketch. Keep it self-contained — avoid coupling to other experiments.
4. Commit when it produces something interesting, even if unfinished.

---

## Running Experiments

Since each experiment may have different dependencies, there is no single run command. Check the experiment's own `README.md`. Typical patterns:

```bash
# p5.js (open in browser)
open experiments/001_name/index.html

# Python sketch
cd experiments/002_name && python sketch.py

# Node.js canvas
cd experiments/003_name && node sketch.js
```

---

## Shared Utilities (`shared/`)

If a piece of logic is reused across two or more experiments, extract it to `shared/`. Keep utilities small, pure, and well-named. Do not create abstractions speculatively — only extract when there is an actual second consumer.

---

## Output Files

- Save interesting output (images, videos, GIFs) in `experiments/<name>/output/`.
- Large binary files (videos, high-res images) should be added to `.gitignore` or tracked with Git LFS.
- Prefer exporting at a standard resolution (e.g. 1080×1080 or 1920×1080) for consistency.

---

## Commits & Branching

- Commit early and often. A sketch that "almost works" is still worth committing.
- Use descriptive commit messages: `add 003_perlin_flow: initial Perlin noise field`.
- There is no enforced branching model. Feature branches are fine for larger experiments.
- Do not squash experimental commits — the history is part of the creative record.

---

## AI Assistant Guidelines

When working in this repository, follow these conventions:

1. **Prefer self-contained experiments.** Don't restructure unrelated folders when adding or modifying a single experiment.
2. **Don't install global dependencies** without noting them in the experiment's README.
3. **Avoid large binary files in commits** unless explicitly requested.
4. **Respect the numbering scheme** when creating new experiment folders.
5. **Read the experiment's README** before modifying its code — it may document intentional design choices.
6. **Do not create boilerplate** (test suites, CI pipelines, linters) unless asked. This is a creative sandbox, not a production codebase.
7. **Ask before refactoring shared utilities** — changes there affect multiple experiments.

---

## No Build System (Yet)

There is currently no Makefile, package.json at the root, or CI pipeline. If one is added in the future, update this section.

---

## License

Unless otherwise noted in an experiment folder, all code is for personal/educational use. Add a `LICENSE` file if you intend to publish or share externally.
