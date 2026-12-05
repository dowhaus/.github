# dowhaus Organization Defaults

Shared CI workflows, linter configurations, and Renovate presets for `dowhaus` repositories.

## Contents

- [`default.json`](default.json): Organization Renovate preset (`"extends": ["github>dowhaus/.github"]`).
- [`.golangci.yml`](.golangci.yml): Shared `golangci-lint` v2 configuration (`gofmt`, Go best practices, no `init()`, `_test` package enforcement, `log/slog` preference, no local `replace` directives).
- [`.github/workflows/go-ci.yml`](.github/workflows/go-ci.yml): Reusable CI workflow running `gofmt`, `gopls check`, `golangci-lint`, `dowhaus-lint`, `go vet`, `-race` tests with a `100.0%` coverage gate across non-`cmd` packages, and Conventional Commits PR title checks (`semantic-pr`).
- [`.github/workflows/release-please.yml`](.github/workflows/release-please.yml): Reusable `release-please` workflow.

## Caller Workflow Example

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  contents: read
  pull-requests: read

jobs:
  ci:
    uses: dowhaus/.github/.github/workflows/go-ci.yml@main
```

`.github/workflows/release-please.yml`:

```yaml
name: Release Please

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    uses: dowhaus/.github/.github/workflows/release-please.yml@main
```
