<div align="center">

<!-- Maintainer note: After uploading brand assets to this repo, you can replace the URL below with assets/docpivot-logo.svg -->
<a href="https://docpivot.app">
  <img src="https://docpivot.app/favicon.svg" width="72" height="72" alt="DocPivot logo" />
</a>

<h1>DocPivot</h1>

<p><strong>Local-first AI Workstation for Office Files</strong></p>

<p>
  Edit Markdown, Word, Excel, PDF, PowerPoint and Canvas files on macOS and Windows<br />
  with native OOXML Track Changes, a local Pyodide WASM formula sandbox, and exact page citations.
</p>

<p>
  <a href="https://docpivot.app"><img src="https://img.shields.io/badge/Website-docpivot.app-0f766e?style=flat-square" alt="Website: docpivot.app" /></a>
  <a href="https://github.com/DocPivot/docpivot/releases/latest"><img src="https://img.shields.io/github/v/release/DocPivot/docpivot?label=Latest%20Release&color=0f766e&style=flat-square" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-1e293b?style=flat-square" alt="Platform: macOS and Windows" />
  <a href="https://www.producthunt.com/products/docpivot"><img src="https://img.shields.io/badge/Product%20Hunt-DocPivot-da552f?style=flat-square" alt="Product Hunt" /></a>
</p>

<p>
  <a href="#download"><strong>Download v1.0.3</strong></a> &middot;
  <a href="https://docpivot.app">Website</a> &middot;
  <a href="https://www.youtube.com/watch?v=h-2B_hkTowo">Demo Video</a> &middot;
  <a href="#pricing">Pricing</a> &middot;
  <a href="https://github.com/DocPivot/docpivot/releases">Releases</a> &middot;
  <a href="https://github.com/DocPivot/docpivot/issues">Issue Tracker</a>
</p>

</div>

---

> **Repository notice:** This public repository distributes **signed desktop installers, release notes, SHA-256 checksums, security disclosures, and community issue tracking** for DocPivot. The DocPivot desktop application itself is **proprietary / source-closed software** and its source code is not hosted here.

<!-- Maintainer note: After uploading screenshots into screenshots/ in this repository, swap the image URL below to a local relative path such as screenshots/workspace-markdown-1440.webp -->
<p align="center">
  <a href="https://docpivot.app">
    <img src="https://docpivot.app/screenshots/workspace-markdown-1440.webp" width="920" alt="DocPivot reviewing inline changes and comments in a Markdown board memo" />
  </a>
</p>

---

## Local-first architecture

- **Zero cloud storage** — New projects default to `~/DocPivot`; existing folders opened in place stay where they are while DocPivot stores local project metadata, indexes, and backups inside that folder.
- **100% local computation** — Spreadsheet formulas, Python analysis, charts, diffs and annotations run on device.
- **Private & Local LLM API** — Use private OpenAI-compatible enterprise gateways or local Ollama, LM Studio and vLLM. Remote models receive prompts and the relevant excerpts or attachment context.

## Six Native Editors

1. **Markdown (.md)** — Write in formatted or source view, review inline AI diffs and comments, and export to PDF or Word with one of four Western style sets and US Letter or A4 sizing.
2. **Word (.docx)** — Review native OOXML Track Changes and AI margin comments in DocPivot or Microsoft Word.
3. **Excel (.xlsx)** — Verify formulas and run Python in an isolated local Pyodide WASM sandbox. Inspect cell-range diffs before saving.
4. **PDF (.pdf)** — Follow exact page citations, compare conflicting clauses, and save highlights and margin notes back to the file in PDF Annotation Mode.
5. **PowerPoint (.pptx)** — Edit slides and keep the figures in a briefing aligned with the local workbook and report.
6. **Canvas (.qcanvas)** — Build editable data reports with KPI tables, callouts and bar, line, pie, scatter, treemap or Gantt charts. Draw diagrams and approval flows on the whiteboard.

## High-Precision Document Parsing

Compare multi-column documents with extracted text, merged tables, LaTeX equations and scanned OCR results at exact page anchors. Use Export Parsed Markdown to reuse the structure.

---

## Workstation Power

- **Example Three-Folder Project Layout**: Organize projects with subfolders such as `References/`, `Drafts/`, and `Deliverables/` inside your chosen root folder (or keep your existing folder layout) so editors can cross-reference files cleanly.
- **Local Knowledge Base (PKB)**: Cross-project private document library with local semantic retrieval.
- **Long-Term Project Memory**: Persists terminology conventions, writing preferences, and project facts across sessions.
- **Reusable Local Skills & MCP**: Save repeatable drafting, review, or formatting workflows as local Skills and extend capabilities via **Model Context Protocol (MCP)**.
- **Version History & Local Backups** *(format-aware)*:
  - **Text & Markdown files** (`.md`, `.markdown`, `.txt`, `.html`, `.htm`): automatic snapshots, inline diff comparison, and one-click rollback.
  - **Office binary files** (`.docx`): automatically preserves the original draft plus the **9 most recent local backups** for restore or save-as recovery.
- **Built-in English Sample Project**: Start exploring immediately with 4 clean starter files:
  - `References/Schedule-B-Terms.pdf`
  - `Drafts/Master-Services-Agreement.docx`
  - `Drafts/Q4-Budget-Model.xlsx`
  - `Deliverables/Board-Briefing.pptx`

---

## Model Freedom: Built-in AI or BYOK

- **Start in 15 Seconds (Hosted AI)**
  - Sign in with your email and a 6-digit verification code — no credit card required.
  - New eligible accounts receive **$2 in free starter credits**.
  - Hosted AI is offered with hard spending caps to prevent surprise bills.
- **Zero-Lock-in BYOK & Local Models (`$0` forever)**
  - Configure your own OpenAI-compatible LLM API keys at zero DocPivot markup.
  - Connect keyless local runtimes directly: **Ollama**, **LM Studio**, and **vLLM**.
- **Privacy Boundary**: New projects default to `~/DocPivot`; existing folders opened in place stay where they are while DocPivot stores local project metadata, indexes, and backups inside that folder. Only your prompt and the excerpt or context required for an explicit action are sent over TLS to your active model provider (optional Embeddings, Vision, and Reranking features use DocPivot cloud when enabled). See [SECURITY.md](SECURITY.md) for full details.

---

## Pricing

Every plan includes all six native editors, local storage (`~/DocPivot` for new projects or your existing folder in place), and full BYOK / local model support.

| Plan | Price | Hosted AI Credits | Expiration | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Free Trial** | `$0` | `$2` starter credits | Does not expire | One grant per eligible email; no credit card required |
| **BYOK** | `$0` | Bring your own key or local model | Not applicable | Zero markup or usage fees paid to DocPivot |
| **Prepaid Credits** | `$5`, `$10`, `$25`, `$50`, or `$100` one-time | Amount paid plus any active bonus | Never expires | No subscriptions or automatic renewals |

- **Refund Policy**: 7-day money-back guarantee on unused prepaid credit packs (14 days for billing errors or duplicate charges).
- **Merchant of Record**: All paid purchases, global cards / Apple Pay, VAT or local sales tax, receipts, and compliant invoices are processed by **Creem**.

---

## Download

All installers are cryptographically signed, and macOS builds are notarized by Apple.

| Platform | Direct CDN Download (`dl.docpivot.app`) | Requirements |
| :--- | :--- | :--- |
| **macOS (Apple Silicon)** | [`DocPivot-1.0.3-arm64.dmg`](https://dl.docpivot.app/releases/v1.0.3/DocPivot-1.0.3-arm64.dmg) | M1, M2, M3, M4 Macs (macOS 13+) |
| **Windows (x64)** | [`DocPivot-Setup-1.0.3-x64.exe`](https://dl.docpivot.app/releases/v1.0.3/DocPivot-Setup-1.0.3-x64.exe) | Windows 10 / 11 (64-bit) |

Mirror downloads and release checksums are also published on [GitHub Releases](https://github.com/DocPivot/docpivot/releases/latest).

### Verify Checksums (SHA-256)

Compare the computed digest against the SHA-256 value published on the matching [GitHub Release](https://github.com/DocPivot/docpivot/releases/latest) page:

```bash
# macOS (Apple Silicon)
shasum -a 256 DocPivot-1.0.3-arm64.dmg
```

```powershell
# Windows (PowerShell)
Get-FileHash .\DocPivot-Setup-1.0.3-x64.exe -Algorithm SHA256
```

---

## Feedback, Bugs & Support

- **Bug reports**: Open an issue with the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.yml) *(never attach confidential documents, API keys, or personal data)*.
- **Feature requests**: Share ideas via the [Feature Request template](.github/ISSUE_TEMPLATE/feature_request.yml).
- **Security vulnerabilities**: Follow responsible disclosure instructions in [SECURITY.md](SECURITY.md).
- **Direct support & billing**: [support@docpivot.app](mailto:support@docpivot.app)

---

## Official Links

- **Website**: [https://docpivot.app](https://docpivot.app)
- **Pricing**: [https://docpivot.app/pricing/](https://docpivot.app/pricing/)
- **Guides**: [https://docpivot.app/guides/](https://docpivot.app/guides/)
- **Terms of Service**: [https://docpivot.app/terms/](https://docpivot.app/terms/)
- **Privacy Policy**: [https://docpivot.app/privacy/](https://docpivot.app/privacy/)
- **Refund Policy**: [https://docpivot.app/refund/](https://docpivot.app/refund/)
- **YouTube Channel**: [https://www.youtube.com/@docpivot-app](https://www.youtube.com/@docpivot-app)
- **Product Demo Video**: [https://www.youtube.com/watch?v=h-2B_hkTowo](https://www.youtube.com/watch?v=h-2B_hkTowo)
- **Release Notes**: [CHANGELOG.md](CHANGELOG.md)
- **Security Policy**: [SECURITY.md](SECURITY.md)

<p align="center">
  <sub>Copyright 2026 DocPivot (Independent Developer). All rights reserved.</sub>
</p>
