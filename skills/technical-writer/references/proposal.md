# Proposals, RFCs and investigation reports

This file owns two document types: proposals (§1–3), which ask for a decision, and investigation reports (§4), which report what was found. Both put the answer first.

A proposal exists to get a decision. It combines three traditions, each solving a different problem:

- **Pyramid Principle** (Barbara Minto) sets the **order**: conclusion first, reasons grouped beneath.
- **Narrative memos** (Amazon six-pagers) set the **texture**: reasoning in connected prose, not bullets.
- **RFC culture** (Rust RFCs, Oxide RFDs, Google design docs) sets the **credibility**: alternatives, prior art, non-goals (from Google design docs), drawbacks, open questions.

## 1. The pyramid

Readers process top-down, so give the answer first and the reasons after, which is the reverse of the order in which things were discovered.

```
Governing thought: Rewrite billing in Go over 2 quarters
├── Point 1: The current system is blocking the roadmap
│   ├── 3 of last 5 incidents traced to it (links)
│   └── Billing features take 3x longer (6 wk vs 2 wk)
├── Point 2: Pricing must be untangled before it can be tested
│   ├── Pricing logic calls the ORM in 140 places (src/pricing/*)
│   └── No pricing unit tests exist; every change is tested by hand
└── Point 3: The risk is manageable
    ├── 4-week shadow run before any customer moves
    └── Old system stays live as fallback
```

- **Governing thought**: one or two sentences stating the decision, cost and key condition.
- **Key line**: 2–5 points, each answering the reader's natural next question ("why?", "how?", "is it safe?"). Check they are MECE: no overlap between points, and nothing a reviewer would ask that none of them covers.
- **Evidence**: each point's facts sit directly under it. Evidence that supports nothing gets cut.

If you can't write the governing thought, you aren't ready to outline. If it rests on an `UNCERTAIN` note, don't argue past it: either make resolving it part of the ask (a spike, a pilot, a measurement first), or name the dependency in the opening paragraph.

### The SCQA opening

The first paragraph follows Situation → Complication → Question → Answer:

> Billing processes all customer payments (S). It caused 3 of our last 5 incidents, and every change to it is slow and risky (C). Should we refactor it or rewrite it (Q)? We propose rewriting it in Go over two quarters, shadow-running it against production before switching over (A).

Key points argue *for* the proposal ("The disk outages come from the single VM"). The comparison with other options belongs in the standard "Alternatives considered" section, not in a key point that duplicates it. The exception is a comparison that ends in a recommendation ("which vector database should we use?"): there the comparison is the argument, so its table sits under the first key point, and Alternatives covers only "do nothing" and options outside the table.

Follow it with the key line as a short numbered preview; each item becomes a section, in that order. End the summary with the explicit ask.

**Tests**: (1) Could a colleague vote after reading only the first paragraph? (2) Do the headings, read alone, form the complete argument?

## 2. Narrative, not bullets

Bullets let you list claims without saying how they connect. Writing the argument as prose forces the connecting words, and missing connections become visible.

Bullets that hide a weak argument:

> - Billing is slow to change
> - Go is faster
> - Rewrite in Go

The same argument as prose:

> Billing changes take three times longer than elsewhere because pricing logic is spread across 140 direct ORM calls, so every change needs manual testing of every invoice path. Rewriting in Go doesn't fix that by itself; isolating pricing into a pure, unit-testable module does. We pick Go only because the rest of the payments stack already uses it.

Writing the "because" revealed that "Go is faster" was never the real reason.

Rules:
- Argument in prose; comparisons in tables; parallel items (asks, non-goals) in short lists.
- Hard page limit on the main body. Amazon's memos run to six pages; most engineering proposals need two (see the budgets in SKILL.md). Raw data, detailed estimates and design specifics go in appendices.
- Optional **tenets**: 2–4 principles that guide the decision, stated before the proposal. E.g. "Correctness over speed: no customer is billed by unproven code." They make disagreements about values visible early.
- Optional **FAQ** appendix answering the hard questions you expect: "Why not refactor?", "What if the shadow run fails?", "Who is on call during cutover?"

## 3. RFC sections that create credibility

### Non-goals

Things a reasonable reader might assume are in scope, but which you are deliberately excluding. Each gets a one-line reason. "We won't add blockchain support" is useless because nobody expected it.

> - **Not changing pricing logic.** The new service must produce identical invoices, or the shadow comparison is meaningless.
> - **Not migrating invoices older than two years.** They stay readable in the old database, kept read-only.

### Alternatives considered

1. Always include **"do nothing"**: it forces you to state the cost of inaction.
2. **Steelman** each alternative: describe it as its strongest advocate would, including its real advantages.
3. Give the **specific reason it lost**. "Too complex" is not a reason.

> **Refactor in place.** Cheapest on paper (9–11 eng-months) and keeps one codebase, with no parallel-running cost. We rejected it because pricing can't be tested in isolation until it's untangled, so every refactor step carries production risk without a safety net. The rewrite costs about a month more and buys a full shadow run.

A comparison table of all options on the same attributes (effort, fixes root cause, risk, unblocks goals) goes after the prose.

### Drawbacks

Honest costs of the chosen option. "Two systems run in parallel for three months, so on-call covers both."

### Prior art

How others solved the same problem: other teams in your company, open-source projects, published write-ups. One or two sentences each, with what you take from them. It shows you checked before inventing, and often surfaces an alternative you missed.

### Unresolved questions

What you don't know yet, and how you'll find out. Admitting unknowns builds trust; a reviewer discovering a hidden one destroys it.

### Status

Mark the doc with a status, e.g. Draft, In review, Accepted, Rejected, Superseded, or your organization's own states. Readers need to know whether they're reading an idea or a decision.

## Skeleton

Adapt; don't fill sections for the sake of it.

```markdown
# <Proposal title as a claim>
Status: Draft · Author · Date

## Summary
SCQA paragraph. Numbered preview of the key line. **We are asking for:** …

## <Point 1 as a claim>
## <Point 2 as a claim>
## <Point 3 as a claim>
(For a design change: the proposed architecture lives under the relevant point.
 This file owns the structure, opening, headings and budget; architecture.md
 supplies the diagrams and quality attributes, per its §9.)

## Alternatives considered
## Prior art (optional)
## Non-goals
## Drawbacks and risks
## Plan, cost and ask
## Open questions

## Appendix
Detailed evidence, estimates, ADRs, FAQ.
```

## 4. Investigation reports

An investigation report tells the reader what was found and why it matters: why p99 latency rose, what a codebase exploration revealed, how three databases compare on our workload. No decision is pending, so it has no alternatives, non-goals or ask. If it ends in a recommendation someone must approve, it's a proposal (§1–3) instead.

Use the pyramid with the conclusion as the governing thought, and an SCQA opening whose answer is the finding:

> Checkout p99 latency rose from 180 ms to 950 ms on 12 November (S, C). What changed (Q)? A new fraud check makes a synchronous call to an external API on every request; disabling it in staging restores 190 ms (A).

- **Key line**: the findings that support the conclusion, most important first. Each one says what was found and the evidence.
- **Confidence**: say how sure you are and what would change your mind. Unconfirmed findings stay marked as unconfirmed (see SKILL.md Step 4).
- **What's next**: optional, a short list of follow-ups. Anything that needs approval becomes its own proposal, linked here.
- **Appendix**: method (what you measured, where, how), raw data, and the limits of the investigation (what you didn't check).

```markdown
# <The finding as a claim>: e.g. "The new fraud check caused the checkout latency rise"
Status: Draft · Author · Date

## Summary
SCQA paragraph. Numbered preview of the findings.

## <Finding 1 as a claim>
## <Finding 2 as a claim>
## Confidence and open questions
## Next steps (optional)

## Appendix: method, data and limits
```

