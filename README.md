# AI Delivery Engineering

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/ramenprotokol/ai-delivery-engineering/actions/workflows/ci.yml/badge.svg)](https://github.com/ramenprotokol/ai-delivery-engineering/actions/workflows/ci.yml)

**A playbook for shipping software with AI coding tools: the workflow, 9 fill-in templates, 7 gate checklists and worked examples you can copy today.**

[Copy a checklist](#what-you-can-copy-today) · [The workflow](#the-workflow) · [Worked examples](examples/) · [Full detail](docs/details.md)

## The workflow

AI speeds up each phase. A person owns every gate.

```mermaid
flowchart LR
    A[Plan] --> B[Build with AI]
    B --> C[Validate]
    C --> D{Human review gate}
    D -- approved --> E[Release]
    D -- changes needed --> B
    E --> F[Operate]
    F --> G{Incident or signal}
    G -- yes --> A
    G -- no --> F
```

| Phase | What happens | Read |
|---|---|---|
| Plan | Define the problem, write a design doc or decision record, list the risks before touching code | [delivery-lifecycle.md](docs/delivery-lifecycle.md) |
| Build with AI | Use AI tools to draft, implement and explore options while the engineer steers | [ai-assisted-workflow.md](docs/ai-assisted-workflow.md) |
| Validate | Run tests, types and lint, and check the change against the test plan | [validation-framework.md](docs/validation-framework.md) |
| Human review gate | A person reads the diff and the checklist, then approves or sends it back | [human-in-the-loop.md](docs/human-in-the-loop.md) |
| Release and operate | Follow the release plan, confirm rollback works, watch signals after launch | [release-readiness.md](docs/release-readiness.md) |

## What you can copy today

Everything is plain Markdown. Copy a file into your own repo or pull request and fill it in.

| Use it when | File |
|---|---|
| Opening a pull request | [checklists/pre-merge.md](checklists/pre-merge.md), [templates/pull-request.md](templates/pull-request.md) |
| Reviewing code an AI wrote | [checklists/ai-code-review.md](checklists/ai-code-review.md), [templates/ai-change-log.md](templates/ai-change-log.md) |
| Cutting a release | [checklists/release-readiness.md](checklists/release-readiness.md), [templates/release-plan.md](templates/release-plan.md) |
| Going to production | [checklists/production-readiness.md](checklists/production-readiness.md), [templates/runbook.md](templates/runbook.md) |
| Recording a decision or a failure | [templates/architecture-decision-record.md](templates/architecture-decision-record.md), [templates/incident-postmortem.md](templates/incident-postmortem.md) |

The full set is 9 [templates](templates/) and 7 [checklists](checklists/). To enforce a release checklist from a command line, see the companion tool [delivery-gate](https://github.com/ramenprotokol/delivery-gate).

## Worked examples

The [examples](examples/) show the templates in use on two made-up systems, Beacon (a notification API) and Atlas. They are invented, so no incident here happened to a real customer.

- [Feature delivery](examples/feature-delivery-walkthrough.md)
- [Bugfix: duplicate notifications under retry](examples/bugfix-walkthrough.md)
- [AI-assisted refactor](examples/ai-assisted-refactor.md)
- Filled-in samples: [decision record](examples/sample-architecture-decision-record.md), [postmortem](examples/sample-postmortem.md), [release plan](examples/sample-release-plan.md), [test plan](examples/sample-test-plan.md)

## Limits

- This is a method written down, not a measured result. Nothing here reports speed-ups or defect rates.
- The examples use synthetic systems. Adapt the checklists to your stack before enforcing them.

## Use it

Read [methodology-overview.md](docs/methodology-overview.md) first, then copy one template and one checklist. Teams can add the checklists to a pull request template. The longer guide, the policy on AI use and the map of the whole repo are in [docs/details.md](docs/details.md). Contributions: [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

Built by [Ramen Protocol](https://ramenprotokol.pages.dev) with AI agents. [MIT license](LICENSE).
