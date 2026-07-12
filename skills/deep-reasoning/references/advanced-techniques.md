# Advanced techniques (very hard problems, token cost irrelevant)

Read this when the main workflow's single-track approach isn't enough: novel algorithms, gnarly concurrency bugs, large refactors, problems where two review passes still leave doubt.

## 1. Parallel sampling + selection (best-of-N)

Instead of one solution, generate N independent solutions and select.

If your tool supports subagents / parallel task delegation:

- Spawn 3 subagents with the SAME problem statement but each explicitly instructed to take a different angle (e.g., "optimize for simplicity", "optimize for performance", "assume the current abstraction is wrong").
- Do NOT show subagents each other's work — independence is the point.
- Then act as judge: score each against the Phase 2 criteria, pick or merge.

In plain chat, simulate this: write solution A completely, then deliberately "forget" its choices and write solution B from a different starting assumption, then compare.

## 2. Debate / red-team pass

For design decisions: write the strongest possible case FOR the leading option, then the strongest possible case AGAINST it (steelman, not strawman — the against-case should be something a smart critic would actually say). Decide only after both exist. This catches motivated reasoning that a single review pass misses.

## 3. Rubber-duck decomposition for stuck debugging

When a bug survives two fix attempts:

1. Write out, in full sentences, what the code SHOULD do at each step.
2. Write what it ACTUALLY does at each step — verified by prints/debugger/logs, not by reading.
3. The bug lives at the first divergence. Add instrumentation until you can see that exact line's inputs and outputs.

Never fix a bug you cannot reproduce and explain. A fix without a causal explanation is a coincidence.

## 4. Spec-first for greenfield work

Before writing any implementation code, write the interface + a test file that encodes the requirements. Get the tests failing for the right reasons first. This converts vague requirements into executable Phase 2 criteria.

## 5. Iterative deepening

For open-ended research/analysis: do a fast full pass first (breadth), identify the 2–3 highest-uncertainty points, then spend the bulk of tokens drilling into only those. Repeat. This beats uniform depth everywhere.

## Tool-specific levers

- Use your tool's maximum extended-thinking / reasoning-effort setting (e.g. keyword triggers like "ultrathink" or "think harder", a reasoning-effort flag, or a thinking-budget parameter — check your tool's docs).
- Use subagents or parallel task delegation for the patterns above, if supported — each gets a fresh context window, which also mitigates context-pollution on long sessions.
- Long sessions degrade quality: when context is bloated with failed attempts, summarize the verified facts into a file, clear/restart the session, and reload only the summary.
- Actually run tests/linters/builds after every change rather than at the end.
