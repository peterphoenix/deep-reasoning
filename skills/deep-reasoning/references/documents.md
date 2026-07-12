# Technical documents playbook

For design docs, ADRs, READMEs, runbooks, postmortems, proposals. The seven phases map cleanly: Phase 2 criteria = what the reader must be able to DO after reading; Phase 3 candidates = competing outlines; Phase 5 = read it back as the target reader.

## Universal rules

- **Audience first.** Before writing anything, answer: who reads this, what do they already know, what decision or action should they take afterward? A doc for on-call at 3am and a doc for an architecture review committee about the same system are different documents.
- **Lead with the conclusion.** State the recommendation/decision/TL;DR in the first paragraph, then justify. Readers who trust you stop early; skeptics keep reading.
- Every claim that could be checked should be checkable: link the code, the dashboard, the ticket, the benchmark.
- Concrete beats abstract: one worked example or real request/response outperforms three paragraphs of description.

## Design docs / technical proposals

Structure that works:

1. **Context & problem** — what hurts today, with evidence (metrics, incidents, tickets).
2. **Goals and explicit non-goals** — non-goals prevent scope arguments later.
3. **Proposed design** — with a diagram if there are ≥3 components; include the data model and the API surface, not just boxes.
4. **Alternatives considered** — this is Phase 3 made visible. For each rejected option, state the real reason it lost. A design doc without serious alternatives reads as a decision already made, and reviewers will supply the alternatives adversarially.
5. **Risks, migration/rollout plan, open questions.**

Phase 5 for design docs: simulate the three hardest reviewer questions and answer them in the doc before anyone asks.

## ADRs (Architecture Decision Records)

Short and immutable: Context → Decision → Consequences (good AND bad). One decision per record. Write the consequences honestly — the "bad" list is what makes an ADR useful two years later.

## READMEs

Order by what a newcomer needs, fastest first:

1. One sentence: what this is and who it's for.
2. **Quickstart that actually works**: copy-pasteable commands from clean checkout to running/tested. VERIFY the quickstart by executing it in a clean environment — a README with a broken quickstart is worse than none, because it burns trust.
3. Configuration table, common tasks, architecture pointer, how to get help.

## Runbooks

Written for a stressed reader at 3am:

- Imperative steps, numbered, one action each. Every command copy-pasteable with placeholders clearly marked (`<CLUSTER>`).
- **After every mutating step, a verification step**: "run X, expect Y; if not Y, go to step N / escalate."
- State the blast radius and rollback for each dangerous step BEFORE the step.
- Include: symptoms that select this runbook, dashboards/queries to confirm, escalation path with actual names/channels.
- Test the runbook by executing it (game day or staging) — untested runbooks fail exactly when needed.

## Postmortems

Blameless, timeline-driven: impact summary with numbers → timeline (detection, diagnosis, mitigation, resolution) → root cause via "why" chains (usually multiple contributing causes, not one) → what went well / what went poorly → action items each with an owner and a date. An action item without an owner is decoration.

## Phase 5 for any document

Read it as the least-context reader who must act on it. Delete every sentence that doesn't help them decide or act. Check: can they follow it WITHOUT asking you anything? Every "obviously" and "simply" marks a spot where you're probably skipping something the reader needs.
