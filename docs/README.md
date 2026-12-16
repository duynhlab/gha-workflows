# Documentation

Reference and guides for the reusable workflows in this repository.
Start at the [repository README](../README.md) for the workflow catalog and a quick start.

| Document | What's in it |
|----------|--------------|
| [workflows.md](workflows.md) | **Reference** — inputs, outputs, secrets and usage for every reusable workflow |
| [actions.md](actions.md) | Composite actions used internally by the workflows |
| [architecture.md](architecture.md) | Pipeline diagrams: builder interface, PR flow, push and tag flow, scheduled scan |
| [security.md](security.md) | Security contract: policy, Security Gate, dependency graph prerequisite, ruleset, rollout, exceptions |
| [configuration.md](configuration.md) | Required secrets, security prerequisites, Slack channels, CODEOWNERS |
| [troubleshooting.md](troubleshooting.md) | Common failures and how to fix them |
| [../examples/](../examples/) | Copy-paste caller workflows for a Go service and a Node SPA |

## Where things live

Each topic has exactly one home, so there is one place to update when something changes:

- **What a workflow accepts** → `workflows.md`
- **How workflows connect to each other** → `architecture.md`
- **What to configure in GitHub** → `configuration.md` (general) and `security.md` (rulesets)
- **What to copy into a service repo** → `../examples/`

## About this repository's own CI

`.github/workflows/actionlint.yml` is **not** a reusable workflow — it is this repository's
self-CI, linting every workflow file with actionlint (plus shellcheck on `run:` blocks) on each
pull request and push to `main`. It catches a broken reusable workflow before consumers pull
`@main`, so it is not documented in `workflows.md`.

Known gap: no SAST runs on this repository's own workflows — it calls neither `sonarqube.yml`
nor CodeQL, so actionlint is the only check on them.
