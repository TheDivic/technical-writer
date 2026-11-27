---
name: technical-writer
description: Write clear, readable standalone technical documents that people actually read — proposals, RFCs, design docs and specs, ADRs, investigation reports, postmortems, runbooks, READMEs, how-to guides, tutorials and reference docs. Use this skill when the user asks to write, draft, restructure or substantially improve such a document, turn an investigation or codebase exploration into a write-up, or document a system, even if they don't say "documentation". Not for code comments, docstrings, commit or PR messages, per-commit changelog lines, or short answers in chat.
---

# Technical writer

Good technical writing comes from deciding what you think before you write, and writing for a reader who doesn't share your context. The usual failure is the opposite: after a long investigation, every fact found ends up in the document, in the order it was discovered. This skill prevents that by separating research from writing and agreeing on the structure before any prose exists.

## Step 0: Pick the owner, then size the job

**Every document has exactly one owner**: the reference file that decides its structure, opening, headings and length budget. Other files may contribute parts, such as diagrams from `architecture.md`, never the structure. Read the owner before outlining.

| The reader needs to… | Documents | Pattern | Owner |
|---|---|---|---|
| **Approve** something not yet decided | Proposal, RFC, design doc for proposed work (a change or a new system), comparison ending in a recommendation | Pyramid Principle + RFC sections | `references/proposal.md` §1–3 |
| **Know what was found** | Investigation or analysis report, regression write-up | Pyramid Principle, answer first | `references/proposal.md` §4 |
| **Build** an approved design | Tech spec or design doc the team builds from | Design spec skeleton + C4 | `references/architecture.md` §10 |
| **Record** a decision | ADR | Nygard template | `references/architecture.md` §5 |
| **Use or understand** an existing system | Tutorial, how-to, reference, explanation, README, onboarding, migration guide, release notes | Diátaxis | `references/diataxis.md` |
| **Learn from an incident**, or **respond to an alert** | Postmortem, runbook | Operational templates | `references/operational.md` |

Telling neighbouring rows apart:

- **Pending or approved?** A design doc for work not yet approved is **Approve**; its migration plan goes under "Plan, cost and ask". Once approved, the spec the team builds from is **Build**, and its Rollout section holds the migration steps. If the request doesn't say, ask; if you can't, treat it as **Approve** and say so.
- **Recommending or reporting?** A report that ends in something to approve is **Approve**; one that states what was found and why is **Know what was found**.
- **One-off or lasting?** An answer to a question you investigated ("why did latency rise", "what does this codebase do") is **Know what was found**. A lasting page on how an existing system works ("how billing works") is a Diátaxis explanation. Diátaxis never owns a proposal, spec, ADR or postmortem.
- **Several docs, several owners.** A postmortem plus a separate proposal for a large fix; "document this service" as a set of Diátaxis pages, each classified with `diataxis.md` first.

**Then size the job:**

- **Light**: an edit, or a new doc whose default budget (Step 2) is two pages or less and isn't listed under Full (ADR, how-to, README, explanation, runbook, release notes), even if you read code to write it.
  - No notes file, outline approval or reviewer panel. Keep a short list of anything you couldn't confirm.
  - Keep the brief (Step 2) in your head; state an assumption only if it could change the result.
  - Use the owner's shape or template as the outline, then do Steps 4 and 5. When editing part of a doc, keep its existing structure. An edit ends no longer than the original, unless a correction needs the space; say so.
  - Check the result with the `references/review.md` §3–4 items that apply. For how-tos, tutorials and runbooks, run each command in a scratch environment if you safely can; otherwise list it as untested.
  - Deliver with one line on what changed, plus any untested steps.
- **Full**: proposals and recommendations (even short ones), investigation reports, design specs, postmortems, anything that will run over ~2 pages (such as a large API reference), and multi-doc sets. Do every step.

If unsure, go light and say so; the user can ask for the full process.

## Step 1: Separate research from writing (full jobs)

Write the facts to a `notes.md` in a scratch location outside the repo (unless the user wants it kept): one finding per line, with its source (file and line, link, metric, command output, or `[user]`). Mark anything unconfirmed `UNCERTAIN`. Keep findings free of interpretation, and end with a short **Conclusions** section, each with a confidence level.

Then write the document **from the notes, not from memory of the investigation**.

## Step 2: Write the brief

Pin down four things from the request and conversation. If one is truly unknown and the user is present, ask once; otherwise assume and state the assumption at the top of your reply.

1. **Reader**: who reads it, and what they already know.
2. **Purpose**: the decision, action or understanding the doc should unlock.
3. **Out of scope**: what the reader does not need.
4. **Length budget**: the user's stated length wins ("short" means about 600 words). Otherwise use these defaults for the main body, and move the rest to an appendix or a linked doc:

| Document | Default budget |
|---|---|
| Proposal, RFC | 2 pages, ~1,000 words |
| Investigation report, postmortem, explanation | 1–2 pages |
| Design spec | 3–5 pages |
| ADR, how-to, README | 1 page |
| Tutorial, runbook | As long as the procedure needs; one procedure per page |
| Reference, release notes | Complete, one entry per item, no repetition |

## Step 3: Agree on the outline before any prose

Build the outline yourself, because you have the context to judge what matters. Use the owner's shape. Only **Approve** and **Know what was found** use a governing thought, key line and SCQA opening; follow `references/proposal.md` for those.

For full jobs, show the outline to the user (one screen at most) and wait for approval when they are present. Restructuring an outline costs a minute; restructuring prose costs an hour. If the user isn't present, proceed and note the outline choices in your reply.

**If exemplar docs exist** (e.g. `docs/exemplars/`, or files the user points to), read them before outlining and match their density, structure and tone, not their content.

## Step 4: Draft section by section

**Delegate long investigations.** If you read more than ~20 files or your context was compacted, hand drafting to a fresh subagent that gets only `notes.md`, the brief, the approved outline and this skill. A writer that has seen everything tends to include everything. Without subagents, re-read `notes.md` and draft from it.

Rules:

- **First sentence of every section is its point.** Skimming only first sentences should give the whole argument or task.
- **Prose carries reasoning.** Connect claims with *because*, *so*, *which means*. If you can't write the connecting word, the argument has a gap; go back to the notes.
- **Uncertain stays uncertain.** Anything `UNCERTAIN` in the notes is verified, hedged ("not yet measured"), or left out; never stated flatly.
- **Bullets only for parallel items** (asks, non-goals), never as a substitute for reasoning. **Tables** for comparing items on the same attributes. **One diagram per idea that has a shape**; see `references/architecture.md`.
- **Specifics, not adjectives**: "6 weeks vs 2 weeks for similar work", not "slow".
- **Plain style**: sentences under ~25 words, paragraphs of at most 3–4 sentences, plain words. No metaphor in place of a direct statement. No filler ("It's worth noting", "This document outlines…", "In conclusion").
- **Headings fit the type.** In proposals and investigation reports, headings state claims ("Billing blocks the roadmap", not "Background"), so the headings alone give the argument; explanations may do the same. How-tos and tutorials name the step ("Install the CLI"). Reference and design specs name the thing described (`POST /invoices`, "Data ownership"). Templates and standard sections (Alternatives, Non-goals) keep their standard headings.

## Step 5: Cut

Make one pass whose only job is removal. For each paragraph ask: does this reader need it to decide, act or understand, as the doc's type requires? If not, delete it or move it to an appendix. Stop when the doc fits its budget and every paragraph passes. In reference, explanations, design specs and postmortems, cut repetition and off-type content, never coverage.

## Step 6: Review (full jobs)

Follow `references/review.md`: run the reviewers it lists for the owner, fact-check every claim, then fix structure before sentences. Fixes add text, so re-check the budget and cut again if needed. Stop after two rounds; anything unresolved becomes an open question in your delivery note.

## Step 7: Deliver

Hand over the document with a short note: what it argues, reports or enables, the assumptions and open questions the user should check, and any steps you couldn't test. Don't recap the content.
