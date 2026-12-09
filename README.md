# docx — Word Document Editing & Analysis Skill (v2.0.0)

An AI agent skill for reading, editing, redlining, commenting, and filling Chinese coursework / lab report Word documents (`.docx` / `.dotx`, plus legacy `.doc` conversion), refactored for progressive disclosure and crisp agent execution following `writing-for-agents`.

> Adapted from Anthropic Official Agent Skills ([`anthropics/skills`](https://github.com/anthropics/skills)) with custom 3-tier academic template guidelines, cross-platform native terminal capture, TOC snapshot restoration, and XML validation tooling.

## Structure

```text
.
├── SKILL.md                             # Lean top-level task router, XML edit pipeline & delivery checks
├── references/
│   ├── academic-template.md             # 3-tier style resolution & 4-step coursework/lab report flow
│   ├── diagrams-and-webshots.md         # Browser-free technical diagrams & live web-app browser screenshots
│   ├── terminal-capture.md              # Cross-platform native terminal screenshot specification
│   ├── toc-refresh.md                   # 3-step TOC snapshot restoration & Linux fallback
│   └── redlining-and-comments.md        # Tracked changes (<w:ins>/<w:del>), accept_changes & comments
├── scripts/
│   ├── merge_runs.py                    # Coalesce identically formatted <w:r> runs in word/document.xml
│   ├── comment.py                       # Insert threaded comments across OOXML satellite parts
│   ├── accept_changes.py                # Accept all tracked changes via LibreOffice headless
│   └── office/
│       ├── validate.py                  # DOCX/DOTX XSD schema, relationship & redlining validator
│       └── soffice.py                   # Sandbox-safe LibreOffice runner (AF_UNIX LD_PRELOAD shim)
└── LICENSE.txt
```

## Installation

### Global Installation (Antigravity)

```bash
mkdir -p ~/.gemini/config/skills
git clone https://github.com/liusonglei796/docx.git ~/.gemini/config/skills/docx
```

### Workspace Installation

```bash
mkdir -p .agents/skills
git clone https://github.com/liusonglei796/docx.git .agents/skills/docx
```

## Dependencies

- **Required for scripts**: `python` (`defusedxml`, `lxml`), `zip` / `unzip`
- **Optional by branch**:
  - `pandoc` — fast Markdown reading of `.docx` files
  - LibreOffice `soffice` + `pdftoppm` — `.doc` → `.docx` conversion, `accept_changes.py`, and PDF/PNG visual inspection (`soffice.py` uses `gcc` if `AF_UNIX` sockets are sandboxed)
  - `Playwright` / `Chromium` / host browser tool — live web-app screenshots (not needed for self-drawn diagrams)

## What's New in v2.0

- **Progressive disclosure & branch isolation**: Split [`references/diagrams-and-webshots.md`](references/diagrams-and-webshots.md), [`references/terminal-capture.md`](references/terminal-capture.md), and [`references/toc-refresh.md`](references/toc-refresh.md) (with Linux/non-Word fallback) out of [`references/academic-template.md`](references/academic-template.md).
- **Single source of truth**: Eliminated duplicate `validate.py` checks, aligned [`SKILL.md`](SKILL.md) with XML edit + `pdftoppm -png -r 150` visual verification, documented Windows Python UTF-8 editing upfront, and replaced bare negation (`do not pretty-print`) with positive steering.
- **Accurate environment & XML guidance**: Derived page/cell image widths directly from unpacked `<w:pgSz>`, `<w:pgMar>`, and `<w:tcW>` (eliminating hardcoded EMU contradictions), documented Python/Playwright dependencies, clarified `word/document.xml` vs header/footer/footnote part boundaries, and stripped non-`docx` (`pptx`/`xlsx`) validator/schema leftovers.

## License

See [`LICENSE.txt`](LICENSE.txt).
