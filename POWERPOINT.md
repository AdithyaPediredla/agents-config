# PowerPoint Slides

> Rules for building and editing slide decks for me.
> Companion to AGENTS.md and STYLE.md; treat it as part of the same instructions.
> Author: Adithya Pediredla, RISC Lab, Dartmouth College.
> Distilled from the Visual Computing Seminar lecture 1 deck (September 2026).

---

# Tool and template

PowerPoint only (.pptx). Never Keynote, Beamer, Google Slides, or HTML slides.

Use my black template: the slide master from any recent deck in
`~/Dartmouth College Dropbox/Adithya Pediredla/AA-Presentations/` (for example
`2026LRCWorkshop/LRCWorkshop.pptx`). 16:9, 13.33 × 7.5 in, black background,
white body text, amber titles (FFC000), Calibri. Strip the slides and keep the
master and layouts. Do not invent a new theme.

Build new decks with python-pptx on that template. Once I have edited a deck
by hand, the .pptx is the source of truth: patch it in place, never rebuild
from the generator (a rebuild erases my edits). Back the file up first.

Render for QA through PowerPoint itself (AppleScript `save as PDF`), then
`pdftoppm`. LibreOffice is not installed. Write the PDF under a fresh filename
each time; PowerPoint serves a stale render if the name repeats.

---

# Titles

Every title is one line. Never let a title wrap. At 32 pt on this template
the limit is about 65 characters; shorten the sentence rather than the font.

Titles are message sentences (the so-what), sentence case.

---

# Layout

No empty space. If a slide has three bullets, spread them to fill the body
area: larger paragraph spacing, vertical centering. Do not leave the lower
half of a slide black.

Symmetry across parallel elements: cards on one slide carry the same number
of points; columns carry the same number of items; table headers fit on one
line each. If one card would need five points and the others four, merge or
cut to four.

Slide numbers on every slide, bottom right, small and grey. I know they are
noise; they let the audience ask about a slide by number.

Body text 20 pt or larger; card text 16 pt or larger. Minimum 12 pt for
credits and captions.

Images get a one-line credit at the bottom in grey (source, license).

---

# Content

No invented data unless I explicitly approve it for a teaching slide; then
say so in the speaker notes. Illustrative numbers must be internally
consistent (for example MSE consistent with PSNR).

Speaker notes on every slide, in my words from the dictation, not a summary.

Section-header slides use the template's Section Header layout (it sets the
title in capitals; leave that alone).
