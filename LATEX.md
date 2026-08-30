# LaTeX and Typesetting Mechanics

> Mechanical rules for LaTeX, math, figures, citations, and .bib files.
> Companion to AGENTS.md and STYLE.md; treat it as part of the same instructions.
> On conflict, STYLE.md wins. AGENTS.md's LaTeX safety rules (never touch
> \label / \cite keys, minimal edits, no unrequested rewrites) still apply and
> come first: this file governs new or corrected text, not silent sweeps.
> Content craft lives in WRITING.md.
> Distilled from Jarosz and the CMU CI Lab guide. Sources at the end.
> Author: Adithya Pediredla, RISC Lab, Dartmouth College.

---

# Dashes and Hyphens

Three dashes, three jobs:

- hyphen `-`: inter-word, e.g. "non-negligible"
- en-dash `--`: ranges and oppositions, e.g. `pages 17--30`, `mass--energy`
- em-dash `---`: parenthetical breaks

Per STYLE.md, minimize em-dashes in prose: prefer a comma, a colon, or two
sentences. En-dashes are fine and should be used correctly wherever a range or
opposition appears.

Hyphenate compound adjectives before a noun: "computer-aided design",
"single-scattering component". Test: without the hyphen, each descriptive word
should make sense alone with the noun; if not, hyphenate.

Do not hyphenate after adverbs: "physically based rendering", "very forward
scattering".

Context decides. "a strong single-scattering component" takes a hyphen;
"strong single scattering" does not.

---

# Words and Abbreviations

Prefer English to Latin. "for example" over "e.g.", "that is" over "i.e.",
"and so on" over "etc.", "compare" over "cf." The one convention worth keeping
is "et al."

If Latin is used, typeset it correctly and never italicize it:
`et al.` (period only after "al"), `e.g.,` and `i.e.,` (periods after both
letters, comma after), `etc.` (period after "c"). Never end an "e.g." list
with "etc."

Capitalize only proper nouns. Not "computer graphics", not "neural radiance
fields"; yes "Gaussian", yes the initialisms "NeRF" and "BRDF".

Define every initialism at first use. Avoid initialisms in the abstract; if one
is unavoidable, define it there and again at first use in the body.

"few" means "only a few" and stresses scarcity; "a few" means "some" and
stresses existence.

Place "only", "also", and "just" immediately next to what they quantify. Moving
"only" can invert the meaning of a sentence.

Put shared content before a fork: "applies to research in both academia and
industry", not "applies to both research in academia and industry".

Restrictive clauses take "that" and no comma. Non-restrictive clauses take
"which" or "who" and commas. If dropping the clause leaves a sentence that
stands alone, it is non-restrictive.

Never leave "this", "these", "that", "those" bare. Follow them with a noun that
has already been introduced.

Replace "while" with "even though" and "since" with "as", unless the meaning is
genuinely temporal.

Name notation when using it in prose: "the radiance $L$ at point $x$", not
"$L$ at $x$".

Do not instruct the reader. "We refer to Section 3", not "See Section 3". Drop
"note that" entirely where possible.

No diaereses: "naive", not "naïve". Names are the exception.

Footnotes and quotation marks go after punctuation.

---

# Math

Use `align` as the default display environment; it is a superset of `equation`.
Learn `cases`.

Number every equation. Discussing "the right-hand side of Equation 13" is worth
the numbers.

Equations are parts of sentences. Punctuate before a display with a comma or
colon, and after with a period or comma. Never leave a dangling equation.

Define macros with descriptive names for all repeated notation. Changing
notation later must be a one-line edit, not a search-and-replace hunt.

Define every variable, function, and symbol at first use, with both the notation
and an English description: "the point $\boldsymbol{x} \in \mathbb{R}^3$ is the
location of ...".

Letters in math mode are separate variables. Use `\textit` for a multi-letter
variable, `\DeclareMathOperator{\xxx}{xxx}` for a custom function, `\text{}` for
a phrase inside a display, and `\mathrm` for abbreviations in sub/superscripts
(`L_\mathrm{max}`), dimensionless numbers (`\mathrm{Re}`), and infinitesimals
(`\mathrm{d}x`).

For bold vectors and matrices, prefer `\boldsymbol` (or `bm`). Avoid `\mathbf`:
it renders proper bold but strips italics, which breaks the convention that
variables are italic. This supersedes the `\mathbf` guidance in AGENTS.md.
Use `\mathcal` for operators and sets. Follow the document's existing
convention if it already has one.

Distinguish `=`, `\equiv` (definition, including introducing notation), and
`\coloneqq` (assignment). Use them consistently.

Typeset negative numbers in math mode: `$-1$`, never `-1`.

Use `\dots`, not `\ldots` or `\cdots`.

Use `\langle` and `\rangle` for angle brackets, never `<` and `>`.

Size delimiters properly: `\left(...\right)`, or the manual `\bigl`, `\Bigl`,
`\biggl`, `\Biggl` when a block spans lines.

Use `siunitx` for units. Units are upright, with a space before them; `\qty`
handles this.

Consider `\nicefrac` (package `nicefrac`) for inline fractions and `\sfrac`
(package `xfrac`) for nested ones.

---

# Figures and Tables

Size graphics with `\columnwidth` (single column) or `\textwidth` (double), and
avoid excess white space at the sides.

Use vector graphics with real text, never rasterized text. Set the figure canvas
width to the target column width in the drawing tool, and match the caption's
font family and size, rather than scaling with `[width=...]`.

Place floats at the top or bottom of a page, not both in one column with text
sandwiched between. Avoid pages that are almost entirely figures. Keep floats
near the text that describes them, and do a placement pass once the text is
final.

Every float gets a caption: below a figure, above a table. In `acmart`, also
provide `\Description` for screen readers.

Use one consistent, perceptually uniform, colorblind-safe palette across
figures, tables, equations, and text. It must hold up in grayscale.

Use `wrapfigure` for small explanatory visuals, wrapped in its own
`\newcommand` so it can be moved easily.

Tables: `booktabs` with `\toprule`, `\midrule`, `\bottomrule`, never `\hline`.
Vertical rules are almost always a mistake. `tabularx` for sizing and wrapping.

---

# Citations

Never use a parenthetical citation as a noun. Write "as Gkioulekas et al.
[2023] explain", not "as explained by [Gkioulekas et al. 2023]". Test: removing
every parenthetical citation must leave grammatical sentences.

Use a non-breaking space before a citation: `path tracing~\cite{Kajiya:86}`.

Use `\citet` for textual and `\citep` for parenthetical citations, with
`\citeauthor` and `\citeyear` as needed; `\textcite` with biblatex. These pull
author data from the .bib file and handle "et al." automatically.

Merge multiple citations into one command: `\cite{key1,key2}`.

---

# Bibliography

Check every entry copied from a digital library. They are routinely wrong.

Page ranges take en-dashes: `pages = {195--200}`.

DOIs carry the number only: `doi = {10.1145/1964179.1964185}`.

Do not force capitalization with `{{Title}}`. The bib style decides case.
Protect only what must stay capitalized, wrapping the whole word:
`{GPU}`, `{Catmull}-{Clark}`, not `{C}atmull-{C}lark`.

Separate authors and editors with "and", never commas.

Include full first and last names, not initials.

Check for duplicate entries for the same paper; LaTeX cannot detect them.

Be consistent in venue and publisher names across entries, and learn the
publication history of the venues that matter. EGSR became a CGF special issue
in 2008; SIGGRAPH, Eurographics, CVPR, and ICCV all have similar breaks.

---

# Cross-References

Use a consistent three-letter prefix scheme: `sec:`, `fig:`, `equ:`, `tab:`,
`alg:`, `enu:`, `the:`, `pro:`, `def:`, `lem:`.

Pick abbreviated ("Fig. 10", "Eq. (2)") or spelled-out ("Figure 10",
"Equation (2)") and hold to it, unless the template dictates.

Capitalize the word in a reference ("in Section 3") but not in generic prose
("in the next section"). Reference "Section 3.2", never "Subsection 3.2".

Use `\eqref` for equations and `\ref` for everything else, or `\cref` from
`cleveref` everywhere (`\Cref` at sentence start).

---

# Project Structure

One git repository per paper. Pick a short identifier and use it for the root
`.tex`, the macro `.sty`, and the `.bib`.

Keep graphics in a `figures/` subfolder.

Split the document into one file per major section and pull them in with
`\input`. Mark the root file with `%!TEX root = paper.tex`.

Include a Makefile so the document builds outside an editor, and a `.gitignore`
covering LaTeX build output. Never commit `.aux`, `.bbl`, `.blg`, `.log`,
`.out`, `.fls`, `.fdb_latexmk`, `.synctex.gz`, or the generated PDF.

Use soft wrapping, never hard wrapping. One sentence per line is acceptable and
makes diffs and merges cleaner.

Define per-author comment macros in the macro file, with a switch to disable
them before submission.

Rarely go deeper than subsections. Use `\paragraph` for finer structure. Never
follow a `\section` immediately with a `\subsection`; add a lead-in paragraph
or drop the subsection.

Wrap block environments with `%` comment lines so blank lines do not introduce
unintended paragraph breaks:

```tex
The equation
%
\begin{align}
y &= x^2,
\end{align}
%
is simple to solve.
```

---

# Packages

- `booktabs`, `tabularx`: tables
- `cleveref`: `\cref` intelligent cross-references
- `siunitx`: units
- `microtype`: typography, and it shortens the paper slightly
- `xspace`: macros that handle trailing spaces and punctuation
- `enumitem` with the `inline` option: `enumerate*` for inline lists
- `nicefrac`, `xfrac`: fractions
- `hyperref`: PDF metadata, camera-ready only, never under anonymous review
- `pdfcomment`: PDF annotations for co-authors

The CMU CI Lab repository packages most of this as `cirl.sty` plus
`mathdefs`, `algodefs`, `colordefs` (colorblind-safe palettes), and `boxdefs`,
with per-venue template repositories.

---

# Before Submitting

Build from the command line with a standard TeX Live installation, not only in
the editor. Overleaf and some editors hide errors.

Enable line numbering in review versions. Reviewers need to point at lines, and
some venues desk-reject without it.

Use the current year's template and bib style files.

Compress the final PDF losslessly.

Set PDF metadata only for camera-ready, never for anonymous submissions.

---

# Sources

- Wojciech Jarosz, *Common mistakes in technical writing*.
  <https://cs.dartmouth.edu/~wjarosz/writing.md.html>
- CMU CI Lab (Ioannis Gkioulekas), *Writing suggestions and resources*.
  <https://github.com/cmu-ci-lab/writing>
- John Owens, *Common errors in technical writing* and *in bibliographies*.
  <https://www.ece.ucdavis.edu/~jowens/commonerrors.html>
- Dimitri Bertsekas, *Ten simple rules for mathematical writing*.
  <https://www.mit.edu/~dimitrib/Ten_Rules.html>
