# Reviewing a document

You are biased toward what you just wrote. Review with fresh eyes: reviewers that see only the document, never `notes.md`, the conversation or this skill. A reviewer who shares your context fills gaps the real reader can't. The one exception is the fact checker (§2), which needs the sources.

**Without subagents**, run each reviewer prompt yourself as a separate pass: re-read only the document file, adopt the reviewer's role, and write down its top 3 problems before moving to the next. It is weaker than a fresh context, but much better than no review.

## 1. Reviewer panel

Run these in parallel, each as its own subagent. Ask each for its **top 3 problems only**, most important first, each with the passage it refers to. Unlimited feedback buries the problems that matter.

**Cold reader** (always):
> You are a capable engineer who has never seen this system or any discussion about it. Read the document below. List the top 3 places where you were confused, had to guess at a term or assumption, or would ask a question before you could act. Quote the passage for each.

**Skeptic** (proposals and design docs):
> You are a senior engineer who prefers a different solution. Read this proposal and make the strongest case against it. List the top 3 weaknesses: unsupported claims, missing alternatives, steelmen that are really strawmen, risks ignored or understated. Quote the passage for each.

**Decision-maker** (proposals):
> You are the engineering manager who must approve this. After reading only the first paragraph, state what you are being asked to approve, at what cost and risk. Then list the top 3 things you'd still need to know before saying yes.

**Gap finder** (any argued doc):
> List every place where a claim is asserted but the reasoning connecting it to the previous point is missing or weak, or where a conclusion doesn't follow from the evidence given. Quote each.

**Task tester** (tutorials, how-tos, runbooks):
> Follow these steps literally, as written. Report the first step where you'd get stuck, need information not given, or where the expected result isn't stated.

If commands can be run safely (a sandbox, a scratch directory, staging), have the task tester actually run them. Otherwise, list the untested steps in your delivery note.

**Pick reviewers to fit the doc.** A proposal gets the cold reader, skeptic and decision-maker. A how-to or runbook gets the cold reader and task tester. Other docs under about two pages rarely need more than two reviewers. Add the gap finder only to long argued docs. All of them get the fact check.

## 2. Fact check

Every factual claim (numbers, file paths, behaviour, component names, incident causes) must trace back to a source in `notes.md` or the code. When the facts came only from the user, check each claim against the `[user]` lines in the notes, and flag inferences stated as facts. Give a fact-checker subagent the document, `notes.md` and access to the sources. Have it check each claim against its cited source and report anything unsupported, wrong, or stated more confidently than the notes allow. For diagrams, check every box and arrow against the code (see `architecture.md`); with no codebase, check that proposed boxes are marked as new.

## 3. Structural checks

Run these yourself. For an edit, run only the checks that apply to the changed section.

- [ ] First paragraph alone lets the reader act or decide.
- [ ] In decision docs, the argument sections' headings, read alone, form the argument. In how-tos and tutorials, the headings form the task's shape. Standard sections (Alternatives, Non-goals, Timeline) keep their standard names.
- [ ] First sentence of each section is its point.
- [ ] Key points don't overlap, and together cover what a reviewer would ask.
- [ ] Each section belongs to one document type (no tutorial inside reference, etc.).
- [ ] Within the length budget; detail beyond it is in appendices.
- [ ] Every table compares items on the same attributes; every diagram has a point-stating title and a sentence of reading under it.
- [ ] Proposals: alternatives (including "do nothing") are steelmanned; non-goals are things readers would plausibly expect; drawbacks and open questions are honest.

## 4. Sentence checks

- [ ] No filler or throat-clearing ("It's worth noting", "This document outlines", "In conclusion", "Let's dive in").
- [ ] No metaphor or flourish replacing a direct statement.
- [ ] Specifics instead of adjectives ("6 weeks", not "slow").
- [ ] Bullets only for parallel items; reasoning is in prose with explicit connectives.
- [ ] Nothing uncertain is stated as fact.
- [ ] Terms defined on first use; one name per concept throughout.

## 5. Fixing and stopping

Fix structural problems before sentence-level ones; polishing a paragraph that will move or disappear is wasted work. Fixes add text, so re-check the length budget and cut again if needed.

Then rerun the cold reader once. The doc is ready when no reviewer problem would block the decision or the task. Stop after two rounds either way; list anything still unresolved as an open question in your delivery note.

## Optional: prose linting

If the repo uses Vale (a prose linter) with a style package such as Google or Microsoft, run it on the final doc and fix what it flags. It catches passive voice, weasel words and jargon mechanically, so reviews can focus on substance.
