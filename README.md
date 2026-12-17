# .github

Organisation-wide configuration for NHS Leadership Academy repositories: shared Renovate presets, reusable workflows and default community health files.

This repository is public. Keep everything in it generic: no account IDs, ARNs, hostnames, IP ranges, secret names that reveal infrastructure, or other details about our infrastructure.

## What lives here

| Path | What it is |
| --- | --- |
| [`renovate/`](renovate/) | Shared [Renovate](https://docs.renovatebot.com/) presets |
| [`.github/workflows/secret-scan.yml`](.github/workflows/secret-scan.yml) | Reusable TruffleHog secret-scanning workflow |
| [`.github/workflows/laravel-image-build*.yml`](.github/workflows/), [`.github/workflows/helm-release-deploy.yml`](.github/workflows/helm-release-deploy.yml) | Reusable build and deploy workflows for the Laravel apps |
| [`SECURITY.md`](SECURITY.md), [`.github/pull_request_template.md`](.github/pull_request_template.md), [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Default community health files. GitHub uses these for any repo in the organisation that doesn't have its own |

## Renovate presets

Every repo should extend `default`, then add the presets for the ecosystems it uses.

| Preset | `extends` string | What it does |
| --- | --- | --- |
| [`default`](renovate/default.json) | `local>NHSLeadership/.github//renovate/default` | `config:recommended`, semantic commits, Europe/London timezone, weekday 9am–5pm schedule, `rangeStrategy: bump`, `dependencies` label, OSV and GitHub vulnerability alerts (raised immediately, labelled `security`, never automerged), weekly lock file maintenance, and GitHub Actions pinning (below) |
| [`composer`](renovate/composer.json) | `local>NHSLeadership/.github//renovate/composer` | Ignores `php` and `ext-*`; groups patches (automerged after 3 days) and minors; majors need approval on the Dependency Dashboard |
| [`npm`](renovate/npm.json) | `local>NHSLeadership/.github//renovate/npm` | Ignores `engines`; same patch/minor/major handling as composer |
| [`docker`](renovate/docker.json) | `local>NHSLeadership/.github//renovate/docker` | Dockerfile and Compose images; same patch/minor/major handling, with digest bumps automerged alongside patches |
| [`python`](renovate/python.json) | `local>NHSLeadership/.github//renovate/python` | `pyproject.toml` and `requirements.txt`; same patch/minor/major handling |
| [`go`](renovate/go.json) | `local>NHSLeadership/.github//renovate/go` | Runs `go mod tidy`; same patch/minor/major handling |
| [`terraform`](renovate/terraform.json) | `local>NHSLeadership/.github//renovate/terraform` | Groups each provider's version constraint and lock file bump into one PR |

### GitHub Actions

The default preset pins every action (and reusable workflow) to a full commit SHA with the exact version in a comment, using Renovate's [`helpers:pinGitHubActionDigestsToSemver`](https://docs.renovatebot.com/presets-helpers/#helperspingithubactiondigeststosemver):

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

Updates to actions:

- arrive on the 1st and 15th of each month, between 6am and 10am
- wait until a release has been out for 14 days, and skip any version that hasn't
- are grouped into one **github actions** PR, which is never automerged. Majors get their own PRs
- are automerged only for patch releases of `actions/*`, `aws-actions/*` and `docker/*`, in a separate **github actions (trusted publishers)** PR
- get a separate **github actions (moved tags)** PR, with a warning, if an exact version tag starts pointing at a different commit

Security fixes ignore the schedule and the 14-day wait, but are never automerged in any ecosystem. Renovate only allows `vulnerabilityAlerts` at the top level of a config, and its settings override `packageRules`, so we can't automerge security fixes for other ecosystems without also automerging them for third-party actions.

### Using the presets

Replace a repo's `renovate.json` with something like:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "local>NHSLeadership/.github//renovate/default",
    "local>NHSLeadership/.github//renovate/composer",
    "local>NHSLeadership/.github//renovate/npm",
    "local>NHSLeadership/.github//renovate/docker"
  ]
}
```

Anything a repo sets itself overrides the presets, and its own `packageRules` are applied after theirs. For example, to keep working on a `develop` branch and stop maintaining lock files:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>NHSLeadership/.github//renovate/default"],
  "baseBranchPatterns": ["develop"],
  "lockFileMaintenance": { "enabled": false }
}
```

To pin Docker images to digests as well, add Renovate's built-in `docker:pinDigests` preset.

Changes to presets here affect every repo that extends them the next time Renovate runs, so check the impact before merging.

## Secret scanning

Add a job that calls the reusable workflow, pinned to a commit of this repo:

```yaml
jobs:
  secret-scan:
    permissions:
      contents: read
    uses: NHSLeadership/.github/.github/workflows/secret-scan.yml@<commit-sha> # main
```

It checks out the repo with full history and runs TruffleHog over the new commits in the push or pull request, failing if it finds verified or unknown secrets. Pass `extra-args` to change the TruffleHog options.

## Laravel app build and deploy

Three reusable workflows replace the near-identical `build.yaml`, `build-pr.yaml` and `deploy.yaml` in the Laravel app repos. Only `project` is required. The other inputs default to the layout those repos share.

Pass secrets explicitly (not `secrets: inherit`), and grant the calling job the permissions shown: a reusable workflow can't have more than its caller grants.

### `laravel-image-build.yml`

Builds the image and pushes it to ECR (eu-west-2) as `<branch>-<sha>`. On `main`, it then sets that tag in the app's staging Argo CD application.

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions: {}

jobs:
  build:
    permissions:
      contents: read
      id-token: write
    uses: NHSLeadership/.github/.github/workflows/laravel-image-build.yml@<sha> # main
    with:
      project: certificates
    secrets:
      AWS_ECR_ACCOUNT_ID: ${{ secrets.AWS_ECR_ACCOUNT_ID }}
      AWS_OIDC_ROLE_ARN_ECR: ${{ secrets.AWS_OIDC_ROLE_ARN_ECR }}
      CICD_APP_ID: ${{ secrets.CICD_APP_ID }}
      CICD_APP_PKEY: ${{ secrets.CICD_APP_PKEY }}
```

| Input | Default or purpose |
| --- | --- |
| `project` (required) | ECR repository name; also used in the Argo CD path and commit message |
| `dockerfile` | `docker/Dockerfile` |
| `context` | `.` |
| `platforms` | `linux/amd64,linux/arm64` |
| `deploy-to-staging` | `true` |
| `argocd-repository` | `argocd` |
| `argocd-staging-file` | `charts/staging-apps/templates/<project>/main.yaml` |

Secrets: `AWS_ECR_ACCOUNT_ID` and `AWS_OIDC_ROLE_ARN_ECR` are required. `CICD_APP_ID` and `CICD_APP_PKEY` are needed when deploying to staging. Output: `image-tag`.

### `laravel-image-build-pr.yml`

Builds a pull request's head commit and pushes it as `<branch_slug>-<head_sha>`, the tag Argo CD's pull request generator deploys. It only builds when the PR has the `build` label, or when the caller was started by `workflow_dispatch`.

```yaml
on:
  pull_request:
    types: [labeled, synchronize, reopened]
  workflow_dispatch:
    inputs:
      pr_number:
        description: Pull request number
        required: true
        type: number

permissions: {}

jobs:
  build:
    permissions:
      contents: read
      id-token: write
      pull-requests: read
    uses: NHSLeadership/.github/.github/workflows/laravel-image-build-pr.yml@<sha> # main
    with:
      project: certificates
      pr-number: ${{ github.event.pull_request.number || inputs.pr_number }}
    secrets:
      AWS_ECR_ACCOUNT_ID: ${{ secrets.AWS_ECR_ACCOUNT_ID }}
      AWS_OIDC_ROLE_ARN_ECR: ${{ secrets.AWS_OIDC_ROLE_ARN_ECR }}
```

| Input | Default or purpose |
| --- | --- |
| `project` (required) | ECR repository name |
| `pr-number` (required) | Pull request to build |
| `build-label` | `build` |
| `dockerfile` | `docker/Dockerfile` |
| `context` | `.` |
| `platforms` | `linux/amd64,linux/arm64` |

Secrets: `AWS_ECR_ACCOUNT_ID` and `AWS_OIDC_ROLE_ARN_ECR` (both required). Output: `image-tag`.

### `helm-release-deploy.yml`

When a release is published, sets the chart's `image.tag` to `main-<release commit sha>` and `appVersion` to the release tag, and bumps the chart's patch version in `helm-charts`.

```yaml
on:
  release:
    types: [published]

permissions: {}

jobs:
  deploy:
    permissions: {}
    uses: NHSLeadership/.github/.github/workflows/helm-release-deploy.yml@<sha> # main
    with:
      project: certificates
    secrets:
      CICD_APP_ID: ${{ secrets.CICD_APP_ID }}
      CICD_APP_PKEY: ${{ secrets.CICD_APP_PKEY }}
```

| Input | Default or purpose |
| --- | --- |
| `project` (required) | Used in the chart path and commit message |
| `chart-path` | `charts/<project>` |
| `helm-charts-repository` | `helm-charts` |
| `release-tag` | The published release's tag |
| `image-tag` | `main-<release commit sha>` |

Secrets: `CICD_APP_ID` and `CICD_APP_PKEY` (both required).

## Checks on this repo

[CI](.github/workflows/ci.yml) validates the presets with `renovate-config-validator`, lints the workflows with [actionlint](https://github.com/rhysd/actionlint) and [zizmor](https://docs.zizmor.sh/), and runs the secret scan. To run the same checks locally:

```sh
npx --yes --package renovate -- renovate-config-validator --strict --no-global renovate.json renovate/*.json
actionlint
uvx zizmor .
```
