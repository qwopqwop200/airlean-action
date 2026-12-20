# Contributing to airlean-action

Contributions are welcome via pull requests against `main`.

## Workflow

1. Create a branch from `main` (do not commit directly to `main`).
2. Pin every third-party GitHub Action in `action.yml`, `.github/workflows/`, and `examples/` to a full 40-character commit SHA followed by a `# vX.Y.Z` version comment.
3. Keep `action.yml`'s `description` a single line under 125 characters (GitHub Marketplace limit), avoid bash `eval`, and ensure all shell steps are compatible with macOS `/bin/bash` (Bash 3.2) as well as Linux Bash.
4. Keep `README.md` inputs and outputs tables in sync with `action.yml`.
5. Run the validation checks from `.github/workflows/ci.yml` locally before opening a PR.

For contributing to AIRLean itself (recorder, evaluator, Lean proofs, CLI), see:
<https://github.com/qwopqwop200/AIRLean/blob/main/.github/CONTRIBUTING.md>
