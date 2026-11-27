# Postmortems and runbooks

Operational docs are read under pressure or in hindsight, so their structure is fixed and predictable. Readers should find the same section in the same place every time.

## 1. Postmortems

A postmortem explains what happened in an incident and commits to changes so it doesn't happen again. It follows the blameless tradition (described in Google's *Site Reliability Engineering* book): it names systems and decisions, never people as causes. "The deploy script didn't check for pending migrations", not "Alex forgot to run migrations".

Template:

```markdown
# <What broke, for whom, how long>: e.g. "Invoice emails delayed 6 h for all EU customers"
Status: Draft · Incident date · Authors

## Summary
3–4 sentences: what happened, impact in numbers (users, duration, money, data),
root cause in one line, and the most important action item.

## Impact
Who was affected and how, with numbers. What was not affected.

## Timeline
All times in one time zone, stated once (e.g. UTC).
| Time | Event |
Include when it started, when it was detected, by what, and when it was mitigated.

## Root cause and contributing factors
The technical chain of events, in prose. Then the contributing factors:
the conditions that let a small fault become an incident (missing alert,
no rollback, unclear ownership).

## What went well / what went poorly
Short lists. Detection and response, not only the fault.

## Action items
| Action | Type (prevent / detect / mitigate) | Owner | Due | Ticket |
Every item has an owner and a ticket. "Be more careful" is not an action item.
```

Rules:

- **Detection gap**: state how long the incident ran before anyone noticed, and how it was noticed. This is usually the most valuable finding.
- **Action items are specific and owned.** Each one should make the incident impossible, detected sooner or resolved faster. Keep the list short enough that it actually gets done.
- **Big fixes become proposals.** An action item that needs approval (a rewrite, a new vendor, a budget) becomes its own proposal (`proposal.md`). The postmortem lists it as an action item marked "proposed", with a link.
- **Uncertain causes stay uncertain.** If the root cause isn't confirmed, say so and list the action item that will confirm it.

## 2. Runbooks

A runbook tells an on-call engineer what to do when a specific alert fires or a symptom appears. The reader may have been woken up, may not know the system, and is working against a clock. It is a how-to with stricter rules.

Template:

```markdown
# <Alert name or symptom, as the reader will see it>
Last tested: <date> · Owner: <team>

## When to use this
The alert or symptom that leads here, and what it means in one sentence.
Impact if ignored.

## Before you start
Access, tools and dashboards needed, with links.

## Diagnose
Numbered steps. Each: the command or link, and what the output means
("if the queue depth is above 10,000, go to Mitigate; otherwise …").

## Mitigate
Numbered steps. Each: the exact command, the expected output, and how to verify it worked.

## Roll back
How to undo each mitigation step if it makes things worse.

## Escalate
When to stop and call someone, and who (team, rotation, channel).
```

Rules:

- **Exact commands, copy-pasteable**, with placeholders clearly marked (`<cluster-name>`).
- **Verify after every step that changes something.** The reader needs to know it worked before moving on.
- **Every branch ends somewhere**: a fix, the next step, or escalation. No dead ends.
- **One alert or symptom per runbook.** Link related runbooks instead of merging them.
- **Test it.** Run the steps (in staging if needed) and record the date. If you couldn't, say which steps are untested in your delivery note.

A regression or problem that never became an incident (no user impact, no response) is an investigation report (`proposal.md` §4), not a postmortem. Rollout steps that aren't triggered by an alert are a how-to (`diataxis.md`), not a runbook.

Review a runbook with the task tester from `review.md`, briefed as an on-call engineer who has never seen the system. Review a postmortem with the reviewers `review.md` lists for it.
