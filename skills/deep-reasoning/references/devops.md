# DevOps playbook

For CI/CD, infrastructure changes, deployments, database migrations, incident investigation, and configuration. The domain-defining constraint: **production changes are asymmetric** — a wrong answer here isn't a failed test, it's an outage. Reversibility and verification dominate every decision.

## Universal rules for any prod-affecting change

1. **Know the rollback before you apply.** If a change can't be rolled back (data deletion, irreversible migration), it needs a backup/snapshot first and extra review. Write the rollback command next to the apply command.
2. **Diff before apply.** `terraform plan`, `kubectl diff`, `--dry-run=server`, `helm diff` — read the diff line by line; the diff is the truth, the intent is not. An unexpectedly large diff means STOP: your model of current state is wrong.
3. **Stage → canary → fleet.** Verify at each ring with real signals (error rate, latency, saturation) before widening. Define "healthy" numerically before rolling, not after.
4. **One change at a time.** Bundled changes make failed rollouts undiagnosable.
5. After the change: watch the dashboards for a defined soak period. "Applied successfully" is not "working."

## Incident investigation

Order of operations — mitigate first, understand later:

1. **Assess blast radius**: who/what is affected, is it getting worse?
2. **Mitigate**: rollback the last deploy, failover, feature-flag off, scale up. The fastest mitigation is usually reverting whatever changed most recently — don't debug root cause while users bleed.
3. **"What changed?"** is the highest-yield question: deploys, config pushes, feature flags, infra changes, certificate expiries, dependency/provider incidents, traffic pattern shifts. Correlate the incident start time against change logs.
4. Build a timeline with timestamps from logs/metrics, not memory. Phase 3 applies: rank multiple hypotheses, and confirm with evidence before acting — acting on an unconfirmed hypothesis during an incident often makes it worse.
5. Save evidence (logs, graphs, heap dumps) before it rotates away; you'll need it for the postmortem.

## Database migrations

Assume rolling deploys: old and new code run simultaneously against the new schema.

- **Expand → migrate → contract**: add the new column/table (compatible with old code) → dual-write/backfill → switch reads → remove old only after the old code is fully gone. Never rename in place; add-new-then-remove-old.
- Backfills: batched, rate-limited, resumable, with progress logging. A full-table UPDATE on a large table is an outage.
- Test the migration against a production-sized copy — migrations that are instant on dev lock tables for minutes at scale (know your DB: which ALTERs take locks in your engine/version?).
- Every migration ships with its down-migration, and the down-migration is tested too. If it's truly irreversible, snapshot first and say so in the PR.

## CI/CD pipelines

- Debugging flaky pipelines is standard debugging (main skill Phase 3, hypothesis-driven): reproduce locally or in a scratch branch, bisect the pipeline, check for shared-state between jobs, network flakes, and time-dependent tests. Never solve flakiness with retries alone — that's suppressing the signal.
- Pipeline changes are prod changes: test on a branch, protect main, keep secrets out of logs (`set +x` around sensitive lines), pin action/image versions.
- Fast feedback ordering: lint → unit → build → integration → deploy. Put the cheapest checks first.

## Configuration changes

Config is code: version it, review it, validate it in CI (schema check, `--validate`, load-test the parse), and roll it out through the same rings as code. A "small config change" is the classic famous-last-words outage — the process above applies at any size.

## Kubernetes / IaC specifics worth double-checking in Phase 5

- Resource requests/limits present and sane; liveness vs readiness semantics correct (a bad liveness probe turns a slow start into a crash loop).
- PodDisruptionBudgets and replica counts survive a node drain.
- Terraform: check for resources the plan wants to DESTROY/replace that you expected to update in place (changed identifiers force replacement).
- Secrets: never in plain env/repo; check they're not about to be printed by debug logging.

## Phase 6 for DevOps

Empirical verification means: the dry-run diff matched intent, the canary metrics stayed within the predefined thresholds, the rollback was actually exercised at least once (staging counts), and the alert that would catch this failing at 3am exists and has fired in a test.
