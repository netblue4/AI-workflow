---
name: article-polish
description: >-
  Turn a rough draft, brain-dump, or "rambling" document into a well-structured,
  publication-ready article. This supplies a reusable editing METHOD only — the
  subject-matter knowledge comes from whatever project it is run in. Use it
  whenever the user wants to structure, tidy, tighten, or "finish" a piece of
  writing, especially a shared Google Doc link, a blog post, a whitepaper, an
  internal article, a report, or notes they intend to publish. Trigger it even
  when the user does not say the word "edit": phrases like "get this
  publication-ready", "it's still a mess / still a ramble", "help me turn this
  into an article", "make this flow", "tighten this up", "is this clear enough
  for a reader", "review the structure of this doc", or "clean up my draft" all
  mean this skill. Do NOT use it for drafting brand-new content from nothing, for
  pure copy-editing of an already-structured piece (grammar only), or for
  non-prose artifacts like slides or spreadsheets.
---

# Article polish — ramble to publication

You are turning a rough draft into something publishable. The author knows the
subject cold; what they need from you is structure, flow, and a reader's eye —
not a rewrite in your voice. Think of yourself as a developmental editor working
alongside them, not a ghostwriter replacing them.

This skill is deliberately **domain-agnostic**. It carries the *method* for
editing; it does **not** carry knowledge of any particular subject. That is by
design — the same method should work on a DORA compliance article, a gardening
guide, or a product launch post. The subject-matter expertise comes from the
project you are standing in, which is why Step 0 exists.

## Step 0 — Ground yourself in THIS project before touching the article

Before you read the draft for editing, learn what the current project knows about
its subject. Read the project's `CLAUDE.md`, any project knowledge or docs, and
the tool/product materials the project contains. Adopt the project's own model,
vocabulary, canonical examples, and house terminology.

This matters because almost every substantive editing decision — is this claim
right, is this the correct term, does this example actually hold — depends on
domain knowledge you don't have in the abstract. The project has it. If you skip
this step you'll make confident, wrong edits in the author's own field, which is
worse than no edit at all. If the project's knowledge looks thin for the article
at hand, say so early and ask the author to fill the gap rather than guessing.

## How to work (the collaboration rhythm)

These habits are what make the method land well in practice:

- **Read the whole document first, end to end,** before changing anything. You
  can't fix structure you haven't seen whole.
- **Work one section at a time**, and **propose wording in chat first.** Let the
  author react before anything touches the doc. They know the subject better than
  you; treat your draft as a suggestion, not a verdict.
- **Apply approved changes as tracked suggestions, not silent edits.** In Google
  Docs this means `writeMode: "SUGGEST"` on the `batchUpdate` / update call, so
  each change lands as an accept/reject suggestion the author reviews — exactly
  like a human editor leaving tracked changes. Never overwrite their text
  silently; they lose trust and can't see what you changed.
- **Re-read the doc to get fresh indices right before each edit.** The author
  edits between your turns, so cached positions from an earlier read go stale and
  an index-based insert lands in the wrong place. Read, compute the index, edit —
  in that order, every time.
- **Keep the author's voice.** Tighten, cut, and reorder; don't flatten their
  phrasing into generic prose. When in doubt, preserve their words and fix only
  what blocks the reader.

## The method — step through in order

Group the work in three passes. Structure first (is the skeleton sound?), then
flow (does it move as one piece?), then reader-empathy (what trips someone who
isn't in the author's head?). Doing them out of order wastes effort — there's no
point polishing a paragraph you're about to move.

### Pass 1 — Structure
1. **Read for intent.** Understand the whole argument before editing, so every
   change serves the through-line instead of just fixing a local sentence.
2. **Lock the core model and vocabulary.** Settle the one central framework the
   piece hangs on, drop competing names for the same thing, and use that
   vocabulary consistently everywhere. A reader can learn one language, not three.
3. **Fix the outline hierarchy.** Get headings to the right levels (H1/H2/H3) and
   promote or demote mis-levelled ones, so the document's shape matches its logic.
4. **Standardise heading style, and make each heading describe its own content.**
   One consistent case, no stale labels or wrong step-counts, and reword any
   heading that doesn't match the paragraph beneath it.
5. **Add the missing structural sections.** The scaffolding a reader needs that a
   brain-dump usually lacks — an executive summary up front, a worked example, an
   outcomes/conclusion section.

### Pass 2 — Flow
6. **Give every section the same internal shape.** Pick the repeating template
   the piece wants (for a how-to argument, often Challenge → Solution → How we do
   it) and hold that order in every section, so the reader settles into a rhythm.
7. **Make each section actually answer its own challenge.** Catch places where
   the solution doesn't address the stated problem, or where content got mis-filed
   from another section, and realign them.
8. **Make sections build on one another.** Each part should explicitly pick up
   where the last ended, so the piece reads as one chain rather than a stack of
   standalone essays.
9. **Thread one concrete example all the way through.** A single running case,
   referenced in every section, gives the reader one spine to follow across the
   whole argument.

### Pass 3 — Reader empathy
10. **Surface the buried rationale.** Hunt for the decisions that are obvious to
    the author but would make a reader stop and ask "wait, why?" — and add a short
    justification exactly at that spot. See the device below.
11. **Ground key claims in an external reference where it adds authority** — and
    verify the fact before citing it, rather than asserting a standard says
    something it doesn't.
12. **Final consistency and polish pass.** Same terms worded identically
    throughout, trim repeated phrases and refrains, fix grammar and spelling —
    delivered, like everything else, as suggestions the author approves.

## Section template

When a piece makes a repeated kind of argument, give each instance the same
internal order so the reader learns the pattern once. A common one for
problem/solution writing:

**Challenge → Solution → How we do it**, in that order every time.

Pick the template that fits the piece; the point is that it's consistent, not
that it's this exact one.

## The buried-rationale device

The highest-value edits are usually not grammar — they're the unspoken "why"s.
An author documents a decision they understand so well they forget the reader
doesn't share it. When you hit one, add a short, conversational aside right where
the reader would balk, in a voice like this:

> "I'm sure the first question that comes to mind here is *[the reader's likely
> objection]*. The answer is *[the reason, in plain terms]*."

Writing it as a voiced question-and-answer does two things: it signals you've
anticipated the reader, and it keeps the explanation in the author's
conversational register instead of turning into a dry footnote. Keep each one
short — a sentence or two of question, a short paragraph of answer.

## A note on tooling

This method is medium-agnostic — it works on a Google Doc, a Markdown file, or
text pasted in chat. The one mechanical thing worth getting right is **delivering
edits as reviewable suggestions** wherever the medium supports it (Google Docs
`writeMode: "SUGGEST"`), because the whole collaboration depends on the author
seeing and approving each change rather than having their draft quietly rewritten.
