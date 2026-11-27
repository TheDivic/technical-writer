# Architecture, design specs and ADRs

This file owns two document types: ADRs (§5) and design specs for approved work (§10). For proposals it supplies diagrams and quality attributes (§9), and for Diátaxis explanations of existing systems it supplies diagrams only; those documents keep their own structure.

An architecture doc must work at several zoom levels, and each diagram shows exactly one. The usual failure is one giant diagram mixing users, services, tables and classes.

## 1. Zoom levels (C4 model)

From Simon Brown's C4 model:

1. **Context**: the system as one box, with its users and external systems.
2. **Containers**: the deployable pieces inside (services, workers, databases, queues).
3. **Components**: the major modules inside one container.
4. **Code**: classes and functions. Almost never worth drawing by hand.

In a proposal, levels 1–2 carry the argument; level 3 goes in an appendix, only for the parts that change. Each diagram answers one question at one level.

## 2. Dynamic views

Structure alone doesn't show behaviour. Add:

- **Sequence diagrams** for the 2–3 flows that are new or risky, including the failure path. Don't diagram every happy path.
- **Data ownership**: core entities and which component writes each. "Invoice is written only by the invoice builder; everything else reads it." Ownership rules prevent most future bugs.
- **Deployment view**, only if infrastructure changes.

## 3. Rewrites and migrations

- **Before/after**: current and proposed container diagrams at the same scale, same notation, same naming. Highlight only what changes. Produce the "after" diagram as a modification of the "before" so the comparison works.
- **Transition state**: draw the period when both systems run (e.g. traffic mirrored to the new service). Rewrites fail here, and most proposals skip it.

## 4. Quality attributes and failure modes

A design is only good relative to what it must achieve. State the requirements with numbers:

> - Correctness: invoice totals computed once, stored, never recalculated.
> - Latency: invoice generation under 2 s at p99.
> - Recovery: failed payments retried for 72 h, idempotently.

Then walk through failure modes as a table: *what fails → what happens → how we detect it → how we recover.* E.g. payment provider down, worker crashes mid-invoice, event delivered twice. Senior reviewers read this section first, so in a design spec it sits in the main body; in a proposal, the top 2–3 failure modes go in the main body and the full table in the appendix.

Also cover cross-cutting concerns where relevant: security, privacy, observability, cost.

## 5. Architecture Decision Records

Each significant choice gets an ADR (Michael Nygard's format), one page or less, written when the decision is made (or later, to record one that never was), stored in the repo (e.g. `docs/adr/0007-use-go-for-billing.md`):

```markdown
# 7. Use Go for the billing service
Status: Accepted · 2026-10-19

## Context
What forces are at play: constraints, requirements, the options on the table.

## Decision
What we decided, in one or two sentences.

## Consequences
What becomes easier, what becomes harder, what we must now do.
```

The proposal summarizes decisions and links the ADRs. A year later, people can see why, not just what.

## 6. Diagram craft

- **Title states the point**, not the topic: "Pricing becomes a pure module with no database access", not "Billing architecture".
- **Label every arrow** with a verb and the mechanism: "publishes InvoiceCreated (Kafka)", not a bare line.
- **5–12 boxes per diagram.** More means you need another zoom level.
- **One direction of flow**: left→right or top→bottom.
- **Accent only what changes**; everything else neutral. If colour or line style carries meaning, include a key.
- **Only real components**: every box must map to something in the code, or to a planned component in the proposal, marked as new (e.g. accent colour plus "(new)"). No invented services.
- **A sentence under each diagram** saying what to notice.

## 7. Diagrams as code

Keep diagrams as text in the repo so they're versioned and reviewed with the code.

- **Mermaid** (default): renders natively in GitHub, GitLab and most docs tools; nothing to install. Flowcharts, sequence diagrams, basic C4.
- **D2**: better automatic layout for complex architecture; needs a CLI to render.
- **Structurizr**: C4-native; one model generates all zoom levels consistently. Heavier.

Mermaid container diagram example:

```mermaid
flowchart LR
  user([Finance staff]) -->|views invoices, HTTPS| api[Billing API<br/>Go]
  api -->|reads/writes| db[(Postgres)]
  api -->|enqueues InvoiceRequested| q[[Redis queue]]
  q -->|consumes| worker[Invoice worker<br/>Go]
  worker -->|charges card, HTTPS| stripe[Stripe]
  worker -->|stores invoice| db
```

Sequence example:

```mermaid
sequenceDiagram
  participant W as Invoice worker
  participant S as Stripe
  participant DB as Postgres
  W->>DB: Load subscription, compute total
  W->>S: Charge (idempotency key = invoice id)
  alt charge succeeds
    S-->>W: Paid
    W->>DB: Mark invoice paid
  else provider down
    S-->>W: 503
    W->>DB: Schedule retry (backoff, max 72 h)
  end
```

## 8. Producing diagrams from a codebase

1. Generate the diagram from the code, citing the file or directory behind every box (in `notes.md` or as comments), max ~10 boxes, every arrow labelled.
2. **Verify**: have a subagent check every box and arrow against the cited files. Invented components are the most common error.
3. **Render and look**: you write diagrams without seeing them. Render the Mermaid (e.g. `npx -y @mermaid-js/mermaid-cli -i d.mmd -o d.png`) and inspect the image for crossings, crowding, unlabelled arrows and cut-off text. Fix and re-render. If you can't render (no network, no vision), check the diagram as text instead: count the boxes, confirm every arrow has a label, confirm every box has a cited source, and say in your delivery note that the diagram wasn't rendered.

## 9. Where things go in a proposal

`proposal.md` owns the proposal's structure, opening, headings and budget. This file supplies only:

- **Main body**, scaled to the length budget: a short proposal gets one before/after container diagram. Add a context diagram, the transition state, 1–2 critical sequences, the top 2–3 failure modes and a quality attributes summary as the budget allows, in roughly that order of priority.
- **Appendix**: component diagrams, full data model, full failure-mode table.

ADRs are written once the proposal is accepted, and linked from it. The proposal convinces; the design spec (§10), written after approval, specifies.

## 10. Design specs for approved work

A design spec tells the team how to build something that has already been approved. Nothing is being argued, so there's no SCQA opening and no alternatives section; link the proposal or ADRs for the why. Headings name the part described.

```markdown
# <System or feature name>: design spec
Status: Approved · Owner · Date · Links: proposal, ADRs

## Context
One paragraph: what is being built, why (link the proposal), and what is out of scope.

## Requirements
Quality attributes with numbers (§4): correctness, latency, recovery, cost.

## Architecture
Container diagram (§1), and the before/after and transition state for a migration (§3).

## Key flows
Sequence diagrams for the 2–3 new or risky flows, including the failure path (§2).

## Data ownership
Core entities and which component writes each.

## Failure modes
The full table (§4).

## Rollout
Phases, the transition state, and how to roll back.

## Open questions
```

Budget: 3–5 pages for the main body. Component diagrams and the full data model go in an appendix.
