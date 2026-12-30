# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via **GitHub Security Advisories** on this repository:

- <https://github.com/knowledge-base-rag/kb-rag-desktop/security/advisories/new>

When reporting, please include:

- Platform and app version (for example, macOS Apple Silicon `desktop-v0.1.0` or Windows x64 MSI).
- Clear reproduction steps or a minimal proof of concept.
- Potential impact (for example, local filesystem boundary bypass, secret leakage in logs/SQLite/traces, update-check verification bypass, or deep-link `kbrag://` handling issue).
- **Never** attach real private notes, personal API keys, OAuth tokens, or `kbr_live_...` tunnel tokens.

We aim to acknowledge reports within 72 hours and coordinate a fix and public advisory once verified.

## Scope

In scope for `knowledge-base-rag/kb-rag-desktop`:

- Local-first privacy boundaries (0 outbound bytes in offline/Ollama mode, `0600`/NTFS-ACL credential & SQLite protections, secret redaction in logs and exported traces).
- `kbrag://` deep-link validation, single-instance IPC, and bundled `kb-rag-agent` sidecar execution.
- Opt-in manual update checker (`SHA256SUMS.txt` fail-closed verification and HTTPS redirect allowlists).
- macOS `.dmg` and Windows `.msi`/`.zip` packaging and checksum integrity.

For vulnerabilities strictly inside the open-source indexing/MCP/tunnel engine (`kb-agent`, `kb-vault`, `kb-sync`), you may also report directly via [`knowledge-base-rag/kb-rag-agent` Security Advisories](https://github.com/knowledge-base-rag/kb-rag-agent/security/advisories/new).

## Supported Versions

Security fixes are shipped on the latest desktop release (`desktop-v0.x`). Older prerelease builds are not backported.
