# Code comprehension playbook

For understanding unfamiliar code: a codebase, a service, a module, a gnarly function, or reviewing someone else's PR. Core rule: **never explain code you haven't opened.** Plausible-sounding summaries built from file names and general patterns are this task's biggest failure mode.

## Strategy: trace, don't survey

Reading files top-to-bottom is low-yield. Instead:

1. **Find the entry points.** `main()`, HTTP route registrations, message consumers, cron definitions, CLI commands. In Go: `main.go`, router setup, `init()`. These anchor everything else.
2. **Pick ONE representative flow and trace it end-to-end** — e.g., one API request from handler → service → repository → DB and back, including middleware and error paths. Depth on one flow beats breadth over twenty files.
3. **Follow the data, not the directory tree.** Track how the core data structure is created, transformed, persisted. Directory layout lies; dataflow doesn't.
4. **Read the tests as the spec.** Tests state intended behavior more honestly than comments. Test names + fixtures reveal the edge cases the authors worried about.
5. **Use git history for "why".** `git log --follow <file>` and `git blame` on a confusing section often surface the commit message or PR that explains a weird design. Weirdness usually has a reason — find it before judging it.

## Build a verifiable model

- Write down your mental model as explicit claims: "requests are authenticated in middleware X", "retries happen at layer Y", "this cache is invalidated by Z".
- Mark each claim **[verified: file:line]** or **[inferred]**. Then go verify the load-bearing inferred ones by opening the code.
- Actively hunt for the claim-killer: the config flag, build tag, feature toggle, or reflection/codegen that changes behavior at runtime. Grep for the mechanism (`os.Getenv`, DI wiring, `//go:generate`, decorators) not just the symptom.

## Tools over eyeballs

- Grep for symbol definitions AND all call sites — behavior lives at call sites.
- Run the code when possible: a debugger session or a few strategic print/log lines answer in seconds what reading guesses at in minutes.
- For dynamic dispatch / interfaces: find all implementations (`grep` the interface's methods) before assuming which one runs.

## Adversarial review for comprehension (Phase 5 adaptation)

Before presenting an explanation, attack it:

- Could a concurrency path, error path, or config variant make my summary wrong?
- Did I check what happens on failure, not just the happy path?
- Is any part of my explanation actually a guess from naming conventions? If yes, verify or label it.

## Output format

Lead with a one-paragraph mental model, then the traced flow with file:line references, then a short "verified vs. assumed" note. File:line references make your explanation checkable — always include them.

## PR / code review variant

Read the diff LAST. First read the linked issue/description (intent), then the surrounding unchanged code (context), then the diff against both. Review checklist: does it do what the issue asked, what breaks at the call sites NOT in the diff, error paths, tests actually assert the new behavior (not just execute it), backward compatibility of any public surface.
