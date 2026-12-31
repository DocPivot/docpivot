# Changelog

All notable releases of **DocPivot** desktop installers are documented in this file.

## [v1.0.4] - 2026-12-31

Current public release of DocPivot — the local-first AI workstation for Office files on macOS and Windows.

### Installers

| Platform | File | Distribution | Signing Status |
| :--- | :--- | :--- | :--- |
| macOS (Apple Silicon, M1–M4, macOS 13+) | `DocPivot-1.0.4-arm64.dmg` | [CDN](https://dl.docpivot.app/releases/v1.0.4/DocPivot-1.0.4-arm64.dmg) | Signed & Apple Notarized |
| Windows 10 / 11 (64-bit x64) | `DocPivot-Setup-1.0.4-x64.exe` | [CDN](https://dl.docpivot.app/releases/v1.0.4/DocPivot-Setup-1.0.4-x64.exe) | Code-signed installer |

Mirrors and checksums are attached to the corresponding [GitHub Release](https://github.com/DocPivot/docpivot/releases/tag/v1.0.4).

### SHA-256 Checksums

| File | SHA-256 |
| :--- | :--- |
| `DocPivot-1.0.4-arm64.dmg` | `78549ed7fc91fc12b8d2ba39f1003b16b8f8cabb8e782d8999fa7e069a3decd2` |
| `DocPivot-Setup-1.0.4-x64.exe` | `266a16e3ed2e0c9523b905ecbf00af1c796783c57bfbb1510a1fb06726d20a74` |

Verify locally before installing:

```bash
# macOS
shasum -a 256 DocPivot-1.0.4-arm64.dmg
```

```powershell
# Windows (PowerShell)
Get-FileHash .\DocPivot-Setup-1.0.4-x64.exe -Algorithm SHA256
```

### Highlights

- **Local-first guest mode**: Open existing folders or the sample workspace directly and configure BYOK / local models without mandatory sign-in, with on-demand email OTP sign-in and hardened session isolation.
- **Slimmer installers (>50% smaller)**: macOS (`201 MB`) and Windows (`183 MB`) installers now ship without bundling the optional native microVM runtime. Download, hot-mount without restart, cancel, or uninstall the Extended Sandbox Runtime (`Microsandbox v0.6.18`) from Settings whenever needed — reused across future app updates.
- **Excel sandbox & Office reliability**: Improved sandbox startup synchronization, worksheet name lookups, sample workbook compatibility, Office merge reference guards, and PowerPoint auto-fit text alignment.
- **Polish & fixes**: Localized project deadlines, offline/guest account tier refresh guards, and launcher sidebar sign-in alignment.

---

## [v1.0.3] - 2026-12-28

Previous release of DocPivot — the local-first AI workstation for Office files on macOS and Windows. Superseded by [v1.0.4](https://github.com/DocPivot/docpivot/releases/tag/v1.0.4).

### Installers

| Platform | File | Distribution | Signing Status |
| :--- | :--- | :--- | :--- |
| macOS (Apple Silicon, M1–M4, macOS 13+) | `DocPivot-1.0.3-arm64.dmg` | [CDN](https://dl.docpivot.app/releases/v1.0.3/DocPivot-1.0.3-arm64.dmg) | Signed & Apple Notarized |
| Windows 10 / 11 (64-bit x64) | `DocPivot-Setup-1.0.3-x64.exe` | [CDN](https://dl.docpivot.app/releases/v1.0.3/DocPivot-Setup-1.0.3-x64.exe) | Code-signed installer |

Mirrors and checksums are attached to the corresponding [GitHub Release](https://github.com/DocPivot/docpivot/releases/tag/v1.0.3).

### SHA-256 Checksums

| File | SHA-256 |
| :--- | :--- |
| `DocPivot-1.0.3-arm64.dmg` | `c09f2795b64ecafa6010d6329b3731fc8def6225d60034cf56f33541af56e7b8` |
| `DocPivot-Setup-1.0.3-x64.exe` | `d61a36fc6e2d53c329bbfb6550bf7ffd3fa79e5f1a866d4e9bce232c98713447` |

Verify locally before installing:

```bash
# macOS
shasum -a 256 DocPivot-1.0.3-arm64.dmg
```

```powershell
# Windows (PowerShell)
Get-FileHash .\DocPivot-Setup-1.0.3-x64.exe -Algorithm SHA256
```

### Highlights

- Choose a chat model for image recognition and reuse its saved credentials.
- Use tools in conversations with models that support the OpenAI Responses API.
- Get clearer connection test results for custom models, including embedding and reranking services.
- Improved spreadsheet rounding and `INDIRECT` formulas, and fixed references that could break when merging Office files.
- Fixed Windows shortcuts and icons after reinstalling DocPivot on a different drive.

---

## [v1.0.2] - 2026-12-26

Previous release of DocPivot — the local-first AI workstation for Office files on macOS and Windows. Superseded by [v1.0.3](https://github.com/DocPivot/docpivot/releases/tag/v1.0.3).

### Installers

| Platform | File | Distribution | Signing Status |
| :--- | :--- | :--- | :--- |
| macOS (Apple Silicon, M1–M4, macOS 13+) | `DocPivot-1.0.2-arm64.dmg` | [GitHub Release](https://github.com/DocPivot/docpivot/releases/download/v1.0.2/DocPivot-1.0.2-arm64.dmg) | Signed & Apple Notarized |
| Windows 10 / 11 (64-bit x64) | `DocPivot-Setup-1.0.2-x64.exe` | [GitHub Release](https://github.com/DocPivot/docpivot/releases/download/v1.0.2/DocPivot-Setup-1.0.2-x64.exe) | Code-signed installer |

Mirrors and checksums are attached to the corresponding [GitHub Release](https://github.com/DocPivot/docpivot/releases/tag/v1.0.2).

### SHA-256 Checksums

| File | SHA-256 |
| :--- | :--- |
| `DocPivot-1.0.2-arm64.dmg` | `97bf6dcf7fed13df9033ce33d22ec204a984876e58d41913d8abc7c44fb5e30b` |
| `DocPivot-Setup-1.0.2-x64.exe` | `22d612c56c3c8976c1650336fef5efd0b814b611b9f48b151ad92d090a0e910a` |

Verify locally before installing:

```bash
# macOS
shasum -a 256 DocPivot-1.0.2-arm64.dmg
```

```powershell
# Windows (PowerShell)
Get-FileHash .\DocPivot-Setup-1.0.2-x64.exe -Algorithm SHA256
```

### Highlights

- **Open existing folders in place (`⌘O` / `Ctrl+O`)**: Zero cloud storage for project files; new projects default to `~/DocPivot`.
- **Six native editors**:
  - **Word (`.docx`)**: Native OOXML Track Changes and margin comments reviewable inline in DocPivot or Microsoft Word, with 4 Western style sets (`Modern Business`, `Classic Report`, `Legal & Contract`, `Academic`) and OS-locale automatic US Letter or A4 page sizing.
  - **Excel (`.xlsx`)**: Isolated local Pyodide WASM formula sandbox, Python verification, multi-sheet recalculation, and cell-range diff preview before saving.
  - **PDF (`.pdf`)**: Local indexing, exact page citations, cross-document conflict checks, and PDF Annotation Mode (highlights and margin notes saved back to the file).
  - **PowerPoint (`.pptx`)**: Slide editing aligned with local workbooks and notes.
  - **Markdown (`.md`)**: Formatted and source editing with inline AI diffs, snapshot rollback, and PDF/Word export.
  - **Canvas (`.qcanvas`)**: Editable data reports with KPI tables and charts plus whiteboard diagrams and approval flows.
- **High-precision document parsing**: Multi-column layouts, merged tables, LaTeX equations, and scanned OCR side by side with exact page anchors and one-click Markdown export.
- **Workstation capabilities**: Local Knowledge Base (PKB), long-term project Memory, reusable local Skills, Model Context Protocol (MCP) support, format-aware version history/backups, and built-in 4-file English sample project (`Schedule-B-Terms.pdf`, `Master-Services-Agreement.docx`, `Q4-Budget-Model.xlsx`, `Board-Briefing.pptx`).
- **Model freedom & subscription-free billing**:
  - `$2` free starter credits on email + 6-digit OTP sign-in (with hard spending caps; no credit card required).
  - `$0` DocPivot usage fee for BYOK (OpenAI-compatible API keys / private gateways) or local models (`Ollama`, `LM Studio`, `vLLM`; provider billing applies separately).
  - Optional Creem-processed one-time prepaid credit packs (`$5`, `$10`, `$25`, `$50`, or `$100` — never expiring, no subscriptions or automatic renewals).

---

## [v1.0.0] - 2026-12-23

Initial public build of DocPivot for macOS (Apple Silicon) and Windows (x64). Superseded by [v1.0.2](https://github.com/DocPivot/docpivot/releases/tag/v1.0.2).

### Historical SHA-256 Checksums

| File | SHA-256 |
| :--- | :--- |
| `DocPivot-1.0.0-arm64.dmg` | `0a639fc9f836ed97c9049e62b95bed8a5bf1fbeee446b0559922564f95a53263` |
| `DocPivot-Setup-1.0.0-x64.exe` | `56f5cb8c5e3297fa9c0773abbd1ae7da0386c7004489292bf6d379d50c4213a1` |

### Highlights

- Initial release of native Word, Excel, PDF, PowerPoint, Markdown, and Canvas editors in a local-first workspace.
- Local Knowledge Base (PKB), long-term project Memory, reusable local Skills, MCP support, and format-aware version history/backups.
- Email + 6-digit OTP sign-in with `$2` free starter credits, `$0` BYOK / local model support, and Creem one-time prepaid credit packs.
