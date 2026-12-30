# KB-RAG Desktop

[English](README.md) · [简体中文](README.zh-CN.md)

[![Releases](https://img.shields.io/github/v/release/knowledge-base-rag/kb-rag-desktop?include_prereleases&sort=semver)](https://github.com/knowledge-base-rag/kb-rag-desktop/releases)
[![Security Policy](https://img.shields.io/badge/security-policy-brightgreen.svg)](SECURITY.md)

**KB-RAG Desktop（macOS 与 Windows）官方安装包发布、校验和与问题反馈仓库。**

KB-RAG Desktop 是基于 Rust 与 [GPUI](https://www.gpui.rs/) 构建的本地优先原生桌面客户端，支持对本地 Obsidian 笔记库、Markdown 文件夹、PDF 与 Word（`.docx`）文档进行可核验问答，返回精确到行号/页码的 `[E#]` 引用；默认**本地模式向 KB-RAG 服务器发送 0 字节数据**。

---

## 下载安装

前往 [**GitHub Releases**](https://github.com/knowledge-base-rag/kb-rag-desktop/releases)（或通过 [kb-rag.syzroy.com](https://kb-rag.syzroy.com)）下载对应平台安装包：

- **macOS（Apple Silicon）：** `kb-rag-desktop-macos-aarch64.dmg` — 打开后将 **KB-RAG.app** 拖入 **应用程序（Applications）**。
- **macOS（Intel）：** `kb-rag-desktop-macos-x86_64.dmg` — 打开后将 **KB-RAG.app** 拖入 **应用程序（Applications）**。
- **Windows（每用户安装包，无需管理员权限）：** `kb-rag-desktop-windows-x86_64.msi` — 内置 `kb-rag-desktop.exe` 以及供本地 stdio MCP 使用的 `kb-rag-agent.exe`。
- **Windows（绿色便携压缩包）：** `kb-rag-desktop-windows-x86_64.zip` — 解压后直接运行 `kb-rag-desktop.exe`（如需本地 MCP，请保留同目录下的 `kb-rag-agent.exe`）。

> **测试版签名提示：** 在配置 Apple Developer ID 与 Windows Authenticode 签名证书之前，macOS Gatekeeper 或 Windows SmartScreen 首次打开时可能会提示未知开发者警告。启动前请务必先核对下方 `SHA256SUMS.txt` 校验和。

### 校验安装包（`SHA256SUMS.txt`）

每次发布均附带覆盖全平台安装包的 `SHA256SUMS.txt`：

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS.txt
```

```powershell
# Windows (PowerShell)
Get-FileHash .\kb-rag-desktop-windows-x86_64.msi -Algorithm SHA256
# 将输出的 Hash 与 SHA256SUMS.txt 中对应条目比对
```

---

## 隐私边界与开源组件

- **默认本地优先（向 KB-RAG 服务器发送 0 B）：** 文档始终留在本地磁盘，本地对话保存在 `0600` 权限 SQLite 数据库中，检索与问答在本地进程内直接调用你配置的模型（自有 API Key 或 100% 离线 Ollama / LM Studio / vLLM + 可选本地向量模型）。
- **可选远程访问：** 仅当你手动开启云端隧道时，才可通过浏览器或手机经 [kb-rag.syzroy.com](https://kb-rag.syzroy.com) 远程访问本地笔记库（服务端落盘笔记内容仍为 `0 B`）。
- **手动按需检查更新：** KB-RAG Desktop 启动或后台均不会静默自动更新；你可以在**设置**中手动检查新版本，客户端会强制核验 `SHA256SUMS.txt` 后再展示下载链接。
- **开源配套组件：**
  - [`knowledge-base-rag/kb-rag-agent`](https://github.com/knowledge-base-rag/kb-rag-agent)（MIT OR Apache-2.0）— 桌面端内置的本地文件索引器、敏感文件与符号链接防护、纯 Rust PDF/DOCX 解析器、本地 stdio MCP 服务与隧道客户端。
  - [`knowledge-base-rag/kb-eval-bench`](https://github.com/knowledge-base-rag/kb-eval-bench) — 公开黑盒检索与引用核验基准测试套件。

---

## 问题反馈与安全漏洞报告

- **Bug 反馈与功能建议：** [提交 Issue](https://github.com/knowledge-base-rag/kb-rag-desktop/issues/new/choose)。请**切勿**附上私人笔记原文、API Key、OAuth 令牌或 `kbr_live_...` 隧道令牌。
- **安全漏洞披露：** 请通过 [GitHub Security Advisories](https://github.com/knowledge-base-rag/kb-rag-desktop/security/advisories/new) 私密上报（详见 [SECURITY.md](SECURITY.md)）。

## 许可说明

本仓库用于发布 KB-RAG Desktop 的公开安装包、校验和清单、说明文档与 Issue 追踪。KB-RAG Desktop 应用程序二进制文件为专有软件（Copyright © 2026 knowledge-base-rag. All rights reserved）。内置开源组件（包括 `kb-rag-agent`）继续受其各自开源许可证约束。
