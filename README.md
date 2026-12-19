# airlean-action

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

jobs:
  airlean:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v7
      - uses: qwopqwop200/airlean-action@v1
        with:
          mode: kernel
          kernel-spec: examples/shader_project/launch_fixed.json
          baseline: auto
          upload-sarif: "false"
```

See [examples/airlean-pr.yml](examples/airlean-pr.yml) for a drop-in PR-mode workflow, and [AIRLean's GitHub Action documentation](https://github.com/qwopqwop200/AIRLean/blob/main/docs/usage.md#github-action) for full input/output details.

> **Hosted runners vs Apple Silicon:** Free GitHub-hosted `macos-latest` runners expose a paravirtual Metal device rather than an Apple GPU, so `action.yml` automatically degrades to `--no-gpu` (offline Lean stage B verification). Pass `require-gpu: "true"` if you run on Apple Silicon hardware and want a missing GPU to fail with exit code 3.

To pin by commit SHA instead of `@v1`, replace `qwopqwop200/airlean-action@v1` with `qwopqwop200/airlean-action@<40-char-commit-sha>  # v1`.
