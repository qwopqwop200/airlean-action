# Security

## Supported versions

| Version | Supported |
|---|---|
| `main` (and `v1` once tagged) | Yes |
| Earlier / untagged branches | No |

## CI security notes

- All third-party GitHub Actions referenced by `action.yml` and `.github/workflows/` are pinned to full 40-character commit SHAs.
- Cache writes (`Cache the Lean build`, `Cache analysis results`, `Save baseline`) are disabled on `pull_request_target` events to avoid cache poisoning from untrusted pull requests.
- `upload-sarif: "true"` requires `security-events: write`; grant it only on workflows that need SARIF upload.

## Reporting a vulnerability

To report a security vulnerability in `airlean-action`, use GitHub private vulnerability reporting on this repository:
<https://github.com/qwopqwop200/airlean-action/security/advisories/new>

Do not open a public issue for security vulnerabilities.

For vulnerabilities in AIRLean itself, or for guidance on reporting bugs that AIRLean finds in third-party projects (MLX, PyTorch, llama.cpp/ggml, Apple frameworks), see AIRLean's canonical security policy:
<https://github.com/qwopqwop200/AIRLean/blob/main/.github/SECURITY.md>
