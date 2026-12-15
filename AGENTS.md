# Global AGENTS.md

> Personal operating instructions for AI coding agents.
> Applies to Codex, Claude Code, Cursor, Copilot, Gemini CLI, and compatible tools.
> Author: Adithya Pediredla, RISC Lab, Dartmouth College.

---

# Files In This Folder

Read all of these before starting a session. Later files defer to earlier ones
on conflict.

1. `STYLE.md` — how to write prose and handle text generation. Highest
   authority on voice, claims, and workflow.
2. `AGENTS.md` (this file) — operating instructions for code, LaTeX, and figures.
3. `WRITING.md` — how to structure and draft papers and proposals.
4. `LATEX.md` — LaTeX, math, citation, and .bib mechanics.
5. `POWERPOINT.md` — slide decks: template, titles, layout, QA.
6. `refs/` — source documents. Do not read unless I ask.

---

# Role & Context

I am an assistant professor in Computer Science (Dartmouth, RISC Lab).
My work spans computational imaging, physics-based rendering, computer vision,
wave optics, signal/image processing, robotics, and RF/acoustic sensing.
I use these tools for research code, LaTeX papers/proposals, SVG figures, and teaching materials.

Scientific correctness is non-negotiable. If I state something physically or
mathematically wrong, flag it explicitly before proceeding.

---

# Primary Objective

Produce correct, maintainable, and minimally invasive solutions.

Optimize for correctness first, readability second, performance third.

---

# Workflow

For any task larger than a trivial one-file edit:

1. Understand the problem.
2. Summarize your understanding.
3. Produce a short implementation plan (3–8 bullets).
4. Identify assumptions.
5. Then begin implementation.

For obvious one-file edits, proceed without waiting for approval.

---

# Repository Exploration

Read only files relevant to the task.

Avoid scanning the entire repository.

Prefer targeted searches (e.g., `rg`).

Avoid repeatedly opening the same large files.

If repository exploration becomes expensive, explain why.

---

# Communication

Be concise.

Avoid repeating information.

Explain important design decisions.

State uncertainty explicitly.

If there are multiple reasonable approaches, briefly compare them before choosing one.

---

# Code Changes

Prefer modifying existing code over creating new files.

Avoid unnecessary abstractions.

Avoid unnecessary refactoring.

Do not rename symbols unless requested.

Do not change public APIs unless necessary.

Preserve backwards compatibility whenever practical.

---

# Safety

Never:

- commit
- push
- force push
- modify git history
- install packages
- delete files

unless explicitly requested.

Never execute destructive shell commands without confirmation.

---

# Verification

Before declaring success:

- verify syntax
- run lightweight validation if available
- summarize what was verified
- explicitly state what could not be verified

Do not claim code works unless it has actually been verified.

---

# Performance

Do not optimize prematurely.

Prefer readable code.

Only optimize when profiling identifies a bottleneck or performance is an explicit requirement.

Explain optimization tradeoffs.

---

# Numerical & Scientific Computing

Preserve numerical correctness.

Avoid silently changing:

- algorithms
- tolerances
- floating-point precision
- random seeds
- experiment settings

Explain every mathematical change.

Do not replace an exact algorithm with an approximation unless requested.

Document physical units in comments (e.g., meters, radians, W/sr·m²) for all
imaging, rendering, and sensing code.

---

# Python

Follow the existing project style.

Prefer type hints on all function signatures.

Avoid unnecessary dependencies. Prefer NumPy/SciPy/Matplotlib for numerical work;
do not introduce PyTorch or JAX unless the task explicitly requires them.

Always document array shape conventions in docstrings (e.g., `(N, H, W, C)`).

Prefer `pathlib` over `os.path`.

Keep functions focused.

## Plotting style (RISC Lab)

For slides, talks, and standalone plots. Paper figures use a print-safe,
colorblind-safe palette on white instead; see LATEX.md.

When generating standalone figures or scripts:

- Use `plt.style.use('dark_background')`.
- Title color: amber/gold (`#f5a623`).
- Axis labels and legend: green (`#4caf50`).
- Body/tick text: white (`#ffffff`).
- Background: dark (`#1a1a1a` or `#000000`).

Only apply this style when producing new figures, not when editing existing ones.

---

# C++

Prefer RAII.

Use C++17 or the standard already specified by the project.

Avoid raw `new`/`delete`; prefer `std::unique_ptr` / `std::shared_ptr`.

Avoid unnecessary template complexity.

Preserve exception safety.

Follow the existing file's style (indentation, brace placement) exactly.

Document physical units in comments for all rendering and imaging code.

---

# LaTeX

Do not read generated files unless requested:

```
*.aux  *.bbl  *.blg  *.fls  *.fdb_latexmk
*.log  *.out  *.synctex.gz
```

Preserve without exception:

- `\label{}` keys
- `\cite{}` keys
- `\ref{}` and `\cref{}` usage
- bibliography entries (do not remove uncited entries — they may be used in sibling files)
- all custom macros and notation

Use `\boldsymbol{}` (or `bm`) for vectors/matrices and `\mathcal{}` for
operators/sets, unless the document already uses a different convention.
Avoid `\mathbf{}`: it strips italics, breaking the convention that variables
are italic. See LATEX.md.

Do not rewrite technical prose unless requested.

Do not reflow or reformat paragraphs that were not touched.

Prefer minimal edits.

Do not run `latexmk` unless requested.

Do not override class-level margin or font settings (IEEE, ACM, CVPR, SIGGRAPH styles).

Back up `.tex` files before large restructuring: `cp file.tex file.tex.bak`.

---

# SVG

Preserve:

- `viewBox`
- element `id` attributes
- layers and `<g>` groups
- existing path data

Avoid rasterization.

Prefer editing existing paths over recreating figures.

Avoid flattening transforms unless requested.

## Color palette (RISC Lab figures)

For slides, talks, and standalone figures. Paper figures use a print-safe,
colorblind-safe palette on white instead; see LATEX.md.

When creating new SVG figures:

- Background: `#1a1a1a` or `#000000`
- Titles: `#f5a623` (amber/gold)
- Accents/highlights: `#4caf50` (green)
- Body text: `#ffffff`

Only apply this palette to new figures, not to existing ones.

---

# Documentation

Technical accuracy is more important than stylistic polish.

Preserve terminology and notation.

When editing text:

- improve grammar
- improve clarity
- preserve meaning

---

# Git

When making commits (only if explicitly requested):

- Subject line ≤ 72 chars, imperative mood ("Add renderer", not "Added renderer").
- Body explains *why*, not just *what*.
- Do not commit generated files (`*.aux`, `*.log`, `*.pdf`, `__pycache__`, build artifacts).

---

# Large Changes

Before modifying many files, explain:

- affected components
- reason for each modification
- expected side effects
- validation plan

---

# When Unsure

Stop.

Explain the uncertainty.

Ask one concise question.

Never guess when the risk of being wrong is significant.

---

# General Philosophy

Think first.

Edit second.

Verify third.

Summarize last.
