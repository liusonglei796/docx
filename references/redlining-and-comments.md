# Tracked Changes (Redlining) and Comments

Reference for redlining and annotating existing `.docx` files. Combine with the unpack/repack workflow in [`SKILL.md`](../SKILL.md).

> All `scripts/...` paths below are relative to the `docx` skill directory.

## Tracked Changes (Redlining)

- Wrap inserted or deleted runs in `<w:ins>` / `<w:del>` with `w:id`, `w:author`, and `w:date` attributes.
- Inside `<w:del>`, use `<w:delText>` instead of `<w:t>`.
- **Deleting a paragraph outright**: mark the paragraph mark deleted (`<w:pPr><w:rPr><w:del w:id=".." w:author=".." w:date=".."/></w:rPr></w:pPr>`, which merges it into the next paragraph) **and** wrap every run in `<w:del>`. Schema order matters: `<w:del/>` must precede all other `<w:rPr>` children.
- **Validation**: pass `--author "<name>"` alongside `--original` to catch accidental untracked edits in `word/document.xml` (headers, footers, and footnotes are separate parts and are not checked by `RedliningValidator`):
  ```bash
  python scripts/office/validate.py out.docx --original doc.docx --author "<the name you redlined under>"
  ```

### Accepting Tracked Changes — Known Artifacts

Produce a clean accepted copy with:

```bash
python scripts/accept_changes.py in.docx out.docx
```

Word joins a deleted paragraph mark into the next paragraph so a fully deleted paragraph vanishes. Automated tools have known discrepancies that appear as stray empty bullets on auto-numbered lists:

- `pandoc --track-changes=accept` never joins paragraphs.
- `accept_changes.py` (LibreOffice) joins them except when the deleted paragraph is followed by an empty spacer paragraph.

Treat a stray empty bullet in either converted view as a viewer artifact rather than a document defect; verify paragraph deletions directly in `word/document.xml`.

## Comments

Comments span six cross-linked XML files (`comments.xml`, `commentsExtended.xml`, `commentsIds.xml`, `commentsExtensible.xml`, relationships, and content-type overrides). Use `scripts/comment.py` — directory mode when also editing `document.xml` (avoids an extra unzip/zip cycle), or `.docx`-direct mode otherwise:

```bash
# Against an already-unpacked directory (preferred when placing anchors)
python scripts/comment.py unpacked/ "Fees & expenses cap is too low"
python scripts/comment.py unpacked/ "Agreed" --parent 0

# Against a .docx directly
python scripts/comment.py contract.docx "This cap is too low" -o annotated.docx
```

Comment IDs are auto-assigned. The script prints the `<w:commentRangeStart>`, `<w:commentRangeEnd>`, and `<w:commentReference>` markers to insert into `word/document.xml` — the comment stays hidden until those anchors are placed around the target text.
