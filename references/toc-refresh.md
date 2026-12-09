# 目录（TOC）快照与还原规范

模板含目录域（TOC）且增删/修改了章节标题或页码时适用。直接刷新目录会覆写模板作者刷在段落上的行内格式，并把正文标题格式带入目录；按以下三步闭环处理。

## 1. 刷新前快照

按 Level 1/2/3 从原模板 `word/document.xml` 目录区提取各层 `<w:pPr>`（缩进、行距、`<w:tabs>`、段内 `<w:rPr>`）及 `<w:r>` 的 `<w:rPr>`（`<w:rFonts>` 含 `minorEastAsia` 等主题字体、`<w:sz>`、`<w:b>`）。缺某子层级时先查 `word/styles.xml` 中 `toc N`，再回退继承相邻层级并移除加粗；原地保留“目录”大标题段落。

## 2. 刷新或更新目录内容

- **Windows（已安装 Word）**：通过 Word COM 执行 `TablesOfContents.Update()` 抓取最新标题与页码，并将目录末尾分节符空段压缩至 `w:line="20" w:sz="2"` 防止挤出空白页。
- **Linux / 无 Word 环境**：
  - 未增删或改名章节标题、且分页无明显变化时，保持既有 TOC 结构并用 LibreOffice 渲染校验。
  - 若**新增、删除或修改了章节标题**：基于 Step 1 快照样式直接同步更新 `word/document.xml` TOC 域内对应条目文本；因 Linux/LibreOffice 无法等价执行 Word 的自动页码更新，定稿前先转 PDF 渲染核对各章节实际页码并回填域内页码文本（或在交付说明中提示用户在 Word 中右键目录执行“更新域”）。

## 3. 刷新后回写样式（仅 Word COM 刷新后）

WPS 模板数字目录样式 ID（如 `"10"`、`"6"` 及超链接 `"15"`）经 Word 保存后会重命名为 `"TOC2"`、`"TOC3"`、`"ac"`。按映射后的层级回写 Step 1 快照，严格遵守 OpenXML `CT_RPr` 子元素顺序（`rStyle` → `rFonts` → `b/noProof/webHidden` → `color/sz/szCs` → `lang` → `ligatures`）。回写后若微调分页，仅调用 `UpdatePageNumbers()`，不重调 `Update()`。
