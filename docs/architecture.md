# Architecture

How the reusable workflows in this repository fit together. This is the single source for
repository-level pipeline diagrams — per-example diagrams live in
[../examples/README.md](../examples/README.md).

- Workflow inputs and outputs — [workflows.md](workflows.md)
- Security policy and rollout — [security.md](security.md)

## One pipeline for every language

Three workflows take a `language` input or need none, so a Go service and a Node SPA run the
same pipeline and report the same check names:

| Stage | Workflow | Go | Node |
|-------|----------|----|------|
| Test and lint | `check.yml` | `go test`, golangci-lint, integration tests | `npm ci`, `npm run build`, `npm run lint` |
| Dependency security | `security.yml` | Govulncheck + Dependency Review | Dependency Review |
| Image | `build.yml` | The repository's Dockerfile | The repository's Dockerfile |

The rest — `gitleaks.yml`, `sonarqube.yml`, `trivy-scan.yml`, `docker-sign.yml`,
`status.yml` — is language-independent. `goreleaser.yml` is Go only.

## Builder interface

`build.yml` builds whatever the Dockerfile describes and exposes `tags`, `digest` and
`scan-status`; the sign and report workflows consume those outputs only.

```mermaid
flowchart TD
    subgraph build ["build.yml"]
        LOAD["Build runner platform<br/>(--load)"]
        SCAN["Trivy pre-push scan"]
        PUSH["Build all platforms<br/>push index"]
        ARM["Trivy arm64 scan<br/>by digest"]
        LOAD --> SCAN
        SCAN -->|"no block-severity finding"| PUSH
        PUSH --> ARM
    end
    SCAN -.->|"blocked"| STOP["Image not pushed"]
    ARM -.->|"finding: job fails"| NOSIGN["Image not signed"]
    ARM -->|"outputs: tags, digest"| SIGN["docker-sign.yml"]
    PUSH -.->|"optional, scan-status == pass"| TRIVY_RPT["trivy-scan.yml<br/>(SARIF report)"]
```

Tags are immutable: `sha-<short>` on branches, `X.Y.Z` and `X.Y` on `v*` tags, no `latest`,
no branch-name tag. Each source tree is built once (`tree-<hash>`); a `v*` tag adds its
version to that existing digest instead of building again. See
[workflows.md — build.yml](workflows.md#build-once-per-source-tree).

## Overall CI flow

```mermaid
flowchart TD
    subgraph pr ["Pull request and push"]
        PRCHECKS["pr-checks.yml<br/>(PR only)"]
        CHECK["check.yml"]
        SEC["security.yml"]
        GITLEAKS["gitleaks.yml"]
        SONAR["sonarqube.yml"]
    end

    subgraph push ["Push and v* tag only"]
        BUILD["build.yml"]
        TRIVY_RPT["trivy-scan.yml<br/>(optional report)"]
        SIGN["docker-sign.yml"]
        RELEASE["goreleaser.yml<br/>(Go, v* tags)"]
    end

    NOTIFY["status.yml"]

    CHECK --> SONAR
    GITLEAKS --> SONAR
    CHECK --> BUILD
    SONAR --> BUILD
    BUILD --> SIGN
    BUILD -.-> TRIVY_RPT
    CHECK --> RELEASE
    SONAR --> RELEASE

    PRCHECKS --> NOTIFY
    CHECK --> NOTIFY
    SEC --> NOTIFY
    GITLEAKS --> NOTIFY
    SONAR --> NOTIFY
    BUILD --> NOTIFY
    SIGN --> NOTIFY
    TRIVY_RPT --> NOTIFY
    RELEASE --> NOTIFY
```

> `security.yml` runs **in parallel** with `check`, `gitleaks` and `sonarqube` — it is not
> chained behind Sonar, which would add its full duration to the critical path. `build` waits
> for it, so a blocking Govulncheck finding prevents the image from ever being pushed.

## Pull request

Tests, secret scanning, dependency scanning and SonarQube run; nothing is pushed.

```mermaid
flowchart TD
    PR["pr-checks.yml"]
    CHECK["check.yml<br/>Test · Lint · Integration Test"]
    GITLEAKS["gitleaks.yml<br/>diff of the PR"]
    SONAR["sonarqube.yml<br/>SAST + coverage"]

    subgraph sec ["security.yml"]
        GOVULN["govulncheck<br/>(Go)"]
        DEPREV["dependency-review"]
        GATE["Security Gate"]
        GOVULN --> GATE
        DEPREV --> GATE
    end

    CHECK --> SONAR
    GITLEAKS --> SONAR

    CHECK -->|"check / Test"| MERGE["Merge<br/>(ruleset: required checks)"]
    GATE -.->|"security / Security Gate<br/>(recommended)"| MERGE

    PR --> NOTIFY["status.yml"]
    CHECK --> NOTIFY
    GITLEAKS --> NOTIFY
    SONAR --> NOTIFY
    GATE --> NOTIFY
```

The fleet ruleset requires `check / Test`; `security / Security Gate`,
`gitleaks / Gitleaks Scan` and the SonarQube Quality Gate can be required per repository.
Do **not** require `notify`. Ruleset details: [security.md](security.md#branch-ruleset).

## Push and release tag

Full pipeline: check and scan, build with the integrated image scan, sign, and on a `v*` tag
also release the Go binaries. If a scan fails the image is not pushed (amd64 pre-push scan)
or not signed (arm64 scan after the push).

```mermaid
flowchart TD
    CHECK["check.yml"]
    SEC["security.yml<br/>(Dependency Review skipped)"]
    GITLEAKS["gitleaks.yml<br/>history of the pushed commit"]
    SONAR["sonarqube.yml"]

    BUILD["build.yml<br/>sha-&lt;short&gt; or X.Y.Z + X.Y"]
    SIGN["docker-sign.yml"]
    TRIVY_RPT["trivy-scan.yml<br/>(SARIF report, optional)"]
    RELEASE["goreleaser.yml<br/>(v* tags, Go)"]
    FAIL["Image not pushed / not signed"]

    CHECK --> SONAR
    GITLEAKS --> SONAR
    CHECK --> BUILD
    SONAR --> BUILD
    BUILD -->|"scans pass"| SIGN
    BUILD -.->|"optional"| TRIVY_RPT
    BUILD -.->|"scan fails"| FAIL
    SEC -.->|"Security Gate fails"| FAIL
    CHECK --> RELEASE
    SONAR --> RELEASE

    BUILD --> NOTIFY["status.yml"]
    SIGN --> NOTIFY
    TRIVY_RPT --> NOTIFY
    RELEASE --> NOTIFY
```

> `build` waits for `check` and `sonar`, not for `security`. A Govulncheck failure turns the
> run red and `notify` reports it, but an image built from tested code is still pushed: a new
> advisory should not hold back a build, and the pull request already ran the same gate. The
> image Trivy gate, SBOM and Cosign are a separate supply-chain layer.

## Scheduled security scan

Weekly dependency re-scan, decoupled from the build so it can never push an image or trigger
a deployment.

```mermaid
flowchart LR
    CRON["schedule: '17 2 * * 1'<br/>+ workflow_dispatch"] --> SEC3["security.yml"]
    SEC3 --> GV3["Govulncheck<br/>(Go)"]
    SEC3 -.->|"skipped: not a PR"| DR3["Dependency Review"]
    GV3 --> TAB["GitHub Security tab"]
    GV3 --> GATE3["Security Gate"]
    DR3 -.-> GATE3
```

Use a weekly cron with a staggered minute (17 / 29 / 41) across repository groups — a daily
`0 2 * * *` across dozens of repositories creates a thundering herd on the runners.
