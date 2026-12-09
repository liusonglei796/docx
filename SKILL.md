---
name: docx
description: "Read or edit .docx/.dotx Word files (and convert legacy .doc), fill coursework or lab report templates (课设/实验报告模板), or handle tracked changes and comments."
license: Proprietary. LICENSE.txt has complete terms
---

# DOCX Editing and Analysis

Choose the path by task:

| Task | Approach |
|---|---|
| **Edit** an existing `.docx` / `.dotx` | `unzip` → edit XML parts → `zip` |
| **Read** content | `pandoc -t markdown file.docx` (fallback: Python `zipfile` + `defusedxml` on `word/document.xml`, `word/comments.xml`, and `word/header*.xml`/`footer*.xml`) |
| **Fill a Chinese coursework / lab report template** (课设/实验报告/带批注模板) | Read [`references/academic-template.md`](references/academic-template.md) first, then use the XML edit workflow below |
| **Redline (tracked changes), accept changes, or add/edit comments** | Read [`references/redlining-and-comments.md`](references/redlining-and-comments.md) |

> All `scripts/...` paths below are relative to this skill's directory.

## Editing Existing Documents

Convert legacy `.doc` files first: `python scripts/office/soffice.py --headless --convert-to docx file.doc`.
Edit XML with Python UTF-8 I/O (avoid PowerShell 5.1 scripts with inline non-ASCII text, which defaults to CP936/GBK on Windows).

```bash
unzip -q doc.docx -d unpacked/
find unpacked -type l -delete                     # strip symlinks — external docx is untrusted
python scripts/merge_runs.py unpacked/            # coalesce <w:r> runs in word/document.xml
# Edit XML in place; write compact XML without inserting indentation or newlines inside elements
(cd unpacked && rm -f ../out.docx && zip -Xr ../out.docx .)
```

Word splits visible phrases across `<w:r>` runs (revision IDs, spell-check markers). `merge_runs.py` merges identically formatted runs in `word/document.xml` without changing rendering, and also accepts a `.docx` directly (`python scripts/merge_runs.py doc.docx -o merged.docx`). Headers, footers, and footnotes live in separate parts (`word/header*.xml`, `word/footer*.xml`, `word/footnotes.xml`) and are not coalesced by `merge_runs.py`.

## Verify Before Delivery

Complete both checks on every edited `.docx`:

1. **Structural validation**: `python scripts/office/validate.py out.docx --original doc.docx` exits with zero errors (`--auto-repair` fixes common hex ID and `xml:space` issues in place).
2. **Visual inspection**: render pages and inspect the images for clipping, broken tables, overflow, or stray blank pages; fix any defect and re-render until clean:
   ```bash
   python scripts/office/soffice.py --headless --convert-to pdf out.docx
   pdftoppm -png -r 150 out.pdf page
   ls page-*.png   # inspect rendered pages with your image-reading tool
   ```

## Dependencies

- **Required for scripts**: `python` (`defusedxml`, `lxml`), `zip` / `unzip`
- **Optional by branch**: `pandoc` (markdown reading) · LibreOffice `soffice` + `pdftoppm` (visual checks, `.doc` conversion, `accept_changes.py`; `soffice.py` invokes `gcc` if `AF_UNIX` sockets are sandboxed) · browser / Playwright / Chromium (HTML/SVG diagram export and live web-app screenshots in academic templates)
