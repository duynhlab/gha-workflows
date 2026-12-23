# Shared GA - Reusable Workflows

> Centralized reusable workflows for consistent CI/CD across all repositories

## Quick Start

One set of workflows serves Go and Node repositories; `language` picks the steps
(default `go`). Every repository therefore reports the same check names, such as
`check / Test`, and one ruleset fits all of them.

```yaml
name: Check

on:
  pull_request:
    branches: [dev, main]

jobs:
  check:
    uses: duynhlab/gha-workflows/.github/workflows/check.yml@<sha> # main
    with:
      language: go            # or node
      command-test: 'go test -race -coverprofile=coverage.out ./...'
      lint: true

  security:
    uses: duynhlab/gha-workflows/.github/workflows/security.yml@<sha> # main
    with:
      language: go            # or node
    permissions:
      contents: read
      security-events: write
```

Pin every call to a commit SHA of `main` and let Dependabot bump it. Complete
caller workflows: **[examples/](examples/)**.

## Available Workflows

| Workflow | Purpose | Features |
|----------|---------|----------|
| **[check.yml](.github/workflows/check.yml)** | Test and lint, Go or Node | `language: go \| node`; jobs `Test`, `Lint`, `Integration Test` (Go), coverage summary; coverage artifact for Sonar (Go `coverage.out`, Node LCOV) |
| **[security.yml](.github/workflows/security.yml)** | Dependency security, Go or Node | Govulncheck (Go) + Dependency Review (PRs) behind one `Security Gate` check; no CodeQL (SonarQube covers SAST) |
| **[build.yml](.github/workflows/build.yml)** | Image build, any language | Builds the repository's Dockerfile; scan-before-push for amd64, arm64 scanned by digest after the push; builds once per source tree (`tree-<hash>`): a later push reuses the image and a `v*` tag only adds `X.Y.Z` and `X.Y` to it; no `latest` |
| **[pr-checks.yml](.github/workflows/pr-checks.yml)** | PR handling | Branch validation (`dev`, `main`, promotion PRs), CODEOWNERS, Slack notifications |
| **[gitleaks.yml](.github/workflows/gitleaks.yml)** | Secret scanning (source) | Gitleaks CLI, PR diff / full scan, redacted output, SARIF |
| **[sonarqube.yml](.github/workflows/sonarqube.yml)** | SonarQube Cloud analysis | `region` (default `us`) or `host-url`, Go coverage (unit + integration), Node LCOV coverage, Quality Gate |
| **[trivy-scan.yml](.github/workflows/trivy-scan.yml)** | Image vulnerability report | Trivy post-push scan, SARIF, Google Sheets reporting |
| **[docker-sign.yml](.github/workflows/docker-sign.yml)** | Cosign image signing | Keyless OIDC signing |
| **[goreleaser.yml](.github/workflows/goreleaser.yml)** | Go binary release (on `v*` tags) | Archives, `checksums.txt`, cosign signature, syft SBOMs |
| **[tf-lint.yml](.github/workflows/tf-lint.yml)** | Terraform validation | Format check, TFLint analysis |
| **[status.yml](.github/workflows/status.yml)** | Build notifications | Slack, Google Sheets, job summaries |
| **[delete-workflow-runs.yml](.github/workflows/delete-workflow-runs.yml)** | Delete old Actions runs | Manual cleanup, retain window, dry run by default |

`security.yml` calls **[govulncheck.yml](.github/workflows/govulncheck.yml)** and
**[dependency-review.yml](.github/workflows/dependency-review.yml)**; they stay as
building blocks. Dependency Review needs the repository's dependency graph turned on.

### Deprecated

`go-check.yml`, `go-security.yml`, `codeql.yml`, `docker-build-go.yml` and
`docker-build-node.yml` are replaced by the three workflows above and will be removed
once no repository calls them. A caller pinned to an older SHA keeps working.

## Documentation

| Document | What's in it |
|----------|--------------|
| **[docs/workflows.md](docs/workflows.md)** | Reference — inputs, outputs, secrets, usage for every workflow |
| **[docs/actions.md](docs/actions.md)** | Composite actions used internally |
| **[docs/architecture.md](docs/architecture.md)** | Pipeline diagrams: PR, push to main, scheduled scan |
| **[docs/configuration.md](docs/configuration.md)** | Required secrets, prerequisites, CODEOWNERS |
| **[docs/troubleshooting.md](docs/troubleshooting.md)** | Common failures and fixes |
| **[examples/](examples/)** | Copy-paste caller workflows for a Go service and a Node SPA |

Start at **[docs/](docs/)** for the full index.

## Required Secrets

`SLACK_BOT_TOKEN` and `SONAR_TOKEN` are required by the workflows that use them;
`GSHEET_CLIENT_EMAIL` / `GSHEET_PRIVATE_KEY` are optional for Google Sheets reporting. The
security workflows need **no secrets at all**.

Full table and setup steps: [docs/configuration.md](docs/configuration.md#required-secrets).
