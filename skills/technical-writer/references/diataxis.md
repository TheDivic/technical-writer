# Diátaxis: the four kinds of user-facing documentation

From Daniele Procida's Diátaxis framework. "Documentation" is four different things serving four different needs. Most confusing docs mix them on one page.

## The two questions

- Does the reader want to **do** something, or **understand** something?
- Are they **learning** (studying), or **working** (getting a job done)?

| | Learning | Working |
|---|---|---|
| **Doing** | Tutorial | How-to guide |
| **Understanding** | Explanation | Reference |

## The four types

Each type has its own shape. That shape is the outline: no governing thought, no SCQA opening, no claim headings (except in explanations).

**Tutorial**: teaches a newcomer through a safe, complete exercise.
*"Your first day on billing: run the service locally, create a test customer, generate an invoice."*
- One guaranteed path to success. No choices, no alternatives.
- Minimal theory; link to explanations instead.
- Every step produces a visible result.
- Shape: what you'll build → prerequisites → steps, each with its visible result → what you built and where to go next.

**How-to guide**: helps a competent person complete a real task.
*"How to issue a refund for a partially paid invoice."*
- Title starts with "How to". Assumes the reader knows the system.
- Numbered steps; covers real-world variations ("if the invoice is in another currency…").
- Teaches nothing beyond what the task needs.
- Shape: when to use this → prerequisites → steps → verify it worked → variations and troubleshooting.

**Reference**: describes the system accurately and completely, for lookup.
*"Invoice API: endpoints, fields, types, error codes."*
- Consistent structure, mirroring the code's structure. Dry and factual.
- Short usage examples are welcome; procedures, opinions and history are not.
- Headings name the thing looked up (`POST /invoices`, `retry_limit`).
- Not a Diátaxis rule, but good practice: generate reference from code where possible, so it can't drift.

**Explanation**: builds understanding: the why, context, trade-offs.
*"Why invoice totals are computed once and stored."*
- Can discuss history, alternatives and opinions.
- Read away from the keyboard; no steps.
- Overviews of how an existing system works, and the rationale behind it, belong here ("How billing works"). Take the diagrams from `architecture.md`; keep this page's structure. A spec the team builds from is a design spec (`architecture.md` §10), not an explanation.
- Headings may state claims, as in proposals.

## Common shapes built from the four types

- **README**: what the project is and who it's for (one paragraph) → install and quick start (a tiny tutorial) → links to the how-tos, reference and explanations. Nothing else.
- **Migration guide**: a how-to. When and why to migrate (two sentences, link to the explanation) → breaking changes as a table (old → new) → steps → verify.
- **Onboarding docs**: a set, not one page. One tutorial (first day: run it, change something small, ship it), plus links to the how-tos, reference and explanations a newcomer needs first.
- **Rollout or deployment steps** that aren't triggered by an alert: a how-to. Alert-driven procedures are runbooks (`operational.md`).
- **Release notes**: reference. Group changes by impact (breaking, new, fixed), one line each, with a link to details. Breaking changes first, with what the reader must do.

## Common mixing failures

- A how-to that stops to explain history → move the explanation out, link to it.
- A tutorial offering three ways to configure something → pick one; put the options in a how-to.
- Reference with paragraphs of design philosophy → move to an explanation page.
- A README trying to be all four → keep it to the shape above.

Don't delete misplaced content; move it to the right page and link: "For why totals are stored, see *Invoice calculation design*."

## Workflow for documenting a system

1. List the pages needed and classify each as one of the four types.
2. Flag any planned page whose outline contains more than one type, and split it before writing.
3. Typical minimal set for a service: one tutorial (onboarding), a handful of how-tos (the tasks people actually do), generated reference, 2–4 explanations (architecture, key invariants, important design decisions).
4. Write each page following SKILL.md, using the type's shape above as the outline.

When drafting, name the type in your own instructions and what it excludes, e.g. "How-to guide for partial refunds; reader knows the system; numbered steps with a multi-currency variation; no background, link to the explanation doc instead."

Note: proposals, investigation reports, design specs, ADRs and postmortems are not Diátaxis types; SKILL.md routes them to their own owner files. Once a system is built, its proposal and design spec usually seed the first explanation pages.
