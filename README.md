# dowhaus Organization Defaults

Shared CI workflows, linter configurations, and Renovate presets for `dowhaus` repositories.

## Contents

- [`default.json`](default.json): Organization Renovate preset (`"extends": ["github>dowhaus/.github"]`).
- [`.golangci.yml`](.golangci.yml): Shared `golangci-lint` v2 configuration (`gofmt`, Go best practices, no `init()`, `_test` package enforcement, `log/slog` preference, no local `replace` directives).
- [`.github/workflows/go-ci.yml`](.github/workflows/go-ci.yml): Reusable CI workflow running `gofmt`, `gopls check`, `golangci-lint`, `dowhaus-lint`, `go vet`, `-race` tests with a `100.0%` coverage gate across non-`cmd` packages, and Conventional Commits PR title checks (`semantic-pr`).
- [`.github/workflows/release-please.yml`](.github/workflows/release-please.yml): Reusable `release-please` workflow (outputs `release_created` and `tag_name`).
- [`.github/workflows/docker.yml`](.github/workflows/docker.yml): Reusable multi-arch (`linux/amd64`, `linux/arm64`) Docker build and push workflow targeting `ghcr.io`.
- [`.github/workflows/go-release.yml`](.github/workflows/go-release.yml): Reusable cross-platform Go binary build and release-asset upload workflow (`linux`/`darwin` `amd64`/`arm64`).
- [`.github/workflows/sync-repo-settings.yml`](.github/workflows/sync-repo-settings.yml): Manual (`workflow_dispatch`) org sweep enabling `delete_branch_on_merge` across non-archived `dowhaus` repos (requires an `ORG_ADMIN_TOKEN` secret since GitHub has no org-wide toggle for auto-deleting merged head branches).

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
  packages: write

jobs:
  release-please:
    uses: dowhaus/.github/.github/workflows/release-please.yml@main

  binaries:
    needs: release-please
    if: needs.release-please.outputs.release_created == 'true'
    uses: dowhaus/.github/.github/workflows/go-release.yml@main
    with:
      binary-name: mytool
      tag: ${{ needs.release-please.outputs.tag_name }}

  docker:
    needs: release-please
    if: needs.release-please.outputs.release_created == 'true'
    uses: dowhaus/.github/.github/workflows/docker.yml@main
    with:
      tag: ${{ needs.release-please.outputs.tag_name }}
```
