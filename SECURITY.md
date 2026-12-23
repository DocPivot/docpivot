# Security Policy

DocPivot is designed around a **local-first architecture** so sensitive business documents, drafts, spreadsheets, and research files remain under your control on your own machine.

## Local-First Privacy Architecture

- **Local workspace storage**: All project folders (`References/`, `Drafts/`, `Deliverables/`), Office documents, PDFs, `.qcanvas` boards, Knowledge Base entries, and local indexes are stored on your computer inside `~/DocPivot`.
- **No automatic cloud document sync**: DocPivot does not upload your entire project directory to third-party cloud storage.
- **Scoped AI requests over TLS**: When you explicitly send a prompt or request an edit, only the relevant excerpt or context needed for that request is transmitted over TLS to your selected model provider:
  - **Hosted AI**: Processed via Google Gemini with hard spending caps.
  - **BYOK (Bring Your Own Key)**: Sent directly to the provider you configure (OpenAI, Google Gemini, OpenRouter, Groq) with zero DocPivot markup.
  - **Local / offline runtimes**: When using Ollama, LM Studio, or vLLM on localhost or your private network, prompts stay on your chosen infrastructure.
- **Billing & accounts**: Email verification uses a 6-digit one-time code. Paid purchases, taxes, and receipts are handled by **Creem** as Merchant of Record; DocPivot does not store your raw credit card details.

For full legal and data-handling terms, review our [Privacy Policy](https://docpivot.app/privacy/) and [Terms of Service](https://docpivot.app/terms/).

## Code Signing & Installer Integrity

Every official DocPivot installer published on [`dl.docpivot.app`](https://docpivot.app/#download) and [GitHub Releases](https://github.com/DocPivot/docpivot/releases) is verified prior to distribution:

- **macOS (Apple Silicon `.dmg`)**: Cryptographically signed with an Apple Developer ID certificate and **notarized by Apple**.
- **Windows (x64 `.exe`)**: **Code-signed** Windows installer.

### Verify SHA-256 Checksums

Before launching a downloaded installer, verify its SHA-256 hash against the checksum published in the corresponding [GitHub Release](https://github.com/DocPivot/docpivot/releases) or [CHANGELOG.md](CHANGELOG.md).

**macOS (Terminal):**

```bash
# Apple Silicon
shasum -a 256 ~/Downloads/DocPivot-1.0.0-arm64.dmg
```

**Windows (PowerShell):**

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\DocPivot-Setup-1.0.0-x64.exe" -Algorithm SHA256
```

**Windows (Command Prompt):**

```cmd
certutil -hashfile "%USERPROFILE%\Downloads\DocPivot-Setup-1.0.0-x64.exe" SHA256
```

Do not install binaries if the digest does not match the official release notes or if the operating system warns that the signature is invalid or missing.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.0.x` | Yes |
| `< 1.0.0` | No |

## Reporting a Vulnerability (Responsible Disclosure)

If you discover a security vulnerability affecting DocPivot desktop installers, update verification, local sandbox isolation, authentication, or `docpivot.app`, please **do not open a public GitHub issue**.

Instead, email us privately at **[support@docpivot.app](mailto:support@docpivot.app)** with the subject line `[Security] <short summary>` and include:

1. Affected version, operating system, and architecture (e.g., `v1.0.0`, macOS 15 arm64).
2. Clear steps to reproduce or a minimal proof of concept.
3. Potential impact and any suggested remediation.

**Privacy reminder:** Please do **not** attach confidential business documents, real API keys, session tokens, or unredacted personal data.

We aim to acknowledge security reports promptly, investigate responsibly, and coordinate fixes and release notes before public disclosure.
