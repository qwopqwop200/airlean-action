# airlean-action

[![Validate action](https://github.com/qwopqwop200/airlean-action/actions/workflows/ci.yml/badge.svg)](https://github.com/qwopqwop200/airlean-action/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

Official GitHub Action for [AIRLean](https://github.com/qwopqwop200/AIRLean), a bug finder for Apple Metal GPU compute kernels.

## Quick start

```yaml
name: AIRLean
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read
  # Add `security-events: write` when setting `upload-sarif: "true"`.

jobs:
  airlean:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - uses: qwopqwop200/airlean-action@v1
        with:
          mode: kernel
          # Replace with the path to your repository's `airlean kernel` JSON spec.
          kernel-spec: path/to/kernel-spec.json
          baseline: auto
          upload-sarif: "false"
```

See [examples/airlean-pr.yml](examples/airlean-pr.yml) for a drop-in PR-mode workflow, and [AIRLean's GitHub Action documentation](https://github.com/qwopqwop200/AIRLean/blob/main/docs/usage.md#github-action) for mode recipes and baseline details.

> **Hosted runners vs Apple Silicon:** Free GitHub-hosted `macos-latest` runners expose a paravirtual Metal device rather than an Apple GPU, so `action.yml` automatically degrades to `--no-gpu` (offline Lean stage B verification). Pass `require-gpu: "true"` if you run on Apple Silicon hardware and want a missing GPU to fail with exit code 3.

> **SARIF upload permissions:** Setting `upload-sarif: "true"` uploads results to GitHub Code Scanning via `github/codeql-action/upload-sarif` and requires `permissions: { security-events: write }`. Code Scanning is free on public repositories and requires GitHub Code Security (GHAS) on private repositories.

To pin by commit SHA instead of `@v1`, replace `qwopqwop200/airlean-action@v1` with `qwopqwop200/airlean-action@<40-char-commit-sha>  # v1`.

## Inputs

| Input | Default | Description |
|---|---|---|
| `mode` | `"check"` | Execution mode: `check` (`airlean check -- COMMAND`), `kernel` (auto-selected when `kernel-spec` is set), `pytest` (`pytest --airlean`), or `osv` (`airlean osv check --fail-on-match`). |
| `command` | `""` | Program to check with its interpreter (e.g. `.venv/bin/python tests/gpu_smoke.py`), or extra `pytest` arguments when `mode: pytest`. Required for `check` mode unless `kernel-spec` is set. |
| `kernel-spec` | `""` | Path to a JSON spec for `airlean kernel --spec PATH` (overrides `check` mode when set). |
| `args` | `""` | Additional CLI options passed to `airlean check`, `airlean kernel`, `pytest`, or `airlean osv check`. |
| `airlean` | `"airlean>=1,<2"` | Package spec or wheel URL to install (must not start with `-`), or `source` to install from `$GITHUB_WORKSPACE` (if it is AIRLean) or a shallow clone of `qwopqwop200/AIRLean` and build Lean via `elan`. |
| `airlean-ref` | `""` | Optional git ref (tag, branch, or commit SHA) of `qwopqwop200/AIRLean` to check out when `airlean: source` clones AIRLean (empty uses the default branch). |
| `require-gpu` | `"false"` | Fail with exit code 3 when `airlean doctor` cannot access an Apple Metal GPU instead of degrading to `--no-gpu` / `--airlean-no-gpu`. |
| `baseline` | `"auto"` | PR-mode baseline handling: `auto` (save on `push`, restore+diff on `pull_request` / `pull_request_target`), `save`, `compare`, or `off`. |
| `baseline-key` | `"airlean-baseline"` | Cache key prefix for saving and restoring the baseline findings JSON (must be non-empty and contain no commas or control characters). |
| `changed-since` | `"false"` | When a baseline is restored in `check` mode, pass `--changed-since` to skip unchanged kernels. |
| `fail-on-coverage-drop` | `"false"` | When comparing against a baseline with `airlean diff`, fail with exit code 3 if exact coverage drops or new recording gaps appear. |
| `html-report` | `"true"` | Generate a standalone offline HTML report (`airlean.html`) from the findings JSON. |
| `upload-html-artifact` | `"false"` | Upload the generated HTML report via `actions/upload-artifact` (14-day retention). |
| `html-artifact-name` | `"airlean-report"` | Artifact name used when `upload-html-artifact` is `"true"`. |
| `cache-results` | `"false"` | Cache AIRLean's compiled AIR and analysis result cache across CI runs (skipped on `pull_request_target`). |
| `upload-sarif` | `"false"` | Upload the generated SARIF 2.1.0 file to GitHub Code Scanning (requires `security-events: write`). |
| `sarif-category` | `"airlean"` | Category passed to `github/codeql-action/upload-sarif`. |

## Outputs

| Output | Description |
|---|---|
| `exit-code` | Exit status of the selected AIRLean mode ([exit codes reference](https://github.com/qwopqwop200/AIRLean/blob/main/docs/usage.md#exit-codes)). |
| `sarif` | Path of the generated SARIF 2.1.0 file. |
| `json` | Path of the findings JSON document (`findings-v1`). |
| `html` | Path of the standalone offline HTML report (empty when `html-report: "false"`). |
| `diff-json` | Path of the `airlean diff` JSON when a baseline was compared (empty otherwise). |
| `osv-json` | Path of the `airlean osv check` JSON when `mode: osv` ran (empty otherwise). |
| `baseline-restored` | `"true"` when a baseline findings document was restored from cache. |
