---
name: technical-writer
description: Write clear, readable standalone technical documents that people actually read — proposals, RFCs, design and architecture docs, ADRs, postmortems, runbooks, READMEs, how-to guides, tutorials and reference docs. Use this skill when the user asks to write, draft, restructure or substantially improve such a document, turn an investigation or codebase exploration into a write-up, or document a system, even if they don't say "documentation". Not for code comments, docstrings, commit or PR messages, changelog entries, or short answers in chat.
---

# Technical writer

Good technical writing comes from deciding what you think before you write, and writing for a reader who doesn't share your context. The usual failure is the opposite: after a long investigation, every fact found ends up in the document, in the order it was discovered. This skill prevents that by separating research from writing and agreeing on the structure before any prose exists.

## Step 0: Size the job and pick the document type

**Size first.** The process scales with the job:

- **Light**: an edit to an existing doc, or a new doc under about a page (a small README, a short how-to, an ADR) that isn't built from an investigation. Light means:
  - No notes file, no outline approval, no reviewer panel.
  - The brief (Step 2) can stay in your head; state an assumption only if it could change the result.
  - Read only the part of the reference file you need, such as the type's shape. Use that shape as your outline, then do Steps 4 and 5.
  - An edit ends no longer than the original.
  - Check the result with the `references/review.md` §3–4 items that apply to what you changed.
  - For how-tos, tutorials and runbooks, run each command in a scratch environment if you safely can; otherwise list it as untested.
  - Deliver with one line on what changed, plus any untested steps.
- **Full**: any proposal, RFC or design doc (even a short one), a new multi-section doc, or anything built from an investigation. Do every step.

An **investigation** means you learned the facts yourself, by reading more than ~5 files, running commands, or digging through logs, tickets or past discussions, rather than taking them from the user.

If unsure, go light and say so in your reply; the user can ask for the full process.

**Then pick the type.** Different documents serve different needs. Read the matching reference file before outlining.

| The reader needs to… | Document | Read |
|---|---|---|
| Make a decision (approve a change, a rewrite, a direction) | Proposal, RFC, decision memo | `references/proposal.md` |
| Understand or review how a system is or will be built | Architecture / system design doc, ADR | `references/architecture.md` |
| Learn, do a task, look something up, or understand a concept | Tutorial, how-to, reference, explanation, README, migration guide | `references/diataxis.md` |
| Learn from an incident, or respond to one | Postmortem, runbook | `references/operational.md` |

A proposal that includes a new architecture uses both `proposal.md` (for the argument) and `architecture.md` (for the design and diagrams). If one request needs several user-facing docs (e.g. "document this service"), classify every planned page with `diataxis.md` first.

For full jobs, read `references/review.md` before the review step.

## Step 1: Separate research from writing (full jobs)

Write the facts to a `notes.md` file before writing the document. Put it in a scratch or temp location outside the repo, unless the user asks to keep it.

- One finding per line, with its source: file path and line, incident link, metric, command output, or `[user]` for facts the user gave you.
- Mark anything you haven't confirmed as `UNCERTAIN`.
- Keep findings free of interpretation. At the end, add a short **Conclusions** section: what you think the findings mean, each with a confidence level.

Then write the document **from the notes, not from memory of the investigation**.

## Step 2: Write the brief

Before outlining, pin down four things. Take them from the user's request and the conversation; if one is truly unknown and the user is present, ask once, otherwise assume and state the assumption at the top of your reply.

1. **Reader**: who reads it, and what they already know.
2. **Purpose**: the decision or action the doc should unlock.
3. **Out of scope**: what the reader does not need.
4. **Length budget**: the user's stated length wins ("short" means about 600 words for the main body). Otherwise use these defaults, and move detail beyond them to an appendix or a linked doc:

| Document | Default budget |
|---|---|
| Proposal, RFC (main body) | 2 pages, ~1,000 words |
| Design / architecture doc (main body) | 3–5 pages |
| ADR, how-to, README | 1 page |
| Postmortem | 1–2 pages |
| Tutorial, runbook | As long as the procedure needs; one procedure per page |
| Reference | Complete; no budget, but no repetition |

## Step 3: Agree on the outline before any prose

You build the outline yourself, because you have the context to judge what matters. The shape depends on the type:

- **Decision docs** (proposal, RFC, design doc, ADR): a pyramid. See `references/proposal.md` for the full method.
  1. **Governing thought**: the main point in one or two sentences. If you can't write it, you aren't ready to outline.
  2. **Key line**: 2–5 supporting points, each answering the reader's next "why?" or "how?". They must not overlap, and together must cover the decision.
  3. **Evidence**: under each point, the facts from `notes.md` that support it, with references.
  4. **Opening**: Situation → Complication → Question → Answer, in one paragraph.

  If the governing thought rests on an `UNCERTAIN` note, don't argue past it. Either make resolving it part of the ask (a spike, a pilot, a measurement first), or name the dependency in the opening paragraph.
- **User-facing docs** (tutorial, how-to, reference, explanation, README): the type's shape from `references/diataxis.md`. No governing thought or SCQA opening.
- **Postmortems and runbooks**: the template in `references/operational.md`.

For full jobs, show the outline to the user (one screen at most) and wait for approval when they are present. Restructuring an outline costs a minute; restructuring prose costs an hour. If the user isn't present, proceed and note the outline choices in your reply. Light jobs don't stop here.

**If exemplar docs exist** (e.g. `docs/exemplars/`, or files the user points to), read them before outlining and match their density, structure and tone, not their content.

## Step 4: Draft section by section

**Delegate long investigations.** If the investigation was long (you read more than ~20 files, or your context was compacted), hand the drafting to a fresh subagent that receives only `notes.md`, the brief, the approved outline and this skill. A writer that has seen everything tends to include everything; a writer that only sees curated notes has to choose. Without subagents, re-read `notes.md` and draft from it, not from memory.

Write each section to the agreed outline. Rules:

- **First sentence of every section is its point.** A reader skimming only first sentences should get the whole argument or task.
- **Prose carries reasoning.** Connect claims with explicit links: *because*, *so*, *which means*. If you can't write the connecting word, the argument has a gap; go back to the notes.
- **Uncertain stays uncertain.** Anything marked `UNCERTAIN` in the notes is verified, hedged ("we believe", "not yet measured"), or left out; never stated flatly.
- **Bullets only for genuinely parallel items** (a list of asks, a set of non-goals). Never bullets as a substitute for reasoning.
- **Tables for comparing items on the same attributes** (options, before/after, incidents).
- **One diagram per idea that has a shape** (flow, architecture, timeline). See `references/architecture.md`.
- **Specifics, not adjectives**: numbers with units, names, dates, file paths. "Slow" means nothing; "6 weeks vs 2 weeks for similar work" means something.
- **Plain style**: sentences under ~25 words, paragraphs of at most 3–4 sentences, plain words. No metaphor or flourish in place of direct statement. No filler ("It's worth noting", "In today's fast-paced", "This document outlines…", "In conclusion").
- **Headings fit the type.** In decision docs and explanations, headings state claims, not topics: "A rewrite beats a refactor", not "Options analysis"; reading only the headings should give the argument. In how-tos and tutorials, headings name the step ("Install the CLI"); in reference, they name the thing looked up (`POST /invoices`).

## Step 5: Cut

Make one pass whose only job is removal. For each paragraph ask: does this reader need it to make the decision or do the task? If not, delete it or move it to an appendix. The pass is done when the doc fits the length budget and every remaining paragraph passes that question. In reference docs, cut repetition and opinion, never coverage.

## Step 6: Review (full jobs)

Follow `references/review.md`: run the reviewer panel, verify every factual claim against its source, then fix what the review finds. Fix structure before sentences. Fixes add text, so re-check the length budget afterwards and cut again if you're over. Stop after two review rounds; anything still unresolved becomes an open question in your delivery note.

Light jobs: see Step 0.

## Step 7: Deliver

Hand over the document with a short note: what it argues or enables, any assumptions and open questions the user should check, and any steps or commands you couldn't test. Don't recap the content.
