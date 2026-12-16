# Example Caller Workflows

Copy-paste starting points for a Go service or a Node SPA. Each file is a **caller** that
lives in the application repository; the workflows themselves live in this repository.

| Example | Copy to | Trigger |
|---------|---------|---------|
| [go-service-check.yml](go-service-check.yml) | `.github/workflows/check.yml` | `pull_request` into `dev` / `main` |
| [go-service-build.yml](go-service-build.yml) | `.github/workflows/build.yml` | `push` to `dev` / `main`, `v*` tags |
| [go-service-security-scheduled.yml](go-service-security-scheduled.yml) | `.github/workflows/security-scheduled.yml` | weekly `schedule` + `workflow_dispatch` |
| [node-spa-check.yml](node-spa-check.yml) | `.github/workflows/check.yml` | `pull_request` into `dev` / `main` |
| [node-spa-build.yml](node-spa-build.yml) | `.github/workflows/build.yml` | `push` to `dev` / `main`, `v*` tags |
| [delete-workflow-runs.yml](delete-workflow-runs.yml) | `.github/workflows/delete-workflow-runs.yml` | manual `workflow_dispatch` |

Before copying, replace `<sha>` with the full commit SHA of this repository's `main` (keep
the `# main` comment so Dependabot bumps it), and `project-key`, `organization`,
`image-name` and `slack_channel_id`.

- Inputs and outputs — [../docs/workflows.md](../docs/workflows.md)
- Full pipeline diagrams — [../docs/architecture.md](../docs/architecture.md)
- Policy, rollout and exceptions — [../docs/security.md](../docs/security.md)

---

## How the files divide the work

```mermaid
flowchart LR
    CHK["check.yml<br/>pull_request"] --> G1["Blocks the merge<br/>via required checks"]
    BLD["build.yml<br/>push / v* tag"] --> G2["Blocks the image<br/>no push → no deploy"]
    SCH["security-scheduled.yml<br/>weekly"] --> G3["Refreshes the alert baseline<br/>builds nothing"]

    style G1 fill:#3b82f6,color:#fff
    style G2 fill:#3b82f6,color:#fff
    style G3 fill:#6b7280,color:#fff
```

The schedule is a separate file on purpose: a scheduled run must never build or push an image,
because that would let a deployment happen with nobody watching.

---

## What one `security` call expands into

```mermaid
flowchart LR
    CALL["security<br/>(1 job in your workflow)"] --> GV["govulncheck<br/>language: go only"]
    CALL --> DR["dependency-review<br/>pull_request only"]

    GV --> GATE["Security Gate"]
    DR --> GATE
    GV --> TAB["GitHub Security tab"]

    style GATE fill:#3b82f6,color:#fff
```

Check names that appear on a pull request — require the gate, not the individual scanners:

```text
security / Security Gate
security / govulncheck / Govulncheck
security / dependency-review / Dependency Review
```

The ruleset is what actually blocks the merge. The check names are the same for Go and Node:

| Check | Source | Ruleset |
|-------|--------|---------|
| `check / Test` | `check.yml` | Required across the fleet |
| `security / Security Gate` | `security.yml` | Recommended |
| `gitleaks / Gitleaks Scan` | `gitleaks.yml` | Recommended |
| SonarQube Quality Gate | `sonarqube.yml` | If enforced |

Keep the caller job ids (`check`, `security`, `gitleaks`, `build`): a check name is
`<job id> / <job name>`, so renaming a job renames the check the ruleset waits for.

---

## Notes on the examples

**Check** — `security` runs in parallel with `check` / `gitleaks` / `sonar`. It is
intentionally **not** chained behind `sonar`, which would add its full duration to the PR
critical path. `notify` includes every job in its `needs`, but must never be a required check.

**Build** — `build` and `release-binary` list their dependencies explicitly
(`needs: [check, security, gitleaks, sonar]`) rather than inheriting `gitleaks` through the
`sonar` edge, so the gate graph is auditable at a glance. Dependency Review is skipped on a
push, and the Security Gate accounts for that.

> **Watch out:** a *skipped* `needs` dependency skips every downstream job. That is why the
> build examples do **not** exclude tags from `gitleaks` — doing so would silently turn a tag
> build into a no-op.

**Node SPA** — `language: node` on `check` and `security`; `sonarqube.yml` gets
`artifact-name: ''` because there is no Go coverage artifact. `build.yml` is the same as for
Go: it builds whatever the Dockerfile describes.

**Security scheduled** — `permissions: {}` at the top level, granted back only on the job.
Stagger the cron minute across repository groups (17 / 29 / 41); a daily `0 2 * * *` on dozens
of repositories is a thundering herd on the runner pool. A Node SPA does not need it: without
govulncheck and outside a pull request, `security` has nothing to run.

---

## Onboarding order

```mermaid
flowchart LR
    A["1. Prerequisites<br/>dependency graph on"] --> B["2. check + security<br/>govulncheck-enforce: false"]
    B --> C["3. Fix the baseline<br/>reachable vulns"]
    C --> D["4. enforce: true<br/>+ ruleset: check / Test"]
    D --> E["5. build<br/>needs security"]
    E --> F["6. security-scheduled<br/>staggered weekly cron"]
```

Start a never-scanned Go repository with `govulncheck-enforce: false`. Turning enforcement on
before the existing reachable findings are fixed turns every PR red at once, and govulncheck
has no stable per-finding ignore mechanism to escape with.
