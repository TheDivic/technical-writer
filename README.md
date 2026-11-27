# technical-writer

An agent skill that writes technical documents people actually read: proposals, RFCs, design specs, ADRs, investigation reports, postmortems, runbooks, READMEs, tutorials, how-to guides and reference docs.

The usual failure of AI-written docs is a long investigation dumped onto the page in the order it was discovered. This skill prevents that by separating research from writing, agreeing on the structure before any prose exists, and reviewing the draft with reviewers who see only the document.

## What it changes

Without the skill, an agent writing a proposal tends to produce this:

> - Billing is slow to change
> - Go is faster
> - Rewrite in Go

With it, the argument has to be written out, and the weak link shows:

> Billing changes take three times longer than elsewhere because pricing logic is spread across 140 direct ORM calls, so every change needs manual testing of every invoice path. Rewriting in Go doesn't fix that by itself; isolating pricing into a pure, unit-testable module does. We pick Go only because the rest of the payments stack already uses it.

In testing, the review step also caught things a single pass misses: a heading that contradicted its own section, an install step that fails on a fresh machine, and claims stated as fact that the agent's own notes had marked as unconfirmed.

## Install

With the [skills CLI](https://skills.sh) (recommended; works with Claude Code, Cursor, Codex and other agents):

```bash
npx skills add TheDivic/technical-writer
```

As a Claude Code plugin (the marketplace and the plugin share the name `technical-writer`):

```
/plugin marketplace add TheDivic/technical-writer
/plugin install technical-writer@technical-writer
```

If you already have another documentation-writing skill installed, remove it or expect the two to compete for the same requests.

## Use

The skill triggers when you ask your agent to write, draft, restructure or substantially improve a standalone technical document. It doesn't trigger for code comments, commit messages, changelog entries or short chat answers. For example:

- "Write a proposal to move the billing service off the monolith, based on what we found."
- "Write a postmortem for yesterday's checkout outage."
- "Turn these investigation notes into an ADR."

## What to expect

The skill sizes the job first.

- **Light** (edits, and short or fixed-template docs such as ADRs, how-tos, READMEs, runbooks and release notes): the agent writes the doc and checks it against the skill's checklists itself. No pauses, no extra agents.
- **Full** (proposals, investigation reports, design specs, postmortems, anything over about 2 pages, and multi-doc sets): the agent shows you an outline and **waits for your approval** before writing prose. If you're not around, it proceeds and tells you what it chose. After drafting, it runs 2–5 reviewer subagents and a fact check. In our test, a 2-page proposal took about 2.5 minutes and six subagents.

Agents without subagents run each reviewer as a separate pass instead. Investigation notes go in a scratch location, not your repo.

## How it works

1. **Size the job and pick the owner.** Every document type has exactly one owner file that decides its structure, so patterns never mix: proposals get the Pyramid Principle and RFC sections, user-facing docs get Diátaxis, ADRs get Nygard's template, and so on.
2. **Separate research from writing.** Findings go to a notes file with their sources, and the doc is written from the notes, not from memory.
3. **Write the brief.** It covers the reader, the purpose, what's out of scope, and a length budget.
4. **Agree on the outline.** The owner file supplies the shape: an answer-first pyramid for proposals and investigation reports, a fixed skeleton for design specs and ADRs, the Diátaxis type's shape for user-facing docs, templates for postmortems and runbooks.
5. **Draft.** The first sentence of each section is its point, prose carries the reasoning, and anything unconfirmed stays hedged.
6. **Cut** until the doc fits its budget.
7. **Review.** Up to five reviewers (cold reader, skeptic, decision-maker, gap finder, task tester) each report their top 3 problems, plus a fact check against the sources.

## What's inside

| File | Covers |
|---|---|
| [`SKILL.md`](skills/technical-writer/SKILL.md) | The workflow above |
| [`references/proposal.md`](skills/technical-writer/references/proposal.md) | Proposals (Pyramid Principle, narrative memos, RFC sections) and investigation reports |
| [`references/architecture.md`](skills/technical-writer/references/architecture.md) | ADRs, design specs for approved work, C4 diagrams, failure modes, Mermaid diagrams as code |
| [`references/diataxis.md`](skills/technical-writer/references/diataxis.md) | Tutorials, how-tos, reference, explanation, READMEs, onboarding, migration guides, release notes |
| [`references/operational.md`](skills/technical-writer/references/operational.md) | Blameless postmortems and on-call runbooks |
| [`references/review.md`](skills/technical-writer/references/review.md) | Reviewer prompts, fact check, structural and sentence checklists |

## Credits

Built on ideas from Barbara Minto's *The Pyramid Principle*, Amazon's narrative memos, RFC practice at Rust, Oxide and Google, Google's *Site Reliability Engineering* book, Simon Brown's [C4 model](https://c4model.com), Michael Nygard's ADRs and Daniele Procida's [Diátaxis](https://diataxis.fr).

## License

[MIT](LICENSE)
