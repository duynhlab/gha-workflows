# Workflow Reference

Inputs, outputs, secrets and usage for every reusable workflow in this repository.

- Pipeline diagrams — [architecture.md](architecture.md)
- Composite actions — [actions.md](actions.md)
- Security policy and rollout — [security.md](security.md)
- Copy-paste caller workflows — [../examples/](../examples/)

Examples below write `@<sha> # main` where a caller puts the full commit SHA of
`main` — see [Referencing these workflows](#referencing-these-workflows).

## Referencing these workflows

Pin the SHA, with the branch as a trailing comment:

```yaml
uses: duynhlab/gha-workflows/.github/workflows/check.yml@d65de359b8ba670b0c726607db9e427d3e7e16fb # main
```

**This repository is deliberately not tagged.** The `v1.0.x` tags are history
and no longer move. That is not a gap in the update path: for a reference pinned
to a SHA that carries no tag, Dependabot resolves the update to the latest commit
on the default branch, and the commit it proposes is itself untagged, so the
arrangement sustains itself. Callers therefore track `main` while keeping the
audit trail and immutability of a SHA pin.

Cutting a tag would flip that back to tag-tracking — so do not add one unless
the intent really is to freeze consumers on a release line.

Never write `@main` in a caller.

## Contents

| Group | Workflows |
|-------|-----------|
| [PR & notification](#pr--notification) | `pr-checks`, `status` |
| [Check](#check) | `check` |
| [Security](#security) | `security`, `gitleaks`, `govulncheck`, `dependency-review` |
| [Container images](#container-images) | `build`, `docker-sign`, `trivy-scan` |
| [Release](#release) | `goreleaser` |
| [Code quality](#code-quality) | `sonarqube` |
| [Infrastructure](#infrastructure) | `tf-lint` |
| [Housekeeping](#housekeeping) | `delete-workflow-runs` |
| [Deprecated](#deprecated) | `go-check`, `go-security`, `codeql`, `docker-build-go`, `docker-build-node` |

### Check names

A check run is named `<caller job id> / <job name>`. Name the caller jobs after the
workflows (`check`, `security`, `gitleaks`, `build`), and every repository, Go or
Node, reports the same names, so one ruleset fits all of them:

| Check | Workflow |
|-------|----------|
| `check / Test` | [`check.yml`](#checkyml) — the required check in the ruleset |
| `check / Lint` | [`check.yml`](#checkyml) (pull requests, `lint: true`) |
| `security / Security Gate` | [`security.yml`](#securityyml) |
| `gitleaks / Gitleaks Scan` | [`gitleaks.yml`](#gitleaksyml) |
| `build / Build` | [`build.yml`](#buildyml) |

---

# PR & notification

## pr-checks.yml

**Purpose:** Pull request validation and notifications
**Trigger:** PR events only
**Features:** Branch validation (gitflow prefixes; with a `dev` branch, `main` takes only promotions and hotfixes and a promotion waits for the hotfix back-merge — see [Branch rules](#branch-rules)), CODEOWNERS tagging, Slack event notifications

> Requires a valid CODEOWNERS file in the caller repo for owner mentions in Slack. See [configuration.md#codeowners](configuration.md#codeowners) for format and placement.

### Branch rules

`validate-pr` checks the source branch of a PR into `main` or `dev`. The rules depend
on whether the repository has a `dev` branch (the dev/main model):

| Repository | PR | Rule |
|------------|----|------|
| Has `dev` | into `main` | Only `dev`, `uat` (promotion) or `hotfix/*`. A promotion fails while `main` holds a non-merge commit that `dev` lacks — a hotfix not merged back |
| Has `dev` | `main` into `dev` | Allowed: the back-merge after a hotfix |
| Any | `dev` into `main`, or any other PR | Source branch must use a gitflow prefix (`feat/`, `fix/`, `chore/`, `hotfix/`, …) |

The back-merge check compares `dev...main` with the API and counts commits with one
parent, so the merge commits of earlier promotions are ignored. The job needs
`contents: read`.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `slack_channel_id` | string | - | **Yes** | Slack channel ID to post PR notifications (e.g. `C0AD82A9A74`) |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |

### Outputs

| Output | Description |
|--------|-------------|
| `slack_thread_ts` | Slack thread timestamp for reply threading (pass to `status.yml`) |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `SLACK_BOT_TOKEN` | **Yes** | Slack bot token for authentication |

### Usage

```yaml
jobs:
  pr-checks:
    if: github.event_name == 'pull_request'
    uses: duynhlab/gha-workflows/.github/workflows/pr-checks.yml@<sha> # main
    with:
      slack_channel_id: "C0AD82A9A74"
    secrets:
      SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

---

## status.yml

**Purpose:** CI status reporting and notifications
**Features:** Workflow/job status aggregation, Slack notifications (with thread support), Google Sheets reporting, job summary table

> Report-only. Never make this a required status check — a Slack or Sheets outage must not block a merge.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `slack_msg` | string | *(auto-generated)* | No | Custom Slack message |
| `slack_channel_id` | string | `""` | No | Slack channel ID for notifications |
| `slack_thread_ts` | string | `""` | No | Slack thread timestamp (from `pr-checks.yml` output) for reply threading |
| `gsheet_spreadsheet_id` | string | `""` | No | Google Sheet spreadsheet ID for CI reporting |
| `allowed-failed-jobs` | string | `""` | No | Job names (one per line, full `<caller-job-id> / <job name>` form) whose failure does not change the overall status, e.g. `check / Test (stable)` |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `SLACK_BOT_TOKEN` | **Yes** | Slack bot token for notifications |
| `GSHEET_CLIENT_EMAIL` | No | Google service account email for Sheets API |
| `GSHEET_PRIVATE_KEY` | No | Google service account private key for Sheets API |

### Usage

**Basic (Slack only):**
```yaml
jobs:
  notify:
    needs: [build, check]
    if: always()
    uses: duynhlab/gha-workflows/.github/workflows/status.yml@<sha> # main
    with:
      slack_channel_id: "C0AD82A9A74"
    secrets:
      SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
```

**With PR thread and Google Sheets:**
```yaml
jobs:
  pr-checks:
    if: github.event_name == 'pull_request'
    uses: duynhlab/gha-workflows/.github/workflows/pr-checks.yml@<sha> # main
    with:
      slack_channel_id: "C0AD82A9A74"
    secrets:
      SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}

  # ... other jobs ...

  notify:
    needs: [pr-checks, check, security]
    if: always()
    uses: duynhlab/gha-workflows/.github/workflows/status.yml@<sha> # main
    with:
      slack_channel_id: "C0AD82A9A74"
      slack_thread_ts: ${{ needs.pr-checks.outputs.slack_thread_ts }}
      gsheet_spreadsheet_id: "1AbC...xYz"
    secrets:
      SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
      GSHEET_CLIENT_EMAIL: ${{ secrets.GSHEET_CLIENT_EMAIL }}
      GSHEET_PRIVATE_KEY: ${{ secrets.GSHEET_PRIVATE_KEY }}
```

> The Google Sheet must have two tabs: `workflow-status` and `jobs-status`.

---

# Check

## check.yml

**Purpose:** Test and lint a Go or Node repository
**Trigger:** Caller-defined (pull requests, and pushes in the build caller)
**Features:** `language: go | node`, unit tests with coverage artifact and job summary, optional Go integration tests and stable-Go compatibility run, golangci-lint or `npm run lint`, optional fleet lint policy

One file serves both languages, so the job names, and therefore the check names, are
the same everywhere: `check / Test` is the required check for Go and Node alike.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `language` | string | `"go"` | No | `go` or `node`. Any other value fails the `Test` job |
| `node-version` | string | `"26"` | No | Node.js version (`language: node`) |
| `command-test` | string | `""` | For Go | Test command. **Required for `go`**, and it must write `coverage.out`. For `node` it runs after `npm ci` and `npm run build`; empty skips it |
| `coverage-lcov` | string | `"coverage/lcov.info"` | No | LCOV report the Node `command-test` writes (Vitest's path with the `lcov` reporter). Uploaded as artifact `coverage-report` when the file exists (Node only) |
| `setup-go` | boolean | `true` | No | Install Go from `gomod-path` (Go only) |
| `gomod-path` | string | `"go.mod"` | No | Path to `go.mod`; sets the Go version |
| `cache-dependency-path` | string | `"go.sum"` | No | Passed to `setup-go`. A multi-module repository with no root `go.sum` passes `'**/go.sum'` |
| `lint` | boolean | `false` | No | Run the `Lint` job (pull requests only) |
| `lint-path` | string | `".golangci.yml"` | No | golangci-lint config file (Go) |
| `lint-timeout` | string | `"10m"` | No | golangci-lint timeout (Go) |
| `lint-version` | string | `"v2.14.0"` | No | **Fallback** golangci-lint version — used only when the caller has no `tools/go.mod`. See [Pinning the linter](#pinning-the-linter) |
| `policy-lint` | boolean | `false` | No | Also run the fleet lint policy (`.github/lint/golangci-policy.yml` from this repository at the pinned SHA) as a second golangci-lint pass. The caller's own config is untouched |
| `policy-lint-blocking` | boolean | `false` | No | Fail `Lint` on a policy finding. `false` reports findings and keeps the job green |
| `test-stable` | boolean | `false` | No | Also test against the stable Go release (non-blocking, Go only) |
| `integration` | boolean | `false` | No | Run integration tests (Go only). Needs a Docker daemon for testcontainers; `ubuntu-latest` has one |
| `integration-command` | string | *(see below)* | No | Command for the integration job. Must write `coverage-integration.out` |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |

Default `integration-command`:

```
go test -tags=integration -covermode=atomic -coverprofile=coverage-integration.out ./...
```

### Jobs

| Job | Runs when | Go | Node |
|-----|-----------|----|------|
| `Test` | Always | Runs `command-test`; uploads `coverage.out` as artifact `coverage-report` and writes a coverage job summary | `npm ci`, `npm run build`, then `command-test` if set; uploads the `coverage-lcov` report as artifact `coverage-report` when it exists |
| `Lint` | `lint: true` **and** event is `pull_request` | golangci-lint, plus the fleet policy pass when `policy-lint: true` | `npm ci && npm run lint` |
| `Integration Test` | `integration: true`, Go only | Runs `integration-command`; uploads `coverage-integration-report`. Sets `TESTCONTAINERS_RYUK_DISABLED=true` — the Ryuk reaper intermittently hangs on GitHub runners, and the runner is ephemeral anyway | — |
| `Test (stable)` | `test-stable: true`, Go only | `continue-on-error` — compatibility signal only. Pass `allowed-failed-jobs: 'check / Test (stable)'` to `status.yml` so it does not turn the Slack/Sheets status red | — |

`Lint` does **not** run on `push`, so `main` is never linted — a PR merged with Lint red
leaves those findings unreported.

A Node repository needs a committed `package-lock.json` (the job runs `npm ci` with the
npm cache) and `build` and `lint` scripts in `package.json`.

### Outputs, secrets and permissions

No outputs and no secrets — do not pass `secrets: inherit`. Every job declares
`contents: read`. The coverage artifacts are consumed by
[`sonarqube.yml`](#sonarqubeyml).

### Pinning the linter

Pin golangci-lint in a **`tools/go.mod`** rather than through `lint-version`:

```
tools/go.mod   →   tool github.com/golangci/golangci-lint/v2/cmd/golangci-lint
```

```bash
# create it once
mkdir tools && cd tools && go mod init <module>/tools
go get -tool github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.14.0

# run it — same command locally and in CI
go -C tools build -o .bin/golangci-lint github.com/golangci/golangci-lint/v2/cmd/golangci-lint
./.bin/golangci-lint run
```

`lint-version` is a plain string input, so **nothing updates it** — no Dependabot
ecosystem reads a workflow input value. That is how the default sat on `v2.6.0`
while every local install had moved on, and 63 findings never reached CI. A
`tools/go.mod` is a real module: Dependabot's `gomod` ecosystem bumps it, per
repository, in that repository's own PR.

Keep the tool in its **own module**, not the service `go.mod` — golangci-lint
pulls roughly 200 dependencies, and they have no business in the service's
`go.sum` or its `govulncheck` results. Add `.bin/` to `.gitignore`.

The Lint job prefers `tools/go.mod` when present and falls back to
`lint-version` otherwise, so the migration is per repository with no flag day.

### Usage

**Go service:**
```yaml
jobs:
  check:
    uses: duynhlab/gha-workflows/.github/workflows/check.yml@<sha> # main
    with:
      language: go
      command-test: 'go test -race -coverprofile=coverage.out -covermode=atomic ./...'
      lint: true
      integration: true
      test-stable: true
```

**Node SPA:**
```yaml
jobs:
  check:
    uses: duynhlab/gha-workflows/.github/workflows/check.yml@<sha> # main
    with:
      language: node
      lint: true
      # command-test: 'npm test'   # optional; runs after npm ci and npm run build
```

> To feed integration coverage into SonarQube, pair `integration: true` here with `integration-coverage: true` on [`sonarqube.yml`](#sonarqubeyml).

---

# Security

For the security policy, rollout, ruleset settings and exception process, see [security.md](security.md).

## security.yml

**Purpose:** Dependency security for a Go or Node repository behind one stable check
**Trigger:** Caller-defined (pull request, push, and a weekly schedule)
**Features:** Govulncheck (Go), Dependency Review (pull requests, any language), `Security Gate` aggregate check, no secrets

There is **no CodeQL** here: source scanning (SAST) is SonarQube's job
([`sonarqube.yml`](#sonarqubeyml)), including the repository's GitHub Actions YAML.
See [security.md](security.md#why-no-codeql).

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `language` | string | `"go"` | No | `go` or `node`. Any other value fails the Security Gate |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `go-version-file` | string | `"go.mod"` | No | Path to `go.mod`, used to pick the Go version |
| `go-working-directory` | string | `"."` | No | Directory to run govulncheck in (nested modules) |
| `govulncheck-enforce` | boolean | `true` | No | Fail on govulncheck findings. `false` = report-only baselining |
| `govulncheck-version` | string | `"v1.6.0"` | No | Pinned `golang.org/x/vuln` version |
| `govulncheck-build-tags` | string | `""` | No | Comma-separated build tags |
| `dependency-review-severity` | string | `"critical"` | No | Minimum severity that blocks a PR: `low`, `moderate`, `high`, `critical` |
| `dependency-review-scopes` | string | `"runtime"` | No | Dependency scopes to block on (comma-separated) |

### Jobs

| Job | Runs when | Calls | Blocking |
|-----|-----------|-------|----------|
| `govulncheck` | `language: go` | [`govulncheck.yml`](#govulncheckyml) | Yes, when `govulncheck-enforce: true` |
| `dependency-review` | `pull_request` only | [`dependency-review.yml`](#dependency-reviewyml) | Yes, at `dependency-review-severity` |
| `Security Gate` | Always (`if: always()`) | — | **Yes — require this check** |

The gate passes when each scanner either succeeded or was skipped where it is not meant
to run (govulncheck for Node, Dependency Review outside a pull request). A failure, a
cancellation, or a skipped Dependency Review **on a pull request** fails it. It writes a
result table to the job summary.

Check names on a pull request:

```text
security / Security Gate
security / govulncheck / Govulncheck
security / dependency-review / Dependency Review
```

### Permissions and secrets

The caller grants what the nested jobs need; permissions can only be kept or reduced
down a reusable-workflow call chain:

```yaml
permissions:
  contents: read
  security-events: write   # govulncheck SARIF upload
```

No secrets — do not pass `secrets: inherit`.

Dependency Review needs the repository's **dependency graph** enabled; see
[security.md](security.md#prerequisites).

### Usage

```yaml
jobs:
  security:
    uses: duynhlab/gha-workflows/.github/workflows/security.yml@<sha> # main
    with:
      language: go            # or node
    permissions:
      contents: read
      security-events: write
```

**Baselining a Go repo that is not clean yet:**
```yaml
    with:
      govulncheck-enforce: false   # report-only; fix findings, then flip to true
```

---

## gitleaks.yml

**Purpose:** Secret scanning for source code and git history
**Trigger:** Caller-defined (recommended on PR + push)
**Features:** Gitleaks CLI binary (MIT, open-source), auto PR diff / full scan, redacted output (`--redact`), SARIF upload to GitHub Security tab, job summary

In `full` mode (the `auto` choice outside a pull request) gitleaks scans only the history of
the pushed commit (`--log-opts=$GITHUB_SHA`), not every branch — without it, a secret on an
unmerged PR branch would fail this branch's build. Findings are redacted in the log.

> Uses a composite action ([`gitleaks`](actions.md#gitleaks)) that downloads the gitleaks binary directly. No license key required — works for both personal and organization repositories.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `config-path` | string | `""` | No | Path to custom `.gitleaks.toml` |
| `gitleaks-version` | string | `"8.21.2"` | No | Gitleaks CLI version to download |
| `scan-mode` | string | `"auto"` | No | `auto` (PR=diff, push=full), `full`, or `diff` |

### Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | Gitleaks exit code (`0`=clean, `1`=leaks found) |
| `sarif` | Path to SARIF report file |
| `summary` | Number of findings |

### Usage

**PR block, push warn:**
```yaml
jobs:
  gitleaks:
    uses: duynhlab/gha-workflows/.github/workflows/gitleaks.yml@<sha> # main
    continue-on-error: ${{ github.event_name != 'pull_request' }}
    with:
      config-path: '.gitleaks.toml' # optional
    permissions:
      contents: read
      security-events: write
```

> Be careful adding an `if:` guard (for example excluding tags) when other jobs `needs:` this one — a skipped dependency skips every downstream job, which can silently turn a tag build into a no-op.

---

## govulncheck.yml

**Purpose:** Find known vulnerabilities in Go dependencies that are actually reachable from your code
**Features:** Call-graph analysis (low noise), pinned tool version, real blocking gate, SARIF upload under category `govulncheck`

> A building block of [`security.yml`](#securityyml); call that instead. Documented here because its behaviour defines the Go half of the Security Gate.

> `govulncheck -format sarif` **always exits 0**, even with findings. This workflow therefore runs text mode for the exit code and SARIF mode for the report, and a final step owns the pass/fail decision.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `go-version-file` | string | `"go.mod"` | No | Path to `go.mod` (never `go-version: stable` — results depend on the toolchain) |
| `working-directory` | string | `"."` | No | Directory to scan |
| `package-pattern` | string | `"./..."` | No | Package pattern |
| `govulncheck-version` | string | `"v1.6.0"` | No | Pinned `golang.org/x/vuln` version |
| `build-tags` | string | `""` | No | Comma-separated build tags |
| `include-tests` | boolean | `false` | No | Also analyze test files |
| `enforce` | boolean | `true` | No | Fail on findings. `false` = report-only |

### Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | `0` = clean, `3` = vulnerabilities found, other = tool/build error |
| `status` | `clean`, `vulnerable`, or `error` |

### Usage

```yaml
jobs:
  govulncheck:
    uses: duynhlab/gha-workflows/.github/workflows/govulncheck.yml@<sha> # main
    with:
      enforce: true
    permissions:
      contents: read
      security-events: write
```

> A tool or build error (any exit code other than `0` or `3`) fails the job **even when `enforce: false`** — a scan that did not run is not a clean scan.

---

## dependency-review.yml

**Purpose:** Block pull requests that introduce dependencies with known vulnerabilities, and audit licenses
**Trigger:** `pull_request` only — self-skips on push/schedule (there is no dependency diff to review)
**Features:** Split vulnerability gate and license audit, least-privilege (`contents: read` only)

> A building block of [`security.yml`](#securityyml), which passes only `fail-on-severity` and `fail-on-scopes`. The license and waiver inputs below are reachable only by calling this workflow directly.

> **Prerequisites:** the repository's dependency graph enabled (without it the action fails with "Dependency review is not supported on this repository"); private repos need GitHub Code Security / Advanced Security; self-hosted runners must support the Node 24 runtime used by v5. `pull_request_target` is deliberately not supported.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `fail-on-severity` | string | `"critical"` | No | `low`, `moderate`, `high`, or `critical` |
| `fail-on-scopes` | string | `"runtime"` | No | `unknown`, `runtime`, `development` |
| `allowed-licenses` | string | `""` | No | License allowlist. **Empty skips the license check** — keep it empty until a policy is approved |
| `license-enforce` | boolean | `false` | No | `false` = warn only, `true` = block |
| `allowed-ghsas` | string | `""` | No | Waived advisory IDs. Each needs an owner, ticket and expiry |
| `allowed-dependencies-licenses` | string | `""` | No | purls exempt from the license policy |

### Usage

```yaml
jobs:
  dependency-review:
    uses: duynhlab/gha-workflows/.github/workflows/dependency-review.yml@<sha> # main
    with:
      fail-on-severity: critical
    permissions:
      contents: read
```

---

# Container images

## build.yml

**Purpose:** Build the repository's Dockerfile, scan it, and push to GHCR only if clean
**Trigger:** Caller-defined (push to `dev`/`main`, `v*` tags; `push: false` on pull requests)
**Features:** Language-agnostic (Go or Node — the language lives in the Dockerfile), multi-arch index, Trivy scan before push, arm64 scan by digest after push, immutable tags, registry build cache, provenance, optional SBOM

### How it builds and scans

1. **Pre-push scan (runner platform).** With `push: true` and `scan-before-push: true`
   (the default), the image is built for the runner's platform only (`--load` cannot hold a
   multi-platform result — amd64 on `ubuntu-latest`) and scanned with Trivy. Findings at
   `scan-block-severity` stop the push; the rest of `scan-severity` is reported in the job
   summary.
2. **Push.** Only if the scan passed: build every platform in `platforms` and push the index.
3. **arm64 scan.** When `platforms` includes `linux/arm64`, the pushed digest is scanned
   again with `TRIVY_PLATFORM=linux/arm64` at `scan-block-severity`. A finding fails the job,
   so the caller's `docker-sign` (which `needs` the build) does not sign the image.
4. **`push: false`** builds every platform with no scan and no push — Dockerfile
   verification on a pull request.

### Build once per source tree

Before any build, the job computes the commit's tree hash (`git rev-parse HEAD^{tree}`,
the hash of the full content) and looks for the image tag `tree-<hash>`:

| Event | `tree-<hash>` exists | `tree-<hash>` missing |
|-------|----------------------|-----------------------|
| Push to a branch | **reuse**: adds `sha-<short>` to that digest; nothing is built or scanned | **build**: steps 1–3 above; the image gets `sha-<short>` and `tree-<hash>` |
| `v*` tag | **promote**: rescans that digest (amd64, and arm64 when in `platforms`) at `scan-block-severity`, then adds `X.Y.Z` and `X.Y` | **fails** after waiting up to 15 minutes; a tag never builds |

So a release is the image that was built and tested, not a second build of the same
code: two builds of one commit give two digests (layer timestamps, `apk upgrade`,
floating base tags). A merge-commit promotion from `dev` to `main` has a new SHA but
the same tree, so its push reuses the `dev` image. A hotfix has a new tree and is
built on its `main` push; tag it after that build finishes, or the tag waits for it.

The new tags are added with `docker buildx imagetools create` from one source, which
copies the index as-is; the step then checks that every tag resolves to the same
digest. The release rescan runs before any tag is added, so a CVE published since the
build fails the release without moving `X.Y.Z` — fix it with a new commit.

QEMU is set up whenever `platforms` is not just `linux/amd64`. Cross-compile in the
Dockerfile, or the arm64 leg runs the whole builder stage under QEMU: `FROM
--platform=$BUILDPLATFORM …`, `ARG TARGETOS TARGETARCH`, then `GOARCH=${TARGETARCH} go
build`. With it the arm64 leg costs under a minute; without it, minutes to tens of minutes.

### Tagging

**Immutable only** — no `:latest` (`flavor: latest=false`), no branch-name tag:

| Event | Tags |
|-------|------|
| Push to a branch | `sha-<short>`, plus `tree-<hash>` when the push builds |
| `v*` tag (e.g. `v1.4.2`) | `1.4.2` and `1.4`, added to the digest of `tree-<hash>` — no build, so the release digest is the branch build's digest |
| Pull request (`push: false`) | `pr-<n>` (local only, nothing is pushed) |

Lines in the `tags` input are added to these. The immutable tagging pairs with
digest-pinned deployments: a redeploy always resolves to the exact artifact that was
scanned and signed.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `image-name` | string | - | **Yes** | Image name without the registry prefix; pushed as `ghcr.io/<owner>/<repo>/<image-name>` |
| `dockerfile` | string | `"Dockerfile"` | No | Path to Dockerfile |
| `context` | string | `"."` | No | Docker build context |
| `push` | boolean | `false` | No | Push image to registry. `false` builds every platform without scanning or pushing |
| `platforms` | string | `"linux/amd64,linux/arm64"` | No | Target platforms of the pushed index (arm64 clusters, e.g. Kind on Apple Silicon, pull arm64) |
| `build-args` | string | `""` | No | Build-time variables |
| `tags` | string | `""` | No | Extra tags; empty = default tagging only |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `sbom` | boolean | `false` | No | Generate SBOM attestation |
| `scan-before-push` | boolean | `true` | No | Scan the image with Trivy before pushing |
| `scan-severity` | string | `"CRITICAL,HIGH"` | No | Severities scanned and **reported** in the summary |
| `scan-block-severity` | string | `"CRITICAL"` | No | Severities that **block the push** (and fail the arm64 scan). Everything else in `scan-severity` is report-only |
| `scan-ignore-unfixed` | boolean | `true` | No | Ignore vulnerabilities without a fix available |
| `scan-trivyignores` | string | `""` | No | Path to a `.trivyignore` (relative to the build context) for suppressing known upstream CVEs |
| `scan-exit-code` | string | `"1"` | No | **Deprecated — no longer gates the push.** Superseded by `scan-block-severity`; kept only for backward compatibility |

> `scan-severity` and `scan-block-severity` are two different knobs. By default `CRITICAL,HIGH` are reported but only `CRITICAL` blocks — this avoids builds getting stuck on base-image HIGH CVEs that have no upstream fix yet. To block on HIGH too, set `scan-block-severity: 'CRITICAL,HIGH'`.

### Outputs

| Output | Description |
|--------|-------------|
| `tags` | Generated image tags (newline-separated) |
| `digest` | Digest of the image index (`sha256:...`): the one pushed, or the reused/promoted one. Empty only when `push: false` |
| `scan-status` | Pre-push scan result: `pass`, `fail`, or `skipped` |

### Permissions and secrets

The `Build` job declares `contents: read`, `packages: write`, `actions: read`; the caller
grants the same. It logs in to GHCR with the automatic `GITHUB_TOKEN` — no secrets to pass.

### Usage

**Push to a branch or tag (scan-before-push, the default):**
```yaml
jobs:
  build:
    uses: duynhlab/gha-workflows/.github/workflows/build.yml@<sha> # main
    with:
      image-name: my-service
      push: true
      # scan-before-push: true          # default
      # scan-severity: 'CRITICAL,HIGH'  # default — reported
      # scan-block-severity: 'CRITICAL' # default — blocks the push
    permissions:
      contents: read
      packages: write
      actions: read
```

**Build only (pull request, nothing pushed):**
```yaml
jobs:
  build:
    uses: duynhlab/gha-workflows/.github/workflows/build.yml@<sha> # main
    with:
      image-name: my-service
      push: false   # builds all platforms; no scan, no push
    permissions:
      contents: read
      packages: write
      actions: read
```

---

## docker-sign.yml

**Purpose:** Sign Docker images using Cosign (keyless / OIDC)
**Features:** Keyless signing via Sigstore OIDC, signs all tags for a given digest

> Chain after [`build.yml`](#buildyml), which outputs `tags` and `digest`. The builder only pushes images that pass the pre-push scan, and fails the job on an arm64 finding, so a failed scan means `docker-sign` is skipped automatically.

> **Signature format.** cosign-installer v4 installs cosign 3, which signs with its defaults: the signature is a Sigstore bundle attached to the image through OCI 1.1 referrers, and service URLs (Fulcio, Rekor v2 shards) come from the Sigstore TUF signing config. Verifiers must read that format — cosign 3 `verify` does; policy-controller needs `signatureFormat: bundle` on the authority. Do not switch back to the legacy `.sig`-tag format by passing `--new-bundle-format=false` alone: cosign 3 rejects it unless `--use-signing-config=false` is also set (see #146 / #150).

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `tags` | string | - | **Yes** | Image tags to sign (newline-separated, from `docker/metadata-action`) |
| `digest` | string | - | **Yes** | Image digest (`sha256:...`) |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |

### Usage

```yaml
jobs:
  docker-sign:
    needs: [build]
    uses: duynhlab/gha-workflows/.github/workflows/docker-sign.yml@<sha> # main
    with:
      tags: ${{ needs.build.outputs.tags }}
      digest: ${{ needs.build.outputs.digest }}
    permissions:
      contents: read
      packages: write
      id-token: write
```

---

## trivy-scan.yml

**Purpose:** Docker image vulnerability reporting (post-push)
**Features:** Trivy scanner, SARIF upload to GitHub Security tab, step summary, optional Google Sheets reporting, structured outputs

> **Reporting only** — this is not the security gate. The gate lives inside [`build.yml`](#buildyml) via `scan-before-push` and the arm64 scan. Use this workflow for detailed SARIF reporting and Google Sheets tracking after the image has been pushed.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `image-ref` | string | - | **Yes** | Full image reference (e.g. `ghcr.io/org/app@sha256:...`) |
| `severity` | string | `"CRITICAL,HIGH"` | No | Comma-separated severity levels to scan. Also limits what the SARIF upload sends to the Security tab |
| `exit-code` | string | `"1"` | No | `0` = warn only, `1` = fail on vulnerabilities |
| `ignore-unfixed` | boolean | `true` | No | Skip vulnerabilities without an available fix |
| `scanners` | string | `"vuln"` | No | What to scan (`vuln`, `secret`, `misconfig`) |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `gsheet_spreadsheet_id` | string | `""` | No | Google Sheet ID for security scan reporting (tab: `security-scan`) |

### Outputs

| Output | Description |
|--------|-------------|
| `status` | `pass` or `fail` |
| `critical` | Count of CRITICAL vulnerabilities |
| `high` | Count of HIGH vulnerabilities |
| `medium` | Count of MEDIUM vulnerabilities |
| `low` | Count of LOW vulnerabilities |

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `GSHEET_CLIENT_EMAIL` | No | Google service account email (for Sheets reporting) |
| `GSHEET_PRIVATE_KEY` | No | Google service account private key (for Sheets reporting) |

### Usage

**Post-push report (non-blocking):**
```yaml
jobs:
  trivy-report:
    needs: [build]
    if: needs.build.outputs.scan-status == 'pass'
    uses: duynhlab/gha-workflows/.github/workflows/trivy-scan.yml@<sha> # main
    with:
      image-ref: ghcr.io/${{ github.repository }}/my-app@${{ needs.build.outputs.digest }}
      severity: 'CRITICAL,HIGH,MEDIUM'
      exit-code: '0'
    secrets:
      GSHEET_CLIENT_EMAIL: ${{ secrets.GSHEET_CLIENT_EMAIL }}
      GSHEET_PRIVATE_KEY: ${{ secrets.GSHEET_PRIVATE_KEY }}
    permissions:
      contents: read
      packages: read
      security-events: write
```

**With Google Sheets reporting:**
```yaml
jobs:
  scan:
    uses: duynhlab/gha-workflows/.github/workflows/trivy-scan.yml@<sha> # main
    with:
      image-ref: ghcr.io/${{ github.repository }}/my-app@sha256:abc123...
      gsheet_spreadsheet_id: "1AbC...xYz"
    secrets:
      GSHEET_CLIENT_EMAIL: ${{ secrets.GSHEET_CLIENT_EMAIL }}
      GSHEET_PRIVATE_KEY: ${{ secrets.GSHEET_PRIVATE_KEY }}
    permissions:
      contents: read
      packages: read
      security-events: write
```

> When using Google Sheets, create a tab named `security-scan`. Each scan appends a row with: Timestamp, Workflow URL, Repository, Image, Critical, High, Medium, Low, Status, Branch, Author.

---

# Release

## goreleaser.yml

**Purpose:** Build Go release binaries with GoReleaser and publish them to a GitHub Release
**Trigger:** Caller-defined, intended for `v*` tags
**Features:** Archives, combined `checksums.txt`, cosign keyless signature over the checksums, syft SBOMs

The `.goreleaser.yaml` config lives in the **calling** repository. The version is derived from the git tag (plus `-X main.version` ldflags); there is no `build-info.env` sidecar.

Published artifacts follow the standard GoReleaser supply-chain layout:

| Artifact | Description |
|----------|-------------|
| `<repo>-<version>-linux-amd64.tar.gz` | Archive containing `bin/<repo>` plus LICENSE/README |
| `checksums.txt` | Single combined checksum file |
| `checksums.txt.sig` / `checksums.txt.pem` | Cosign keyless signature over the checksums |
| SBOM(s) | syft, one per archive |

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `go-version` | string | `""` | No | Go version override; empty reads the `go` directive from `go-version-file` |
| `go-version-file` | string | `"go.mod"` | No | `go.mod` that sets the Go version when `go-version` is empty, so the release binary uses the toolchain CI tested |
| `goreleaser-version` | string | `"~> v2"` | No | GoReleaser **CLI** version constraint |

> `goreleaser-version` constrains the GoReleaser CLI (v2), which is independent of the `goreleaser-action` major pinned inside the workflow. Do not try to "align" the two numbers.

### Permissions

The caller must grant at least:

```yaml
permissions:
  contents: write   # create the Release and upload assets
  id-token: write   # cosign keyless (OIDC) signing
```

No explicit secrets are required — the workflow uses the automatic `GITHUB_TOKEN`.

### Usage

```yaml
jobs:
  release-binary:
    if: startsWith(github.ref, 'refs/tags/v')
    uses: duynhlab/gha-workflows/.github/workflows/goreleaser.yml@<sha> # main
    permissions:
      contents: write
      id-token: write
```

---

# Code quality

## sonarqube.yml

**Purpose:** SonarQube Cloud (or self-hosted SonarQube Server) analysis — the SAST layer for every repository
**Features:** Go coverage (unit + optional integration) and JavaScript/TypeScript LCOV coverage, Quality Gate check, configurable exclusions, region or server URL

SonarQube analyzes the source in every language it supports, GitHub Actions YAML included,
which is why [`security.yml`](#securityyml) runs no CodeQL.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `project-key` | string | - | **Yes** | SonarQube project key (e.g. `org_project-name`) |
| `organization` | string | `""` | For Cloud | SonarQube Cloud organization. Required unless `host-url` is set; leave empty for SonarQube Server |
| `region` | string | `"us"` | No | SonarQube Cloud region of the organization: `us` (`https://sonarqube.us`), `au` (`https://sonarqube.au`) or `eu` (`https://sonarcloud.io`). Any other value fails the job. The token must come from the same region |
| `host-url` | string | `""` | No | SonarQube Server URL for a self-hosted server. When set it wins over `region` |
| `sources` | string | `"."` | No | Comma-separated source directories |
| `exclusions` | string | `"**/vendor/**,**/node_modules/**,**/*_test.go,**/testdata/**"` | No | Patterns excluded from analysis entirely |
| `coverage-exclusions` | string | *(see below)* | No | Paths excluded from the **coverage % only** — still analyzed for bugs and smells |
| `coverage-path` | string | `"coverage.out"` | No | Path to Go coverage file |
| `artifact-name` | string | `"coverage-report"` | No | Artifact holding the coverage report uploaded by `check.yml`'s `Test` job: `coverage.out` (Go) or `lcov.info` (Node). `""` skips the download — a repository without tests |
| `lcov-path` | string | `"lcov.info"` | No | LCOV report (JavaScript/TypeScript) after the download |
| `integration-coverage` | boolean | `false` | No | Merge `coverage-integration.out` from `check.yml`'s `Integration Test` job into the report |
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `quality-gate-wait` | boolean | `true` | No | Wait for Quality Gate result |
| `quality-gate-timeout` | number | `300` | No | Quality Gate polling timeout (seconds) |
| `fail-on-quality-gate` | boolean | `true` | No | Fail the job if the Quality Gate fails |

Coverage report paths (`sonar.go.coverage.reportPaths`, `sonar.javascript.lcov.reportPaths`)
are passed only for report files that exist, so a caller with no coverage —
`artifact-name: ''` — passes none.

For Node, `check.yml` uploads the single LCOV file, and a single file uploads without its
folders: the report lands as `lcov.info` at the root of the download, which is
`lcov-path`'s default. Its `SF:` paths still resolve, because both jobs check out to the
same workspace path. Add the test files to `exclusions`, or they count as uncovered
source.

Default `coverage-exclusions` — bootstrap, wiring, migrations and mocks, which drag the coverage number down without saying anything about test quality:

```
**/cmd/**,**/internal/core/database.go,**/db/migrations/**,**/mocks/**,**/*_mock.go
```

### Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `SONAR_TOKEN` | **Yes** | Token from the organization's region, or from the SonarQube Server (a `sonarcloud.io` token is rejected by `sonarqube.us` and the reverse) |

### Usage

**Go service (US region, the default):**
```yaml
jobs:
  check:
    uses: duynhlab/gha-workflows/.github/workflows/check.yml@<sha> # main
    with:
      command-test: 'go test -race -coverprofile=coverage.out -covermode=atomic ./...'
      integration: true

  sonar:
    needs: [check]
    uses: duynhlab/gha-workflows/.github/workflows/sonarqube.yml@<sha> # main
    with:
      project-key: my-org_my-project
      organization: my-org
      integration-coverage: true
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

**Node SPA with Vitest coverage** (`command-test` writes `coverage/lcov.info`):
```yaml
  check:
    uses: duynhlab/gha-workflows/.github/workflows/check.yml@<sha> # main
    with:
      language: node
      command-test: 'npm run test:coverage'

  sonar:
    needs: [check]
    uses: duynhlab/gha-workflows/.github/workflows/sonarqube.yml@<sha> # main
    with:
      project-key: my-org_my-spa
      organization: my-org
      exclusions: '**/node_modules/**,**/dist/**,**/*.test.ts,**/*.test.tsx'
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

**Node SPA without tests:**
```yaml
  sonar:
    needs: [check]
    uses: duynhlab/gha-workflows/.github/workflows/sonarqube.yml@<sha> # main
    with:
      project-key: my-org_my-spa
      organization: my-org
      artifact-name: ''   # no coverage to download
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

**Self-hosted SonarQube Server:**
```yaml
    with:
      project-key: my-project
      host-url: https://sonarqube.example.internal   # organization not needed
```

---

# Infrastructure

## tf-lint.yml

**Purpose:** Terraform validation and linting
**Features:** `terraform fmt` check, TFLint analysis with plugin caching

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `tflint_config_path` | string | - | No | Custom path to `.tflint.hcl` config |
| `tflint_minimum_failure_severity` | string | `"warning"` | No | Minimum severity to cause failure |
| `tflint_force` | boolean | `false` | No | Force TFLint to return exit code 0 |

### Usage

```yaml
jobs:
  terraform-check:
    uses: duynhlab/gha-workflows/.github/workflows/tf-lint.yml@<sha> # main
    with:
      tflint_minimum_failure_severity: 'error'
```

---

# Housekeeping

## delete-workflow-runs.yml

**Purpose:** Delete finished Actions runs in the calling repository
**Trigger:** `workflow_dispatch`, or `workflow_call` from a caller you run by hand
**Features:** Retain window, dry run, skips the run that is executing this workflow

GitHub has no bulk-delete API. The workflow lists runs, then sends one DELETE per run.
Runs that are still queued or in progress are left alone. `dry_run` defaults to `true`,
so the first run only prints what it would delete.

`retain_days: 0` deletes every finished run. The default is 30 days.

The caller must grant `actions: write`. No secrets are required — the job uses
`GITHUB_TOKEN`.

### Inputs

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `retain_days` | number | `30` | No | Delete finished runs older than this many days. `0` deletes every finished run |
| `dry_run` | boolean | `true` | No | Log matching runs and do not delete them |

### Usage

Run it from this repository's Actions tab to clean **this** repository.

To clean a service repository, copy [examples/delete-workflow-runs.yml](../examples/delete-workflow-runs.yml)
and run that workflow by hand:

```yaml
jobs:
  delete-runs:
    uses: duynhlab/gha-workflows/.github/workflows/delete-workflow-runs.yml@<sha> # main
    with:
      retain_days: 30
      dry_run: false
    permissions:
      actions: write
      contents: read
```

---

# Deprecated

These workflows are replaced by the language-aware ones above. They stay in the repository
until no caller remains, so a caller pinned to an older SHA keeps working; do not start new
callers on them.

| Deprecated | Replacement | Migrating |
|------------|-------------|-----------|
| `go-check.yml` | [`check.yml`](#checkyml) | Same inputs and job names; `check.yml` adds `language` and `node-version`. Renaming the caller job `go-check` → `check` renames the check `go-check / Test` → `check / Test`: update the ruleset in the same change |
| `go-security.yml` | [`security.yml`](#securityyml) | CodeQL is gone (`codeql-*` and `scan-actions` inputs), and the license / waiver inputs are not exposed. The caller grants only `contents: read` and `security-events: write` |
| `codeql.yml` | none — [`sonarqube.yml`](#sonarqubeyml) covers SAST | Delete the caller job, and any CodeQL Code Scanning merge-protection rule that depends on it |
| `docker-build-go.yml`, `docker-build-node.yml` | [`build.yml`](#buildyml) | Identical inputs, outputs and tags; change the file name. The job name changes from `Build & Push` to `Build`. Name the caller job `build` |

## go-check.yml (deprecated)

Replaced by [`check.yml`](#checkyml). Inputs and jobs are those of `check.yml` without
`language` and `node-version`, with `command-test` **required**; it runs the Go steps only.

## go-security.yml (deprecated)

Replaced by [`security.yml`](#securityyml). CodeQL Go + Govulncheck + Dependency Review behind
a `Security Gate` job. It takes the inputs of `security.yml` except `language`, plus:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `codeql-queries` | string | `"security-extended"` | CodeQL query suite |
| `codeql-build-mode` | string | `"autobuild"` | `autobuild` or `manual` |
| `codeql-manual-build-command` | string | `""` | Required when `codeql-build-mode: manual` |
| `scan-actions` | boolean | `false` | Also run CodeQL on the repo's GitHub Actions workflows |
| `allowed-licenses` | string | `""` | License allowlist. Empty = license check skipped |
| `license-enforce` | boolean | `false` | Block on license violations instead of warning |
| `allowed-ghsas` | string | `""` | Advisory IDs waived in Dependency Review |
| `allowed-dependencies-licenses` | string | `""` | purls exempt from the license policy |

The caller granted `actions: read`, `contents: read`, `pull-requests: read`,
`security-events: write`.

## codeql.yml (deprecated)

No replacement: SAST is [`sonarqube.yml`](#sonarqubeyml). It ran one CodeQL analysis for one
language with SARIF category `/language:<lang>`.

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `runs-on` | string | `"ubuntu-latest"` | No | Runner type |
| `language` | string | - | **Yes** | CodeQL language, e.g. `go`, `actions` |
| `build-mode` | string | - | **Yes** | `autobuild`, `none`, or `manual` |
| `queries` | string | `"security-extended"` | No | Query suite |
| `go-version-file` | string | `"go.mod"` | No | Used only when `language: go` |
| `manual-build-command` | string | `""` | No | Required when `build-mode: manual` |

## docker-build-go.yml and docker-build-node.yml (deprecated)

Replaced by [`build.yml`](#buildyml). Both have exactly the inputs, outputs, tagging and
scan behaviour documented there. Only the names differ: their job is `Build & Push`, so the
check name changes from `<job id> / Build & Push` to `<job id> / Build` on migration.
