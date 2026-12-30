# KB-RAG Desktop

[English](README.md) · [简体中文](README.zh-CN.md)

[![Releases](https://img.shields.io/github/v/release/knowledge-base-rag/kb-rag-desktop?include_prereleases&sort=semver)](https://github.com/knowledge-base-rag/kb-rag-desktop/releases)
[![Security Policy](https://img.shields.io/badge/security-policy-brightgreen.svg)](SECURITY.md)

**Official releases, checksums, and issue tracker for KB-RAG Desktop (macOS & Windows).**

KB-RAG Desktop is a native, local-first desktop app built in Rust and [GPUI](https://www.gpui.rs/) for verified question-answering over local Obsidian vaults, Markdown folders, PDFs, and Word (`.docx`) files—with exact line/page citations (`[E#]`) and **0 bytes** sent to KB-RAG servers in Local-First mode.

---

## Downloads

Grab the latest release from [**GitHub Releases**](https://github.com/knowledge-base-rag/kb-rag-desktop/releases) (or via [kb-rag.syzroy.com](https://kb-rag.syzroy.com)):

- **macOS (Apple Silicon):** `kb-rag-desktop-macos-aarch64.dmg` — open and drag **KB-RAG.app** to **Applications**.
- **macOS (Intel):** `kb-rag-desktop-macos-x86_64.dmg` — open and drag **KB-RAG.app** to **Applications**.
- **Windows (Installer, no admin required):** `kb-rag-desktop-windows-x86_64.msi` — per-user installer bundling `kb-rag-desktop.exe` and the companion `kb-rag-agent.exe` console binary for Local stdio MCP.
- **Windows (Portable ZIP):** `kb-rag-desktop-windows-x86_64.zip` — extract and launch `kb-rag-desktop.exe` (keep `kb-rag-agent.exe` alongside it for Local MCP).

> **Beta Signing Notice:** Until Apple Developer ID and Windows Authenticode signing certificates are provisioned, macOS Gatekeeper or Windows SmartScreen may warn on first launch. Always verify `SHA256SUMS.txt` below before opening an installer.

### Verify Checksums (`SHA256SUMS.txt`)

Every release ships a `SHA256SUMS.txt` manifest covering all platform installers:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows (PowerShell)
Get-FileHash .\kb-rag-desktop-windows-x86_64.msi -Algorithm SHA256
# Compare the Hash value against SHA256SUMS.txt
```

---

## Privacy & Open-Source Boundaries

- **Local-First by default (`0 B` to KB-RAG servers):** Your files stay on disk, local chat state lives in a `0600` SQLite database, and queries run in-process against your configured model provider (direct BYOK or 100% offline Ollama / LM Studio / vLLM + opt-in on-device embeddings).
- **Optional Remote Access:** Turning on the Cloud Tunnel is strictly opt-in if you want to reach your local vault from a browser or phone via [kb-rag.syzroy.com](https://kb-rag.syzroy.com) (`0 B` at-rest vault storage on the server).
- **Opt-in Updates:** KB-RAG Desktop never auto-updates silently on startup or in the background. You can check for new releases manually in **Settings**, which verifies `SHA256SUMS.txt` fail-closed before showing a download link.
- **Open-Source Companion Components:**
  - [`knowledge-base-rag/kb-rag-agent`](https://github.com/knowledge-base-rag/kb-rag-agent) (MIT OR Apache-2.0) — the local file indexer, credential/symlink guardrails, pure-Rust PDF/DOCX extractor, local stdio MCP server, and tunnel client bundled inside KB-RAG Desktop.
  - [`knowledge-base-rag/kb-eval-bench`](https://github.com/knowledge-base-rag/kb-eval-bench) — public black-box retrieval & citation verification benchmarks.

---

## Reporting Issues & Security

- **Bug reports & feature requests:** [Open an issue](https://github.com/knowledge-base-rag/kb-rag-desktop/issues/new/choose). Please **never** attach private notes, API keys, OAuth tokens, or `kbr_live_...` tokens.
- **Security vulnerabilities:** Report privately via [GitHub Security Advisories](https://github.com/knowledge-base-rag/kb-rag-desktop/security/advisories/new) (see [SECURITY.md](SECURITY.md)).

## License

This repository hosts public release artifacts, checksums, documentation, and issue tracking for KB-RAG Desktop. KB-RAG Desktop application binaries are proprietary software (Copyright © 2026 knowledge-base-rag. All rights reserved). Embedded open-source components (including `kb-rag-agent`) remain governed by their respective licenses.
