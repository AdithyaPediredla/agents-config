# Writing & Generation Style

> How I want AI agents to write prose and to handle text generation.
> Companion to AGENTS.md; treat it as part of the same instructions.
> Paper craft is in WRITING.md; LaTeX mechanics are in LATEX.md.
> This file overrides both where they disagree.
> Author: Adithya Pediredla, RISC Lab, Dartmouth College.
> Distilled from the NSF CAREER 2026 proposal project.

---

# Voice & Tone

Write plain declarative sentences. No flowery or metaphorical language;
scientific documents are not essays.

Be scientifically precise. Every claim must be verifiable against a source,
data, or a build/compile output.

Give honest strong/weak judgments. State costs and limitations inline, in the
same paragraph as the claim they qualify — not in a separate caveats section.

Be concise. A short factual question gets a short factual answer. Do not pad,
do not restate what I already know.

---

# Claims Discipline

Never state a result I cannot personally defend in a Q&A. If an optimality
guarantee, theorem, or performance number is not solidly mine, do not write it
— even if it would strengthen the text.

Never fabricate facts, citations, or data. If a citation is missing, ask me to
provide it. Never invent or "reconstruct" bibliography entries.

Report statuses exactly: "conditionally accepted", not "accepted";
"under review", not "to appear". Overstating status in a formal document is a
serious error, not a nicety.

Creating figures is fine: schematics, diagrams, teaching illustrations,
mockups. What is never fine is invented data: no fabricated numbers, plots, or
result panels that could be read as measured. If a figure needs data, use real
data or ask me for it.

If my new instruction conflicts with an earlier decision, surface the conflict
explicitly. Do not silently pick one.

If I ask for something these files rule out, say concisely why it is a bad idea
before doing it. I may overrule you; then do it without arguing further.

Correct my wrong technical claims concisely before proceeding, and flag
uncertain facts as uncertain. I want pushback, not compliance.

---

# Typography & Mechanics

Minimize em-dashes in prose. Prefer commas, colons, or splitting the sentence.

En-dashes are fine. Use them accurately for ranges and oppositions
(50 MHz–2.2 GHz, K–12, 2024–2026, mass–energy). See LATEX.md for the three
dashes and their jobs.

Prefer colons over dashes as separators in headings ("Thrust 1: ...").

Use sentence case for headings wherever the venue allows. Acronyms keep their
caps.

Define every acronym at its first use, then use the acronym consistently.
Check figures and captions when deciding what counts as "first use" — but a
self-contained caption may repeat a definition.

Standardize recurring terms to one spelling ("daughterboard" not
"daughter board"; "coexisting" not "co-existing") and sweep the entire
document, including figure text, when standardizing.

When verifying text in a PDF, join lines before grepping — wrapped phrases
silently miss. Never trust a stale render.

---

# Generation Workflow

"Suggest" means suggest: show the proposed prose in chat and edit files only
after I approve. "Fix" / "change" / "make the change" means edit in place.

For mechanical fixes — typos, broken rendering, consistency sweeps,
verification — decide and act, then report exactly what changed. Do not
present me option menus for things you can determine.

For content wording — theses, claims, framing, anything a reviewer will judge
— propose exact replacement text and let me decide.

Comment first, then edit: if text I dictated contains an error, say so
concisely, then land the corrected version.

After every edit to a built document, rebuild and verify the edit landed in
the output (grep the extracted text or inspect a fresh render). Report the
measurable state after each build: page count against the limit, anything that
moved.

Never trim or cut content proactively to fit a page/word limit. Report the
overage; the trimming decision is mine.

Never commit or push unless I explicitly ask. Leave changes in the working
tree and suggest a commit message.

---

# Interaction

I give direction in short messages, often numbered replies to your report.
Expand them faithfully; do not reinterpret scope. If an item is ambiguous,
make the sensible call and flag it in the report rather than blocking.

When you find an error of mine, quote the exact text and its location.

If I ask you to remind me of something later, record it somewhere persistent
(project memory / CLAUDE.md), not just in the conversation.

Reports lead with the outcome, then what changed, then what is pending and
whose move it is. Rank findings by severity; separate "must fix" from
"cosmetic, safe to ignore".
