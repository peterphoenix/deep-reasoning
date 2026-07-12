# Deep Reasoning Skills

Portable, model-agnostic **agent skills** that trade tokens and latency for answer quality. They force a coding agent through the deliberate workflow a strong senior engineer uses — interrogate the problem, compare real alternatives, adversarially review its own work, verify empirically, then surface insights beyond the literal ask — instead of committing to the first plausible answer.

This is **inference-time compute scaling**: when you can't use a bigger model, you can make a smaller one think longer, in more structured passes. It reliably closes part of the quality gap on tasks where first answers tend to be subtly wrong — debugging, refactoring, API design, infrastructure changes.

## When to use this (and when not)

| Situation | Use? |
|---|---|
| Restricted to a low/mid-tier model (company policy, cost, availability) | ✅ Primary use case |
| Token cost is not a constraint, correctness matters | ✅ |
| High-stakes work (migrations, security, prod infra) — on any model, including frontier models | ✅ Smaller but real gains; structured self-review and verification catch mistakes frontier models still make |
| Latency-sensitive or token-metered workflows | ❌ Expect 3–10× token usage and noticeably slower answers |
| Trivial tasks (renames, one-liners, simple lookups) | ❌ The skills self-calibrate to skip these, but don't rely on it for chat-speed work |

A note on frontier models: it's not that these skills *shouldn't* be used with them — the returns are just smaller, and the tier-calibration matters more so you don't pay a 5× token multiple for a task the model would have nailed anyway.

## What's inside

```
.claude-plugin/              # Claude Code plugin + marketplace manifests
│                            #   (this repo installs as a single plugin)
skills/
├── deep-reasoning/          # The core 7-phase workflow
│   ├── SKILL.md             # Interrogate → decompose → candidates → implement
│   │                        #   → adversarial review → verify → insight pass
│   └── references/
│       ├── code-comprehension.md   # Understanding unfamiliar code, PR review
│       ├── coding.md               # Features, refactoring, API design, perf, tests
│       ├── documents.md            # Design docs, ADRs, READMEs, runbooks, postmortems
│       ├── devops.md               # Prod changes, incidents, migrations, CI/CD
│       ├── kubernetes.md           # kubectl triage flows, manifest review
│       └── advanced-techniques.md  # Best-of-N sampling, debate passes, deep debugging
└── codebase-map/            # Persistent project memory
    └── SKILL.md             # Generates & maintains AGENTS.md/CLAUDE.md + ARCHITECTURE.md
                             #   — a verified map, not a stale index
```

The two skills compound: `codebase-map` gives the agent durable knowledge of *your* project across sessions; `deep-reasoning` governs how carefully it works within a session.

## Install

Skills use the open [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md`), supported by a growing set of coding agents (Claude Code, Cursor, Copilot, Gemini CLI, OpenCode, and [many more](https://agentskills.io/clients)).

**Claude Code (one command):** this repo doubles as a plugin marketplace —

```
/plugin marketplace add peterphoenix/deep-reasoning
/plugin install deep-reasoning@deep-reasoning
```

Both skills load automatically; no further setup. Alternatively, copy each skill folder into `~/.claude/skills/` (user-wide) or `.claude/skills/` in a repo (project-scoped).

Installed cost is negligible until a skill fires: ~400 always-on tokens per session (just the trigger descriptions — progressive disclosure), with the full workflow (~3k tokens) loading only when a task matches. Cheap to keep installed everywhere; expensive only when it's earning its keep.

**Other agents supporting the skills format:** copy the folders into your tool's skills directory.

**Any other tool:** paste the contents of `skills/deep-reasoning/SKILL.md` into your system prompt or rules file (e.g. `.cursor/rules`), and add the reference playbooks you need. You lose progressive loading but keep the workflow.

To get maximum benefit, also enable your tool's highest extended-thinking / reasoning-effort setting.

## Honest limitations

- **No new knowledge or capability.** These skills shape *behavior*. They will not make a small model understand something beyond its capability — they make it far less likely to ship the careless version of what it *can* do.
- **Token cost is real.** 3–10× on complex tasks is normal and intended.
- **Ritual-compliance risk.** A model can go through phase motions without genuine thought. The skills include countermeasures (quality bars, "never fake a phase", banned generic filler), but if answers start feeling padded or the rejected alternatives always lose trivially, that's the failure mode showing — file an issue.

## See also

[claude-devops-skills](https://github.com/peterphoenix/claude-devops-skills) — my companion plugin for Claude Code: opinionated domain runbooks (Kubernetes triage, Go PR review, Terraform plan review) and guardrail hooks for destructive commands. This repo governs how carefully the agent thinks; that one gives it battle-tested procedures and brakes.

## Contributing

The playbooks encode opinionated engineering practice. If your experience contradicts one, open an issue with the concrete case — real counterexamples beat style preferences.

## License

MIT — see [LICENSE](LICENSE).
