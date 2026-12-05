# PDF Tab Readiness Audit

Date: 2026-12-05

Scope: note repositories linked from `docs/notes`, excluding Quantum Mechanics
(already configured) and Fundamental Algebra and Analysis (excluded by request).

Method: inspected each repository's current `main` tree and releases through the
GitHub API, checked the existing PDF bytes, and checked for existing `.toc`
files. No files were generated or modified in the upstream repositories.

## Finding

Four repositories already contain a usable PDF that could back a PDF preview:

| Repository | Existing PDF | Size | Release asset | Existing `.toc` |
| --- | --- | ---: | --- | --- |
| `JiamingShi-JsPhys/chem-notes` | `General_Chemistry_en.pdf`, `General_Chemistry_zh.pdf` | 229,821 / 501,915 B | `v1.0` | Yes (en/zh) |
| `qwerasdasd1/Calculus-notes` | `Calculus.pdf` | 928,920 B | No | No |
| `qwerasdasd1/Linear-Algebra-notes` | `Linear Algebra.pdf` | 585,884 B | No | No |
| `qwerasdasd1/PDE-notes` | `main.pdf` | 93,095 B | No | No |

Three repositories have no PDF at all:

| Repository | Existing PDF | Existing `.toc` |
| --- | --- | --- |
| `westlake-drawer/Measure-Theory-and-Real-Analysis` | No | No |
| `westlake-drawer/Ordinary-Differential-Equations` | No | No |
| `westlake-drawer/Probability-Theory` | No | No |

All seven repositories do have a main TeX file with `\tableofcontents`, but that
does not provide a PDF or a `.toc` file by itself. The chemistry TOCs were
subsequently compiled from `chem-notes` commit
`5dc68cee6428df7d8fb86f701af2c74d3ff82bd8` and added under
`content/repository-tabs/chemistry/general-chemistry/undated/jiamingshi-jsphys/`.

## Existing PDF URLs

These URLs were verified to return real PDF bytes (`%PDF-`) within the 32 MB
preview limit.

### chem-notes (release assets)

```text
https://github.com/JiamingShi-JsPhys/chem-notes/releases/download/v1.0/General_Chemistry_en.pdf
https://github.com/JiamingShi-JsPhys/chem-notes/releases/download/v1.0/General_Chemistry_zh.pdf
```

### In-repository PDFs (commit-pinned raw URLs)

`qwerasdasd1/Calculus-notes` at `ef014f4e222cddcc5c3b8bbbff43e43916430489`:

```text
https://raw.githubusercontent.com/qwerasdasd1/Calculus-notes/ef014f4e222cddcc5c3b8bbbff43e43916430489/Calculus.pdf
```

`qwerasdasd1/Linear-Algebra-notes` at `37fca48fbc12f248d1767173b2565f6e721a1a26`:

```text
https://raw.githubusercontent.com/qwerasdasd1/Linear-Algebra-notes/37fca48fbc12f248d1767173b2565f6e721a1a26/Linear%20Algebra.pdf
```

`qwerasdasd1/PDE-notes` at `ffb89a6393d6616ac3269819430c40fd469981e6`:

```text
https://raw.githubusercontent.com/qwerasdasd1/PDE-notes/ffb89a6393d6616ac3269819430c40fd469981e6/main.pdf
```

Note: `raw.githubusercontent.com` returns `application/octet-stream`, not
`application/pdf`; the site's PDF cache validates the actual `%PDF-` header, so
these files are accepted. A GitHub release asset is still the more stable
long-term source.

## What the Site Requires

A PDF tab is attached to a local `repositoryTabs` entry. A `file` is mandatory;
`source` only adds the PDF preview to that local tab. There is no PDF-only tab.

```yaml
repositoryTabs:
  - id: toc
    label: TOC
    file: content/repository-tabs/<subject>/<course>/<term>/<note-set>/<name>.toc
    source:
      label: PDF
      url: <verified HTTPS PDF URL>
```

For two PDFs, use a `documents` group, with one `file` and `source` per document.

## Conclusion

- Existing PDFs: `chem-notes` (two editions), `Calculus-notes`,
  `Linear-Algebra-notes`, and `PDE-notes`.
- No existing PDF: Measure Theory, ODE, and Probability Theory.
- The remaining six repositories have no existing `.toc`; chemistry now has
  English and Chinese TOCs. A local tab file is still mandatory before the
  other repositories can expose a PDF tab.
- If local tab files are supplied later, the lowest-effort order is
  `PDE-notes` → `Calculus-notes` → `Linear-Algebra-notes`.

FAA is intentionally excluded from this audit.
