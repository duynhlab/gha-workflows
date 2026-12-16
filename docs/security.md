# Security Contract

How Go and Node repositories get dependency and secret scanning from this shared
repository: the policy, the GitHub settings that enforce it, the rollout, and the exception
process.

- Inputs and outputs — [workflows.md](workflows.md#securityyml)
- Pipeline diagrams — [architecture.md](architecture.md)
- Secrets and prerequisites — [configuration.md](configuration.md)
- Copy-paste caller workflows — [../examples/](../examples/)

## One shared aggregate

Copying a scanner workflow into every repository turns each policy change into a fan-out of
N pull requests, and the policies drift. Instead there are two layers:

**Layer 1 — one reusable workflow per tool**

- `.github/workflows/govulncheck.yml`
- `.github/workflows/dependency-review.yml`

**Layer 2 — one aggregate for every language**

- `.github/workflows/security.yml`

A repository calls only the aggregate, with its language:

```yaml
security:
  uses: duynhlab/gha-workflows/.github/workflows/security.yml@<sha> # main
  with:
    language: go            # or node
  permissions:
    contents: read
    security-events: write
```

Inside `security.yml` the nested workflows are referenced by relative path
(`./.github/workflows/govulncheck.yml`), so they always resolve to the same commit as the
aggregate the caller pinned. Triggers (`pull_request`, `push`, `schedule`) stay in the
calling repository; the shared workflows are `workflow_call` only.

## Policy

| Tool | Languages | PR | Push | Weekly | Blocking |
|------|-----------|----|------|--------|----------|
| Gitleaks (`gitleaks.yml`) | all | Yes | Yes | Optional | Yes |
| Govulncheck | Go | Yes | Yes | Yes | Yes, once the baseline is clean (`govulncheck-enforce`) |
| Dependency Review | all | Yes | No | No | At `dependency-review-severity` (default `critical`) |
| SonarQube (`sonarqube.yml`) | all | Yes | Yes | No | Quality Gate (`fail-on-quality-gate`) |
| Trivy pre-push scan (`build.yml`) | all (image) | No | Yes | No | At `scan-block-severity` (default `CRITICAL`) |
| Cosign (`docker-sign.yml`) | all (image) | No | Yes | No | Must precede promotion |

These layers complement each other; none replaces another. Govulncheck sees which Go
vulnerabilities are actually **reachable** from the code; Dependency Review sees what a pull
request **adds**, in any ecosystem the dependency graph understands (Go modules, npm); Trivy
sees the OS packages and application dependencies inside the **final image**; SonarQube reads
the **source**.

### Why no CodeQL

SonarQube Cloud already analyzes the source of every repository, GitHub Actions YAML
included, and its Quality Gate is already part of each pipeline. CodeQL ran a second SAST
pass over the same code, and its job status never blocked anything — severity had to be
enforced separately through Code Scanning merge protection. One SAST tool with one gate is
simpler to own. `codeql.yml` and `go-security.yml` are deprecated and will be removed once no
caller remains.

### Why Govulncheck runs twice

`govulncheck -format sarif` always exits 0, even with findings (only the text handler
returns the "vulnerabilities found" error, exit code 3). So text mode provides the exit code,
SARIF mode provides the report, and a final step decides pass/fail. Any exit code other than
0 or 3 is a tool or build error and fails the job even in report-only mode — a scan that did
not run is not a clean scan.

Govulncheck checks the **standard library** too, at the Go version in `go.mod`. A stdlib
finding is fixed by raising the Go version — in `go.mod` **and** in the builder image of the
Dockerfile, or the shipped binary keeps the vulnerable runtime. See
[troubleshooting.md](troubleshooting.md#govulncheck-reports-a-standard-library-vulnerability).

### Why weekly, not daily

A daily `0 2 * * *` across dozens of repositories is a thundering herd on the runner pool.
Weekly with a staggered minute (17 / 29 / 41) keeps the alert baseline fresh without it.

## Security Gate

`security.yml` ends in one job, `Security Gate`, that runs on every event (`if: always()`)
and turns the scanner results into a single check:

| Scanner | Expected to run | Passes when |
|---------|-----------------|-------------|
| govulncheck | `language: go` | `success`, or `skipped` for Node |
| Dependency Review | `pull_request` events | `success`, or `skipped` outside a pull request |

Anything else — `failure`, `cancelled`, or a scanner skipped where it should have run (for
example Dependency Review skipped on a pull request) — fails the gate. An unknown `language`
fails it too. The gate writes the result table to the job summary.

Require `security / Security Gate`, never the individual scanners: their check names change
with the language and the event, the gate's does not.

## How it runs

Diagrams for the pull request, push and scheduled flows are maintained in
[architecture.md](architecture.md). The behaviour that matters for policy:

| Event | What runs | What blocks |
|-------|-----------|-------------|
| `pull_request` | Govulncheck (Go), Dependency Review | The Security Gate fails the workflow; require it in the ruleset to block the merge |
| `push` | Govulncheck (Go); Dependency Review is skipped | The run turns red and `notify` reports it; `build` does not wait for `security`, because the pull request already passed the same gate |
| `schedule` | Govulncheck (Go) | Nothing — refreshes the alert baseline in the Security tab |

Keep the schedule in its own caller (`security-scheduled.yml`), never in the build caller —
a scheduled run must not build or push images.

## Required GitHub settings

### Prerequisites

- **Dependency graph enabled.** Dependency Review fails with "Dependency review is not
  supported on this repository" without it. Enable it together with Dependabot alerts:

  ```bash
  gh api -X PUT repos/OWNER/REPO/vulnerability-alerts
  ```

- GitHub Code Security / Advanced Security for **private** repositories (required by the
  Dependency Review Action and for SARIF upload).
- Permission to use reusable workflows from this repository (org setting: Actions →
  Policies).
- Self-hosted runners new enough for the Node 24 runtime used by
  `dependency-review-action` v5.

### Branch ruleset

- Require a pull request before merging; block direct pushes (except an audited break-glass
  role).
- Required status check across the fleet: **`check / Test`**. The name is the same for Go
  and Node because the caller job is `check` and the job is `Test`.
- Recommended additions per repository: `security / Security Gate`,
  `gitleaks / Gitleaks Scan`, `check / Integration Test` (if the repository runs them), and
  the SonarQube Quality Gate (if enforced).
- Require branches to be up to date, or use a merge queue. With a merge queue, add
  `merge_group` to the trigger list of the check caller.

Do **not** require `notify` / Slack / Google Sheets jobs. A notification failure must never
block a merge.

A check name is `<caller job id> / <job name>`. Renaming a caller job (for example
`go-check` → `check`) renames its checks, and a ruleset still requiring the old name leaves
every pull request waiting on a check that never reports. Update the ruleset in the same
change. See [troubleshooting.md](troubleshooting.md#required-check-check--test-stays-pending).

## Rollout

### Fleet

| Repositories | `check.yml` | `security.yml` | `build.yml` |
|--------------|-------------|----------------|-------------|
| 11 Go services | `language: go` | `language: go` | Yes |
| `pkg` (multi-module Go library) | `language: go` | No — check only; its CodeQL caller is removed | No |
| 2 Node SPAs (`frontend`, `admin-service`) | `language: node` | `language: node` | Yes |
| `gha-workflows-e2e` (test repository) | `language: go` | `language: go` | Yes |

### Order per repository

1. Enable the dependency graph (see [Prerequisites](#prerequisites)).
2. Switch the callers to `check.yml`, `security.yml` and `build.yml` at a current `main`
   SHA, with the caller jobs named `check`, `security`, `build`. Remove any CodeQL caller.
3. In the same change, point the ruleset at `check / Test` instead of `go-check / Test`.
4. On a Go repository that has never been scanned, start with
   `govulncheck-enforce: false`, fix the reachable findings, then set it back to `true`.
5. Add `security-scheduled.yml` with a staggered weekly cron.

Roll out in batches, starting with the test repository, and watch the Security tab between
batches.

## Version management

Every `uses:` in a caller pins a full commit SHA of `main` with a `# main` comment, and
Dependabot's `github-actions` ecosystem bumps it. Never `@main`. Inside this repository all
third-party actions are pinned to a full commit SHA with a version comment, also bumped by
Dependabot (`.github/dependabot.yml`). `govulncheck-version` is a plain input (default
`v1.6.0`) and is raised here by hand.

## Exception process

Every exception records: the vulnerability ID, the affected repository and dependency, a
justification, the compensating control, an owner, an expiry date, and a ticket link.
Permanent, unowned ignores are not acceptable.

| Case | Mechanism |
|------|-----------|
| Govulncheck finding | `govulncheck-enforce: false`, time-boxed |
| Dependency Review threshold | `dependency-review-severity` / `dependency-review-scopes` |
| Image CVE with no upstream fix | `scan-trivyignores` on `build.yml` |

Govulncheck has no stable per-finding ignore mechanism, which is why its only exception is
turning enforcement off for that repository — a blunt instrument, so it needs an expiry date
and a follow-up ticket. The preferred path is: report-only → inventory → fix the reachable
findings → enforce.

`security.yml` does not pass the advisory waiver (`allowed-ghsas`) or the license inputs of
`dependency-review.yml` through. Waiving a single advisory therefore means adding that input
to `security.yml` here, centrally, rather than each caller widening the policy on its own.

## Known gaps

- **No license policy.** `security.yml` runs Dependency Review without `allowed-licenses`, so
  the license check is skipped everywhere until a policy is approved.
- **No advisory waiver input** on `security.yml` (see above).
- **No SAST on this repository's own workflows.** It calls neither `sonarqube.yml` nor
  CodeQL; actionlint is the only check on them.
- **No Grype filesystem scan.** Trivy, Govulncheck and Dependency Review already overlap
  most of what it would add; reconsider once their noise level is measured.
