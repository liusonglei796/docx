# 目录（TOC）快照还原与 Windows 编码约束

在模板含目录域（TOC）且需要更新目录结构/页码，或在 Windows 上编写脚本修改含中文文本的 XML 时适用。

## 目录（TOC）三步快照还原

直接调用 Word 刷新目录会覆写模板作者刷在段落上的行内格式，并把正文标题格式带入目录。按三步闭环处理：

1. **刷新前快照**：按 Level 1/2/3 从原模板 `word/document.xml` 目录区提取各层 `<w:pPr>`（缩进、行距、`<w:tabs>`、段内 `<w:rPr>`）及 `<w:r>` 的 `<w:rPr>`（`<w:rFonts>` 含 `minorEastAsia` 等主题字体、`<w:sz>`、`<w:b>`）；缺某子层级时先查 `word/styles.xml` 中 `toc N`，再回退继承相邻层级并移除加粗；原地保留“目录”大标题段落。
2. **引擎刷新**：Linux/无 Word 环境保持既有目录结构或用 LibreOffice 渲染校验；仅在 Windows 装有 Word 时通过 Word COM 执行 `TablesOfContents.Update()` 抓取标题与页码，并将目录末尾分节符空段压缩至 `w:line="20" w:sz="2"` 防止挤出空白页。
3. **刷新后回写**：WPS 模板数字目录样式 ID（如 `"10"`、`"6"` 及超链接 `"15"`）经 Word 保存后会重命名为 `"TOC2"`、`"TOC3"`、`"ac"`。按映射后的层级回写快照，严格遵守 OpenXML `CT_RPr` 子元素顺序（`rStyle` → `rFonts` → `b/noProof/webHidden` → `color/sz/szCs` → `lang` → `ligatures`）。回写后若微调分页，仅调用 `UpdatePageNumbers()`，不重调 `Update()`。

## Windows 编码约束（仅限 Windows PowerShell）

PowerShell 5.1 默认按 GBK（CP936）解析无 BOM 的 `.ps1` 文件。凡涉及中文字体名或中文文本的修改，使用 Python/Node.js 以 UTF-8 直接读写解包后的 XML，或在 PowerShell 中仅用纯 ASCII / Unicode 转义（如 `[char]0x5B8B+[char]0x4F53`）。
