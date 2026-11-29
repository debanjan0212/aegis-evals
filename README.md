# aegis-evals

The Aegis scoreboard: recorded incidents with known right answers. Every model and prompt change is replayed against them, and a worse score blocks the release.

> **Status: not started.** This repository holds the name for a planned piece of [Aegis](https://github.com/debanjan0212/aegis-war-room).
> Nothing runs from here yet, and no code for it exists anywhere yet. The closest thing is `scenarios/` in aegis-war-room and the scored eval suite in [argus-sre-agent](https://github.com/debanjan0212/argus-sre-agent).

Part of the Aegis family: [aegis-war-room](https://github.com/debanjan0212/aegis-war-room) (the orchestrator, and the family's front door) ·
[aegis-web](https://github.com/debanjan0212/aegis-web) (the sign-in console) · [aegis-infra](https://github.com/debanjan0212/aegis-infra) ·
[aegis-deploy](https://github.com/debanjan0212/aegis-deploy) · [aegis-pipelines](https://github.com/debanjan0212/aegis-pipelines). How they fit together:
[debanjan0212.github.io](https://debanjan0212.github.io/architecture/).

## When it starts

| | |
|---|---|
| **Phase** | 3 of the [roadmap](https://github.com/debanjan0212/aegis-war-room/blob/main/docs/ROADMAP.md) |
| **Added when** | The second cloud model is in real use. |
| **Needs first** | The simulator running as an MCP server; model access from CI through workload identity; a spending limit per run. |
| **Publishes** | Score reports, and a check that aegis-agents runs on its pull requests. |

A repository is added only when its trigger is met: each one costs something to run, to secure and to explain.

## What will live here

```text
aegis-evals/
├── incidents/            each one: the alert, the evidence, the correct cause, the correct action
├── scorers/              found the cause? right action? inside policy? how long? how much?
├── harness/              replays an incident through the real agents against the simulator
├── results/              scores per model and per version
└── .github/workflows/    nightly run, and the check aegis-agents calls
```

## Done when

"Which model should this client use?" is answered with a table, and a prompt change that makes things worse cannot merge.

## Read more

- The design, step by step: [BLUEPRINT §2.9](https://github.com/debanjan0212/aegis-war-room/blob/main/docs/BLUEPRINT.md#29-aegis-evals-the-scoreboard)
- Where it fits and when: [ROADMAP](https://github.com/debanjan0212/aegis-war-room/blob/main/docs/ROADMAP.md)
- The order the repositories are built in: [BLUEPRINT §3.1](https://github.com/debanjan0212/aegis-war-room/blob/main/docs/BLUEPRINT.md#31-the-order-to-build-in)

MIT licence.
