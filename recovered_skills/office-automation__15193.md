---

## When to Use

- tags: [office, docx, xlsx, pptx, pdf, libreoffice, officecli, luna-doc, python-docx, markitdown]
name: office-automation
description: >
  Tạo/sửa/xem/chuyển đổi file Office (.docx/.xlsx/.pptx) bằng OfficeCLI + LibreOffice + python-docx + markitdown. Use when the user wants to create, edit, view, or convert Office documents.
version: 3.0.0
author: Luna (CEO Quốc Gia Luna)
tags: [office, docx, xlsx, pptx, pdf, libreoffice, officecli, luna-doc, python-docx, markitdown]
lifecycle: active
tier: 3
priority: 50
pinned: false
---

## When to Use

- tags: [office, docx, xlsx, pptx, pdf, libreoffice, officecli, luna-doc, python-docx, markitdown]

# Office Automation

Tạo/sửa/xem/chuyển đổi file Office bằng OfficeCLI + LibreOffice + python-docx + markitdown.

## Tools

| Tool | Version | Path | Dùng cho |
|------|---------|------|----------|
| OfficeCLI | v1.0.102 | /usr/local/bin/officecli | Tạo/sửa/xem file .docx/.xlsx/.pptx |
| luna-doc | wrapper | /usr/local/bin/luna-doc | CLI đơn giản cho OfficeCLI + LibreOffice |
| LibreOffice | 26.2.4.2 | /usr/bin/libreoffice | Mở file GUI, convert PDF/HTML |
| markitdown | 0.1.6 | pip markitdown | Convert mọi file → Markdown cho LLM |
| python-docx | 1.2.0 | pip python-docx | Tạo/sửa .docx programmatic |
| openpyxl | 3.1.5 | pip openpyxl | Tạo/sửa .xlsx programmatic |
| python-pptx | 1.0.2 | pip python-pptx | Tạo/sửa .pptx programmatic |

## markitdown — Universal Doc→Markdown

```bash
markitdown file.pdf > output.md
markitdown file.docx -o output.md
markitdown file.pptx                    # stdout
markitdown file.xlsx | head -50         # preview
cat file.pdf | markitdown              # pipe input
```

**Hỗ trợ:** PDF, DOCX, PPTX, XLSX/XLS, EPUB, HTML, CSV, JSON, XML, ZIP, Images (OCR), Audio (transcription), YouTube URLs

**Khi nào dùng markitdown vs luna-doc vs python-docx:**

| Task | Dùng gì | Lý do |
|------|---------|-------|
| Đọc text từ file Office | markitdown | Markdown output, tốt cho LLM |
| Tạo/sửa file đơn giản | luna-doc + OfficeCLI | CLI nhanh, không cần code |
| Tạo/sửa file phức tạp | python-docx/openpyxl/pptx | Programmatic, full control |
| Convert → PDF | luna-doc pdf | LibreOffice render |
| Extract từ image/OCR | markitdown + vision | Cần vision model |

## luna-doc Commands

```bash
# TẠO / SỬA
luna-doc create file.docx
luna-doc create file.xlsx
luna-doc create file.pptx
luna-doc add file.docx "text"
luna-doc add file.docx "text" --heading
luna-doc set file.xlsx A1 "giá trị"
luna-doc merge template.docx out.docx '{"key":"value"}'

# XEM
luna-doc text file.docx
luna-doc view file.docx outline
luna-doc view file.docx stats
luna-doc watch file.pptx

# CHUYỂN ĐỔI
luna-doc open file.docx             # LibreOffice GUI
luna-doc pdf file.docx              # → PDF
luna-doc html file.docx             # → HTML
luna-doc convert file.docx csv      # → any format
```

## python-docx Helper Functions

Khi tạo file .docx phức tạp (nhiều heading, bảng, bullet, note):

```python
from docx import Document
from docx.shared import Pt, Cm, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.enum.table import WD_TABLE_ALIGNMENT
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

def sf(run, name='Times New Roman', size=13, bold=False, italic=False, color=None):
    """Set font with Vietnamese diacritics support"""
    run.font.name = name; run.font.size = Pt(size); run.bold = bold; run.italic = italic
    if color: run.font.color.rgb = RGBColor(*color)
    r = run._element; rPr = r.get_or_add_rPr()
    rFonts = rPr.find(qn('w:rFonts'))
    if rFonts is None: rFonts = OxmlElement('w:rFonts'); rPr.insert(0, rFonts)
    rFonts.set(qn('w:eastAsia'), name)

def ah(doc, text, level=1):
    h = doc.add_heading(text, level=level)
    for r in h.runs: sf(r, size=15 if level==1 else 14 if level==2 else 13, bold=True)

def ap(doc, text, bp=None, size=13):
    p = doc.add_paragraph(); p.paragraph_format.space_after = Pt(6)
    if bp: r=p.add_run(bp); sf(r,bold=True,size=size); r=p.add_run(text); sf(r,size=size)
    else: r=p.add_run(text); sf(r,size=size)

def ab(doc, text, bp=None, lv=0, size=13):
    p = doc.add_paragraph(style='List Bullet'); p.paragraph_format.space_after = Pt(3)
    p.paragraph_format.left_indent = Cm(1.0+lv*0.8)
    if bp: r=p.add_run(bp); sf(r,bold=True,size=size); r=p.add_run(text); sf(r,size=size)
    else: r=p.add_run(text); sf(r,size=size)

def at(doc, headers, rows):
    t = doc.add_table(rows=1+len(rows), cols=len(headers))
    t.style = 'Light Grid Accent 1'; t.alignment = WD_TABLE_ALIGNMENT.CENTER
    for i,h in enumerate(headers):
        c=t.rows[0].cells[i]; c.text=''; r=c.paragraphs[0].add_run(h); sf(r,bold=True,size=12)
        c.paragraphs[0].alignment = WD_ALIGN_PARAGRAPH.CENTER
    for ri,row in enumerate(rows):
        for ci,v in enumerate(row):
            c=t.rows[ri+1].cells[ci]; c.text=''; r=c.paragraphs[0].add_run(str(v)); sf(r,size=12)
    doc.add_paragraph()

def an(doc, text):
    p = doc.add_paragraph(); r = p.add_run("📌 " + text); sf(r, bold=True, size=13, color=(200,0,0))
```

**Usage:** Write script to `/tmp/gen_xxx.py` → `terminal('python3 /tmp/gen_xxx.py')`. KHÔNG dùng execute_code (sandbox thiếu python-docx).

## Vietnamese .docx Generation

```python
from docx.oxml.ns import qn
from docx.oxml import OxmlElement

# Set Vietnamese language on Normal style
rpr = doc.styles['Normal'].element.find(qn('w:rPr'))
lang = OxmlElement('w:lang')
lang.set(qn('w:val'), 'vi-VN')
lang.set(qn('w:eastAsia'), 'vi-VN')
rpr.append(lang)

# Set noProof on every run (anti-spellcheck)
for para in doc.paragraphs:
    for run in para.runs:
        rpr = run._element.find(qn('w:rPr'))
        if rpr is None: rpr = OxmlElement('w:rPr'); run._element.insert(0, rpr)
        np = rpr.find(qn('w:noProof'))
        if np is None: np = OxmlElement('w:noProof'); rpr.append(np)
```

**Format defaults:** TNR 13pt body, A4 (21.0×29.7cm), margins 2.0-2.5cm, title 22pt bold đỏ (#B91C1C), H1 16pt bold đỏ, H2 14pt bold xanh (#1E3A8A), table 11pt.

## Vietnamese Diacritics Pitfalls

1. **Unicode escapes strip diacritics.** `'\\u00dd t\\u01b0\\u1edfng'` renders OK in Python but .docx loses complex multi-byte diacritics. Fix: write script with ACTUAL Vietnamese characters via `write_file` tool.

2. **Aggressive find-replace CORRUPTS text.** Replacing `"o"` → `"ở"` corrupts unrelated words (`"nguồn"` → `"ngủồn"`). Fix: only replace WHOLE WORDS or UNIQUE PHRASES (3+ words).

3. **Unicode char replace corrupts unrelated words.** Replacing bare codepoint `Ứ(U+1EE8)` → `Ớ(U+1EDA)` corrupts: `CHỨC→CHỚC`, `THỨC→THỚC`. Fix: replace exact multi-char substring only (`"NHỨ"` → `"NHỚ"`).

## Extract Formatting từ .docx

```python
from docx import Document
doc = Document('template.docx')
section = doc.sections[0]
print(f"Margins: T={section.top_margin.cm} B={section.bottom_margin.cm} L={section.left_margin.cm} R={section.right_margin.cm}")
for name in ['Normal', 'Heading 1', 'Heading 2', 'Title']:
    s = doc.styles[name]
    print(f"{name}: font={s.font.name} size={s.font.size} bold={s.font.bold}")
```

## LibreOffice Spell Check Disable — 3 lớp

**Lớp 1 — Document XML (python-docx):** Set `w:noProof` on every run + `w:lang val="vi-VN"` on Normal style.

**Lớp 2 — LibreOffice config:** `~/.config/libreoffice/4/user/registrymodifications.xcu` → `IsSpellAuto=false`

**Lớp 3 — Rename dictionaries (GUARANTEED):**
```bash
sudo mv /usr/share/hunspell/en_US.aff /usr/share/hunspell/en_US.aff.bak
sudo mv /usr/share/hunspell/en_US.dic /usr/share/hunspell/en_US.dic.bak
sudo mv /usr/share/hunspell/vi_VN.aff /usr/share/hunspell/vi_VN.aff.bak
sudo mv /usr/share/hunspell/vi_VN.dic /usr/share/hunspell/vi_VN.dic.bak
# Bật lại: mv .bak về tên gốc
```

**PITFALL**: Lớp 1+2 KHÔNG đủ — LibreOffice bỏ qua w:noProof và config. PHẢI dùng lớp 3.

## LibreOffice Window Not Showing / Invisible Text

**2 vấn đề khác nhau, cùng triệu chứng "ko hiện":**
1. Window không render → thiếu VCL plugin (gtk3/gtk4) trên Wayland
2. Chữ invisible → dark mode (SAL_FORCEDARK) trên dark GTK theme

**Diagnostic sequence:**
```
Bước 1: Headless convert → verify file OK
  libreoffice --headless --convert-to txt file.docx --outdir /tmp/

Bước 2: Kiểm tra VCL plugins
  ls /usr/lib/libreoffice/program/libvclplug_*
  → Nếu CHỈ CÓ libvclplug_genlo.so = ROOT CAUSE

Bước 3: Kiểm tra dark mode
  gsettings get org.gnome.desktop.interface color-scheme

Bước 4: Kiểm tra recovery dialog
  ls ~/.config/libreoffice/4/user/backup/*.bak
```

**Fix — 6 layers:**
```bash
# Layer 1: Install VCL plugins
sudo apt-get install -y libreoffice-gtk3 libreoffice-gtk4

# Layer 2: sofficerc
sudo tee /etc/libreoffice/sofficerc > /dev/null << 'EOF'
[Bootstrap]
...
[Environment]
SAL_FORCEDARK=0
SAL_USE_VCLPLUGIN=gtk3
EOF

# Layer 3-5: .desktop overrides (Writer + Calc + Impress)
# Layer 6: luna-doc wrapper
export SAL_FORCEDARK=0
export SAL_USE_VCLPLUGIN=gtk3
```

**PITFALL**: `SAL_FORCEDARK=0` + `SAL_USE_VCLPLUGIN=gtk3` phải ở CẢ 3 nơi — sofficerc + .desktop + luna-doc wrapper.

## User Preferences (Hoàng Minh)

1. **Multi-file > monolith** — Chia nhiều file nhỏ (01-xxx.docx, 02-xxx.docx...) thay vì 1 file lớn.
2. **Format ≠ Content** — Khi user gửi file mẫu, hỏi rõ lấy format hay nội dung.
3. **Body text = no bold** — CHỈ heading mới in đậm. Thân bài LUÔN in thường.
4. **Inline emphasis = BLACK** — Bold/italic phải màu đen (#1F2937), KHÔNG xanh lá/tím.
5. **Template placeholder cleanup** — LUÔN xóa placeholder text khi dùng TEMPLATE.docx.
6. **KHÔNG tạo file backup khi sửa** — Chỉ làm việc với 1 file duy nhất.
7. **Nghiên cứu TRƯỚC, sửa SAU** — Read full → identify → present plan → approve → execute → verify.

## Luna Office Workspace

**Path**: `/home/hoangminh/Office( văn phòng làm việc )/`

```
Office( văn phòng làm việc )/
├── README.md
├── templates/
│   ├── TEMPLATE.docx      ← Word: TNR 11pt, margins 1.3/1.5cm
│   ├── TEMPLATE.xlsx      ← Excel: header xanh, TNR 11pt
│   └── TEMPLATE.pptx      ← PowerPoint: TNR, Title 24pt đỏ
├── docx/
├── excel/
├── pptx/
└── pdf/
```

**Format spec (from TEMPLATE.docx):** TNR 11pt, Letter 21.59×27.94cm, margins 1.3/1.5cm, line spacing 1.25×, title 24pt bold centered B91C1C, H1 18pt bold B91C1C, H2 14pt bold 1E3A8A.

## PowerPoint Design

Key tools: `luna-doc create file.pptx`, `officecli add file.pptx / --type slide`, `pptxgenjs` (npm), `pdftoppm` (visual QA). Chi tiết: `references/powerpoint-design-guide.md`.

## Pitfalls

1. **OfficeCLI view html in ra stdout** — Phải redirect: `officecli view file.html > /tmp/out.html` hoặc dùng `luna-doc html file.docx`.

2. **File .docx bị lệch format trong Word** — OfficeCLI tạo chuẩn OOXML nhưng font mặc định Calibri. Fix: `officecli set file.docx / --prop docDefaults.font="Times New Roman"`.

3. **luna-doc add "" bị lỗi "Thiếu nội dung"** — Không thêm đoạn văn rỗng. Dùng `officecli add file.docx /body --type paragraph --prop text=""` trực tiếp.

4. **python-docx: `'Table'` style KHÔNG tồn tại** — Dùng `'Table Grid'` hoặc bỏ qua style assignment.

5. **python-docx: `'Author'`, `'Date'` style KHÔNG có** — Chỉ có trong file .docx đã có custom styles. Dùng `doc.add_paragraph(text)` + set font run.

6. **python-docx: EMU ≠ pt** — 1pt = 12700 EMU. `font.size` trả về EMU → `.pt` để lấy số pt. Khi set: dùng `Pt(11)`.

7. **python-docx: `doc.paragraphs` KHÔNG bao gồm table cells** — Khi extract text, PHẢI iterate thêm `doc.tables` → `row.cells` → `cell.text`.

8. **python-docx: RGBColor comparison** — `r.font.color.rgb` trả về RGBColor object. So sánh phải dùng `RGBColor(0x00, 0x64, 0x00)`, KHÔNG phải integer.

9. **python-docx: addprevious đảo thứ tự** — Khi insert nhiều paragraphs bằng addprevious trong loop → thứ tự bị ĐẢO. Fix: dùng addnext + chain, hoặc insert theo thứ tự thuận.

10. **Cascading XML operations DESTROY .docx** — Khi kết hợp NHIỀU kỹ thuật XML trong NHIỀU LẦN → file hỏng. Fix: nếu cần sửa >3 sections → rebuild file MỚI bằng python-docx high-level API.

11. **Repeated rebuilds corrupt .docx** — `body.remove()` invalidated paragraph refs. Fix: backup trước, deepcopy content trước khi xóa, chỉ rebuild 1 lần.

12. **python-docx sandbox limitation** — `execute_code` KHÔNG có python-docx. Phải dùng `terminal` trực tiếp: `python3 /tmp/script.py`.

13. **Shell heredoc + tiếng Việt = lỗi encoding** — Ghi script ra `/tmp/gen_xxx.py` bằng `write_file` rồi `terminal("python3 /tmp/gen_xxx.py")`. KHÔNG dùng heredoc.

14. **Unescaped quotes trong Python string** — `"Tên đề tài là "bộ mặt" của NC"` → SyntaxError. Fix: dùng `'...'` bọc ngoài khi chuỗi chứa `"`.

15. **Multiline string + parentheses = SyntaxError** — `(3) Kiểm soát: "..." \n(kiểm toán).` → lỗi. Đảm bảo `(` nằm BÊN TRONG chuỗi.

16. **pdftotext Vietnamese filename workaround** — `cd DIR && ls *.pdf | while read f; do pdftotext -layout "$f" /tmp/output.txt; done`.

17. **Wayland: không screenshot được** — Dùng `luna-doc html file.docx` render HTML thay vì screenshot.

18. **LibreOffice diagnostic: headless TRƯỚC, GUI sau** — `libreoffice --headless --convert-to txt file.docx` bypass VCL/GUI/theming.

## Verification

```bash
# 1. Tools available
officecli --version && luna-doc --help | head -1 && libreoffice --version
markitdown --version && python3 -c "import docx; print(f'python-docx: {docx.__version__}')"

# 2. Create + read test
luna-doc create /tmp/test-office.docx
luna-doc add /tmp/test-office.docx "Hello World"
luna-doc text /tmp/test-office.docx

# 3. python-docx test
python3 -c "
from docx import Document
doc = Document(); doc.add_paragraph('Test'); doc.save('/tmp/test-pydocx.docx')
doc2 = Document('/tmp/test-pydocx.docx'); print(doc2.paragraphs[0].text)
"

# 4. Convert test
luna-doc pdf /tmp/test-office.docx && ls -la /tmp/test-office.pdf
```

## References

- `references/officecli-commands.md` — OfficeCLI command reference
- `references/powerpoint-design-guide.md` — Slide design guide
- `references/libreoffice-proofing-fix.md` — Spell check disable details
- `references/html-to-docx-pattern.md` — HTML→DOCX conversion
- `references/pdf-to-markdown-pattern.md` — PDF→Markdown extraction
- `references/office-suite-comparison.md` — LibreOffice/ONLYOFFICE/WPS comparison
- `references/python-docx-script-pattern.md` — Script generation pattern
- `references/document-production-factory.md` — Markdown→DOCX/PDF pipeline

## Example

```bash
# Load this skill
skill_view(name='office-automation')
# Follow the workflow steps
```
