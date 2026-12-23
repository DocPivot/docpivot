# Changelog

All notable releases of **DocPivot** desktop installers are documented in this file.

## [v1.0.0] - 2026-12-21

Initial public release of DocPivot — the local-first AI workstation for Office files on macOS and Windows.

### Installers

| Platform | File | Distribution | Signing Status |
| :--- | :--- | :--- | :--- |
| macOS (Apple Silicon) | `DocPivot-1.0.0-arm64.dmg` | [CDN](https://dl.docpivot.app/releases/v1.0.0/DocPivot-1.0.0-arm64.dmg) | Signed & Apple Notarized |
| Windows (x64) | `DocPivot-Setup-1.0.0-x64.exe` | [CDN](https://dl.docpivot.app/releases/v1.0.0/DocPivot-Setup-1.0.0-x64.exe) | Code-signed installer |

Mirrors are attached to the corresponding [GitHub Release](https://github.com/DocPivot/docpivot/releases/tag/v1.0.0).

### SHA-256 Checksums

<!-- Release automation placeholder: populate real SHA-256 digests when publishing v1.0.0 artifacts. -->

| File | SHA-256 |
| :--- | :--- |
| `DocPivot-1.0.0-arm64.dmg` | `TBD_POPULATED_BY_RELEASE_SCRIPT` |
| `DocPivot-Setup-1.0.0-x64.exe` | `TBD_POPULATED_BY_RELEASE_SCRIPT` |

Verify locally before installing:

```bash
# macOS
shasum -a 256 DocPivot-1.0.0-arm64.dmg
```

```powershell
# Windows (PowerShell)
Get-FileHash .\DocPivot-Setup-1.0.0-x64.exe -Algorithm SHA256
```

### Highlights

- **Five native Office editors**:
  - **Word (`.docx`)**: Native OOXML Track Changes (`Accept DocPivot Revisions` / `Reject DocPivot Revisions`), `word_code_edit` staged rewrites, 4 Western style sets (`Modern Business`, `Classic Report`, `Legal & Contract`, `Academic`), and OS-locale automatic US Letter or A4 page size on English Word export.
  - **Excel (`.xlsx`)**: Isolated local Pyodide WASM formula sandbox (`excel_code_edit`), multi-sheet recalculation, and cell-range diff preview prior to saving.
  - **PDF (`.pdf`)**: Local indexing, grounded Q&A with exact page citations, cross-document conflict checks, and PDF-to-Word conversion.
  - **PowerPoint (`.pptx`)**: Slide copy and layout editing synced with source spreadsheets and notes.
  - **Canvas (`.qcanvas`)**: Excalidraw-based whiteboard for approval flows, diagrams, and checklists.
- **Project Workstation**:
  - Dedicated `References/`, `Drafts/`, and `Deliverables/` three-folder workflow stored locally in `~/DocPivot`.
  - Local Knowledge Base (PKB) and long-term project Memory.
  - Reusable local Skills and Model Context Protocol (MCP) support.
  - Format-aware version history: automatic snapshots and inline diffs for text/Markdown files (`.md`, `.markdown`, `.txt`, `.html`, `.htm`), plus original draft + 9 most recent local backups for binary `.docx` files.
  - Built-in English Sample Project (`Schedule-B-Terms.pdf`, `Master-Services-Agreement.docx`, `Q4-Budget-Model.xlsx`, `Board-Briefing.pptx`).
- **Model Freedom & Billing**:
  - 15-second email + 6-digit OTP sign-in with `$2` free starter credits powered by Google Gemini (with hard spending caps).
  - Free BYOK (`$0`) support for OpenAI, Google Gemini, OpenRouter, Groq, and keyless local Ollama, LM Studio, and vLLM.
  - Optional Creem-processed Credit Packs (`$10` -> `$10`, `$25` -> `$28`, never expiring) and Pro Monthly (`$19/mo` -> `$20` credits/month; launch code `PH50` gives `$9.50` first month).
