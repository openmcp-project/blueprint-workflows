[![REUSE status](https://api.reuse.software/badge/github.com/openmcp-project/blueprint-workflows)](https://api.reuse.software/info/github.com/openmcp-project/blueprint-workflows)

# blueprint-workflows

Reusable GitHub Workflows and Actions for [OpenManagedControlPlane (OpenMCP)](https://github.com/openmcp-project) blueprints and building blocks. They render Kubernetes manifests from Helm charts and Kustomize overlays, commit the rendered YAML into a `manifests/` folder, and run quality gates: lint, validate, version bump, helm-docs. Every infrastructure change then shows up as a reviewable diff in a pull request. Target consumers are repos shaped like [openmcp-project/blueprints](https://github.com/openmcp-project/blueprints) and [openmcp-project/blueprint-building-blocks](https://github.com/openmcp-project/blueprint-building-blocks) that deliver with [Flux](https://github.com/fluxcd/flux2).

See [this pull request](https://github.com/openmcp-project/blueprints/pull/47) for a live example.

## What it does

- Discovers every Helm chart and Kustomize project in the repo and writes a listing (`helm-chart-listing.yaml`, `kustomize-listing.yaml`).
- Builds chart dependencies, runs `helm lint`, and validates the rendered manifests in strict mode.
- Bumps the version of every modified Helm chart (`Chart.yaml`) and Kustomize project (`.version`).
- Generates a per-chart `README.md` from `values.yaml` comments with [helm-docs](https://github.com/norwoodj/helm-docs).
- Templates every chart into `manifests/` and commits it, so the PR shows the Kubernetes change as a YAML diff.
- Renders multiple environments from one chart: separate value files produce prefixed folders like `dev.<chart>` and `prod.<chart>`.

## How it fits together

A pull request in a consumer repo calls `.github/workflows/git-pr-status-checks.yml` through `workflow_call`. That workflow runs the action chain in order, commits the rendered manifests back to the PR branch, and sets the final commit status. Reviewers read the manifest diff. On merge, Flux delivers the manifests to the cluster.

```mermaid
flowchart LR
  PR["Consumer repo<br/>pull request"] --> WF["git-pr-status-checks.yml<br/>(reusable workflow)"]
  WF --> LIST["helm-chart/listing +<br/>kustomize/listing"]
  LIST --> DEP["helm-chart/dep-build"]
  DEP --> LINT["helm-chart/linting"]
  LINT --> VAL["manifest-validation<br/>(helm + kustomize)"]
  VAL --> VER["version-bump"]
  VER --> DOCS["helm-chart/docs"]
  DOCS --> TPL["k8s-manifest-templating<br/>writes manifests/"]
  TPL --> COMMIT["Commit manifests/<br/>to PR branch"]
  COMMIT --> STATUS["Set commit status"]
  STATUS --> FLUX["Flux delivers<br/>on merge"]
```

## Quickstart

Add a workflow to your consumer repo as `.github/workflows/pr-checks.yml` that calls the reusable workflow on pull requests:

```yaml
name: PR Checks

on:
  pull_request:

jobs:
  pr-status-check:
    uses: openmcp-project/blueprint-workflows/.github/workflows/git-pr-status-checks.yml@main
```

To pull charts from a private Helm repository, pass the repo inputs and credentials:

```yaml
jobs:
  pr-status-check:
    uses: openmcp-project/blueprint-workflows/.github/workflows/git-pr-status-checks.yml@main
    with:
      HELM_REPO_NAME: my-charts
      HELM_REPO_URL: https://charts.example.com
    secrets:
      HELM_REPO_USERNAME: ${{ secrets.HELM_REPO_USERNAME }}
      HELM_REPO_TOKEN: ${{ secrets.HELM_REPO_TOKEN }}
```

For a private OCI registry, set `HELM_OCI_REGISTRY` instead of `HELM_REPO_URL` and pass the same two secrets. Pin the reference to a tag or commit SHA instead of `@main` for reproducible runs. Enable access to reusable workflows in your organization first. See the [GitHub docs](https://docs.github.com/en/actions/sharing-automations/reusing-workflows#access-to-reusable-workflows).

## Reusable workflows

Call the reusable workflows with `uses:`. The other workflows in this repo are internal and are not meant to be called from outside.

| Workflow file | Name | Trigger | Purpose |
| --- | --- | --- | --- |
| `.github/workflows/git-pr-status-checks.yml` | PR Status Checks | `workflow_call` | Main entry point. Runs the full chain: listing, optional Helm repo or registry login, dependency build, `helm lint`, Helm and Kustomize manifest validation, version bump, helm-docs, manifest templating, then commit status. |
| `.github/workflows/linter.yml` | Lint Codebase | `workflow_call` | Runs [super-linter](https://github.com/super-linter/super-linter) (slim) over the codebase. |
| `.github/workflows/check-dist.yml` | Check Transpiled JavaScript | `workflow_call` | Rebuilds `dist/` and fails if the committed copy differs from the fresh build. |

### `git-pr-status-checks.yml` inputs and secrets

All inputs and secrets are optional. Set them only when charts come from a private Helm repository or OCI registry.

| Name | Kind | Description |
| --- | --- | --- |
| `HELM_REPO_NAME` | input (string) | Alias for `helm repo add`. |
| `HELM_REPO_URL` | input (string) | Helm repository URL. |
| `HELM_OCI_REGISTRY` | input (string) | OCI registry URL for `helm registry login`. |
| `HELM_REPO_USERNAME` | secret | Username for the Helm repository or OCI registry. |
| `HELM_REPO_TOKEN` | secret | Token for the Helm repository or OCI registry. |

Declared permissions: `contents: write`, `packages: read`, `actions: write`, `statuses: write`.

### Internal workflows

| Workflow file | Name | Trigger | Purpose |
| --- | --- | --- | --- |
| `.github/workflows/ci.yml` | Continuous Integration | `pull_request`, `workflow_dispatch` | Builds and tests the TypeScript packages, runs every action against the `test/` fixtures, and commits the compiled `dist/`. |
| `.github/workflows/codeql-analysis.yml` | CodeQL | weekly `schedule` | Runs CodeQL over every folder that has a `tsconfig.json`. |
| `.github/workflows/pr-gate.yml` | pr-gate | `merge_group`, `pull_request` | Single required status gate; runs `hack/pr-gate.sh`. |

## Actions

Consume an action with:

```text
openmcp-project/blueprint-workflows/.github/actions/<path>@<ref>
```

Node actions run on `node24`. The two composite actions run bash.

### Helm chart actions

| Action path | Purpose | Key inputs |
| --- | --- | --- |
| `helm-chart/listing` | List every Helm chart to work on. Writes `helm-chart-listing.yaml`. | none |
| `helm-chart/dep-build` | Build or update every Helm chart dependency. | none |
| `helm-chart/linting` | Run `helm lint` on every chart. | none |
| `helm-chart/manifest-validation` | Template every chart and validate the result in strict mode. | none |
| `helm-chart/version-bump` | Bump the version in `Chart.yaml` for every modified chart. | `BRANCH_NAME` (required), `BASE_BRANCH_NAME` (default `main`), `TARGET_GIT_REPO_URL` and `SOURCE_GIT_REPO_URL` (default `blueprint-building-blocks`), `TOKEN` (optional) |
| `helm-chart/docs` | Generate `README.md` per chart from helm-docs comments in `values.yaml`. Needs `helm-docs` on `PATH`. | none |
| `helm-chart/metadata-validation` | Validate `Chart.yaml` metadata with a custom bash script. | `BASH_SCRIPT` (required): path to the script to run |

### Kustomize actions

| Action path | Purpose | Key inputs |
| --- | --- | --- |
| `kustomize/listing` | List every Kustomize project. Writes `kustomize-listing.yaml`. | none |
| `kustomize/manifest-validation` | Validate every Kustomize project in strict mode. | none |
| `kustomize/version-bump` | Bump `.version` for every modified Kustomize project. | Same as `helm-chart/version-bump`. |

### Other actions

| Action path | Purpose | Key inputs |
| --- | --- | --- |
| `k8s-manifest-templating` | Template and store the manifests for every Helm chart under `manifests/`. Supports multi-value rendering into prefixed folders. | none |
| `pull-request-comment` | Post or update a sticky PR comment with the validation output; delete it on success. | `MESSAGE_HEADER` (required), `BASH_SCRIPT_RESULT` (required) |

## Per-chart configuration (`.ci.config.yaml`)

Put a `.ci.config.yaml` next to a chart's `Chart.yaml` to turn features on or off and pass options. Every feature flag defaults to enabled, so a chart with no file runs the full set. `.ci.config.yaml` never counts as a chart change, so it does not trigger a version bump.

```yaml
# .ci.config.yaml, in the chart folder next to Chart.yaml

helm-docs:
  enable: true # default
  options:
    --badge-style: "flat-square"
    --document-dependency-values: true
    --documentation-strict-mode: false
    --skip-version-footer: false
    --sort-values-order: "file" # "alphanum" or "file"
    --output-file: "README.md"

helm-chart-linting:
  enable: true # default
  options:
    --strict: true # fail on lint warnings
    --with-subcharts: false # also lint dependency charts

helm-chart-validation:
  enable: true # default
  # ignoreWarnings: regex patterns matched against stderr.
  # "WARNING: This chart is deprecated" is always ignored.
  # ignoreWarnings:
  #   - ^walk\.go:\d+: found symbolic link in path: .*
  options:
    --skip-crds: false
    --skip-tests: false
    --include-crds: false
    --debug: false
    --dependency-update: true

helm-chart-version-bump:
  enable: true

helm-chart-dependency-update:
  enable: true

k8s-manifest-templating:
  enable: true # default
  options:
    --skip-crds: true
  helm-charts:
    # Render extra manifest folders per environment.
    # Each entry writes manifests/<prefix>.<chart-name>/.
    additional-manifest-templating:
      - prefix-manifest-folder-name: "dev"
        value-files:
          - "values.yaml"
          - "values.dev.yaml"
      - prefix-manifest-folder-name: "prod"
        value-files:
          - "values.yaml"
          - "values.prod.yaml"

yamllint:
  enable: false # not implemented yet
```

## Repository layout

```text
.
├── .github/
│   ├── actions/
│   │   ├── helm-chart/              # listing, dep-build, linting, manifest-validation,
│   │   │                           # metadata-validation, version-bump, docs
│   │   ├── kustomize/              # listing, manifest-validation, version-bump
│   │   ├── k8s-manifest-templating/
│   │   └── pull-request-comment/
│   ├── linters/                    # ESLint, markdownlint, yamllint configs
│   └── workflows/
│       ├── git-pr-status-checks.yml  # reusable: consumer entry point
│       ├── linter.yml                # reusable: super-linter (slim)
│       ├── check-dist.yml            # reusable: verify committed dist/
│       ├── ci.yml                    # internal: build, test, commit dist/
│       ├── codeql-analysis.yml       # internal: weekly CodeQL scan
│       └── pr-gate.yml               # internal: required PR status gate
├── hack/pr-gate.sh                 # pr-gate logic
├── manifests/                      # rendered manifest output (test fixtures under manifests/test/)
├── script/
│   ├── npm-run-all.sh              # run one npm command across every package
│   ├── collect-package-folders.sh
│   └── release
├── test/
│   ├── helm/charts/                # Helm chart fixtures
│   └── kustomize/                  # Kustomize fixtures
├── typescript/packages/
│   ├── shared/                     # shared library; built first
│   ├── helm-chart/                 # source for the Helm chart actions
│   ├── kustomize/                  # source for the Kustomize actions
│   └── k8s-manifest-templating/    # source for the templating action
├── badges/coverage.svg
├── .node-version
├── Makefile
├── REUSE.toml
└── LICENSE
```

## Develop

Prerequisites: Node.js at the version in `.node-version` (`26.13.1`). The repo uses npm workspaces, and `typescript/packages/shared` builds first.

Each `action.yml` points at a committed `dist/index.js`, so `dist/` is checked in. Rebuild and commit it after any change to TypeScript source. `ci.yml` commits it; `check-dist.yml` fails the build if it drifts.

| Makefile target | What it does |
| --- | --- |
| `npm-run-ci` | Run `npm ci` in every package. |
| `npm-run-bundle` | Rebuild every `dist/`. |
| `npm-run-ci-tests` | Run Jest (CI mode) across all packages. |
| `npm-run-local-tests` | Run Jest locally. |
| `npm-run-format-check` | Check formatting with Prettier. |
| `npm-run-format-write` | Fix formatting with Prettier. |
| `npm-run-all` | Run `--ci --bundle --audit-fix --ci-test` in one pass. |
| `compare-directories` | Diff committed `dist/` against a fresh build. |

Run `make help` for the full list.

## CI security posture

- Every third-party action is pinned to a full commit SHA, not a tag.
- Each workflow declares least-privilege `permissions:`.

## Support and contributing

Open a [GitHub issue](https://github.com/openmcp-project/blueprint-workflows/issues) for bug reports and feature requests. The project is maintained on a best-effort basis, and contributions are welcome. See the [Contribution Guidelines](https://github.com/openmcp-project/.github/blob/main/CONTRIBUTING.md).

## Security and disclosure

If you find a bug that may be a security problem, follow the [security policy](https://github.com/openmcp-project/blueprint-workflows/security/policy). Do not open public GitHub issues for security problems.

## Code of Conduct

By participating in this project, you agree to abide by its [Code of Conduct](https://github.com/openmcp-project/.github/blob/main/CODE_OF_CONDUCT.md) at all times.

## Licensing

Copyright OpenControlPlane contributors. See [LICENSE](LICENSE) for copyright and license information. Detailed information, including third-party components and their licensing, is available [via the REUSE tool](https://api.reuse.software/info/github.com/openmcp-project/blueprint-workflows). This project is licensed under Apache-2.0.

---

<p align="center">
  <a href="https://apeirora.eu/content/projects/">
    <img alt="BMWK-EU funding logo" src="https://apeirora.eu/assets/img/BMWK-EU.png" width="300"/>
  </a>
</p>

<p align="center">
  OpenControlPlane is part of <a href="https://apeirora.eu/content/projects/">ApeiroRA</a>, an EU Important Project of Common European Interest (IPCEI-CIS).
</p>

<p align="center">
  Copyright Linux Foundation Europe. For web site terms of use, trademark policy and other project policies please see <a href="https://linuxfoundation.eu/en/policies">https://linuxfoundation.eu/en/policies</a>.
</p>
