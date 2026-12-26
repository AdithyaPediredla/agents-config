# Scientific Writing

> How to structure and draft papers, proposals, and technical prose.
> Companion to AGENTS.md and STYLE.md; treat it as part of the same instructions.
> On conflict, STYLE.md wins: it records my preferences, this file records craft.
> Mechanics (LaTeX, math, citations, .bib) live in LATEX.md.
> Distilled from Strunk & White, Freeman, Durand, Jarosz, and the CMU CI Lab
> guide. Sources at the end.
> Author: Adithya Pediredla, RISC Lab, Dartmouth College.

---

# Who Is Reading

Readers are not scholars with time on their hands. The community is a large,
crowded marketplace.

Readers fall into four tiers: glance at the title, skim the abstract, look at
the figures, read every word. The last tier matters most, but the paper must
still work for the other three. Someone reading in a hurry should get the main
points.

Area chairs must reject roughly three quarters of submissions, so they are
looking for a reason. The common ones: the authors do not deliver what they
promised, important references are missing, the results are too incremental,
the results are not believable, the paper is poorly written, there are
incorrect statements.

Assume readers know little about the specific problem and are often not native
English speakers. Favor clarity over elegance. Polish later, if at all.

---

# Before Drafting

Write a detailed outline first, one or two bullets per paragraph. That is the
right granularity to check the story and the information flow.

Make the figures next. Writing is easier, clearer, and tighter when there are
figures to point at.

Write the overview before the technical sections.

Do not start writing full paragraphs early. Do not start writing the paper
late: good writing is rewriting, and rewriting needs time away from the draft.

Expect the plan to change during writing. Sections get deleted, restored, and
deleted again. Understanding evolves as the text is written; that is the
process working, not failing.

---

# Structure

Adelson's four moves, in order:

1. State the problem, keeping the audience in mind. Say why they should care.
2. State briefly what the other solutions are, and why they are unsatisfactory.
   If they were satisfactory, the work would not be needed.
3. Explain the solution, compare it to the others, say why it is better.
4. At the end, cover related work applying similar techniques to other problems.

Default skeleton: introduction, related work, overview, one technical section
per contribution, results, discussion, acknowledgments.

One section per main contribution. This makes the novelty legible and stops
contributions from being buried inside plumbing.

---

# Introduction

The introduction is the most important section. It sets expectations, argues
that the problem matters, and hints at why the solution is smart.

Kajiya's test: make it easy for anyone to tell what the paper is about, what
problem it solves, why the problem is interesting, what is really new (and what
is not), and why it is neat. Do it up front.

By the end of the first paragraph, the reader should know the problem or the
solution.

Cover, in some order: high-level description of the approach, motivation for
the problem, alternative approaches, what is different here, and the key idea.

End the introduction with a contributions paragraph under a bold
**Contributions** heading. Reviewers use it to identify and praise the work.
Summarize contributions, not method components; many components are prior work.

Do not "grandmother": skip paragraphs establishing obvious background. Nobody
needs to be told that digital photography is widespread.

Explaining the main idea with a simple toy example is underused and effective.

---

# Related Work

Compare, do not enumerate. A laundry list of what each paper did is tedious and
wastes space. Focus on how each method relates to this work.

Separate competing work from orthogonal work. For an orthogonal category, one
sentence plus a survey citation is enough.

Do not be confrontational. Prefer "we build on" and "we extend" over listing
another method's flaws. Better still: "they focus on X while we address Y."
Note that "our method is an extension of X" can read as incremental; "we build
on" is safer.

Be thorough but respectful. Contexts differ, and the authors may be reviewing
this paper.

Call it "related work". It can be folded into the introduction if short.

---

# Overview

An overview is a high-level view of the technique. It is not a table of
contents. Never write "the paper is organized as follows", and never announce
that the paper will end with a conclusion.

A good overview makes the technical sections easier to read, because the reader
already knows how the parts fit and why each is needed. It removes the need for
forward references.

Half a column to half a page is the right length.

Pair it with a figure summarizing the technique. The overview figure must be
self-contained: a reader should appreciate the contribution from that figure
alone.

---

# Body

Motivate, do not describe. A purely descriptive style walks through steps
without saying why they are needed, and buries the novelty. Each time something
is introduced, say what challenge motivates it.

Be hierarchical in two ways. Tag ideas by importance, separating the genuinely
new from the plumbing. Present ideas at multiple levels of detail: the nutshell
version, then the details, then a short recap.

Redundancy is good. Say what you are about to say, say it, then summarize it.
Readers do not read linearly and often return to a paper for one specific point.

Distinguish the kinds of technical choice: which are the contribution, which are
forced by requirements, which are taste, which are the easiest thing that worked
and could be improved. Name a parameter and give its value when it changes what
the reader concludes.

Tell the story; leave minor details to the shared code. Seeds, tuned
hyperparameters, and simulation constants do not belong in the paper when the
code is released. Test: what would the reader learn from knowing this number?
If nothing, leave it out. Keep the conditions a claim depends on (for example,
"at 8 bits").

When a section exists only for completeness and uses well-known techniques, say
so.

Write a glossary of key terms while drafting, even if it never ships. It forces
precise, consistent definitions.

---

# Results

Results must support the claims. Be critical of your own results before
including them. Often only the authors can see why a given result is convincing.

If the paper claims to beat method X, a figure or a table showing that is
expected. Reviewers will not take it on the strength of the technical
description.

Compare against the logical straw man, and against the appropriate prior work.

Ablate. Show component 1 alone, component 2 alone, and both, for cost and for
benefit. This justifies each component and explains what it does.

Make it explicit when a figure shows a negative result or a result without the
method. A reader must never mistake a failure case of prior work for our output.

---

# Conclusion

Restate the case for the paper and summarize the contributions and the big
insight. Reflect on advantages and limitations of what was built. Do not rewrite
the introduction in past tense.

Do not write a wish-list "future work" section. It is a list of things that did
not work in time, and there is no partial credit for them; worse, it hands good
ideas to competitors. Ending on open challenges to be honest about limitations
is fine, and so is saying in general terms where the work may lead.

---

# Figures and Captions

Most readers skim. The figures and captions should carry the story on their own.

Captions must be self-contained and must tell the reader what to notice. Put
captions below figures and above tables.

Reference a figure early in the passage it illustrates, ideally in the first
sentence or two, so readers do not struggle through prose that a glance would
have resolved.

Label everything in a diagram or graph. With subfigures, put text under each
panel saying what it is. Never write "from left to right, top to bottom".

For before/after comparisons, before goes on the left.

Paper figures use a print-safe, colorblind-safe palette on a white background,
consistent with the colors used in the text and equations. The dark RISC Lab
palette in AGENTS.md is for slides and standalone plots, not for paper figures.

---

# Sentences

Omit needless words. Go through every paragraph, every sentence, every word and
ask whether it earns its place. Aggressive editing wins twice: more space for
the story, and easier reading.

One idea per sentence. A sentence carrying two ideas may sound better but costs
the reader more than it gives.

Prefer active voice and take responsibility: "we define L as the radiance", not
"L is defined as the radiance". Passive voice hides whether something happens by
magic or because the method does it.

Use "we" and "our" deliberately at the transition from prior work to the
approach. That is not the moment to be shy.

Use the positive form. Say what is, not what is not.

Use concrete, specific language. Definite over vague, specific over general.

Keep parallel constructions in parallel form.

Put statements in the affirmative and the emphatic word at the end of the
sentence.

Avoid:

- "note that", "it should be noted that": usually deletable
- "thus", "therefore", "hence": if the argument does not follow, these do not
  help, they only draw attention
- future tense
- "paradigm"; "framework" unless it genuinely is one
- unestablished acronyms
- parentheses and footnotes: if it matters, put it in the text; if not, delete it
- "our system" and "our software" in a paper that is not a systems paper
- "In this paper", except at the transition from prior work to the approach

Standardize terminology and keep nouns consistent within a passage. Introducing
"technique", "method", and "algorithm" for the same object makes the reader
work for nothing.

---

# Title

Informative beats catchy. Both is best.

A misleading title draws the wrong reviewers and sets the wrong expectations.

A quotable method name in the title pays off for years, because it is the name
people use when citing the work.

---

# Tone and Honesty

There are perceived pressures to oversell, hide drawbacks, and disparage other
work. Do not succumb. This is in both the short-term and long-term interest.

Write from a position of security, not competition.

Report what did not work and why, plainly. A reputation for reliable reporting
is worth more than any single paper.

Stating assumptions and limitations explicitly builds more reviewer trust than
overclaiming followed by a late disclaimer.

Treat the reader as a guest in your house. Anticipate what they will need next.

---

# Process

Have an outline about two months before a deadline and a full draft a month
before. Even a desperate project needs a draft 48 hours out.

Have a complete submission 24 hours early, TODOs and all, so the submission
system holds no surprises: account creation, abstract deadlines, representative
images, keywords.

Have non-authors read the draft. If nobody outside the author list has read it
24 hours before the deadline, that is a mistake.

In the last few hours: no TODOs, no author names in an anonymous submission,
spell checker run, captions proofread, backups current.

Start comprehensive and clear, then edit to shorten. Never sacrifice clarity for
brevity. Papers get rejected for being too short and unreproducible more often
than for being too long.

Rule of thumb: if the contributions have not started by the middle of page 3,
tighten.

---

# Early Drafts and Feedback

Early in a project, ask for feedback on scope and technical approach: is this
worth solving, is there a known better route, is the approach known to be flawed.

Later, ask for feedback on exposition: does an outsider understand the problem,
are they convinced it matters, are the contributions separable from known work,
do the demos showcase the contributions.

The earlier the draft, the more the introduction matters. A pre-submission with
an unwritten introduction cannot be usefully reviewed.

---

# Rebuttals

The goal is to clarify and reassure, not to win. Be polite and firm.

Clarify misunderstandings, commit to specific improvements, and demonstrate
that the feedback was taken seriously.

---

# Sources

- Strunk and White, *The Elements of Style*.
- Bill Freeman, *How to write a good paper*, CVPR tutorial, 2020.
  Local copy in `refs/`. Also <https://billf.mit.edu/talks/>
- Frédo Durand, *Notes on writing*.
  <https://people.csail.mit.edu/fredo/PUBLI/writing.pdf>
- Wojciech Jarosz, *Common mistakes in technical writing*.
  <https://cs.dartmouth.edu/~wjarosz/writing.md.html>
- CMU CI Lab (Ioannis Gkioulekas), *Writing suggestions and resources*.
  <https://github.com/cmu-ci-lab/writing>
- Jim Kajiya, *How to get your SIGGRAPH paper rejected*.
- Jonathan Shewchuk, *Three sins of authors in computer science and math*.
  <https://www.cs.cmu.edu/~jrs/sins.html>
- William Zinsser, *On Writing Well*.
