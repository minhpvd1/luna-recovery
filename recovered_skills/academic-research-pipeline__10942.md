---
name: academic-research-pipeline
description: "Build reproducible research pipelines for Vietnamese academic conference/journal papers. Modular architecture: config-driven analysis scripts, auto-generated tables/figures, data validation, APA 7th output. Covers survey data (Likert), TAM/UTUT frameworks, Cronbach's Alpha, EFA, group comparisons."
triggers:
  - "bài báo khoa học"
  - "hội thảo"
  - "research paper"
  - "academic paper"
  - "survey analysis"
  - "khảo sát"
  - "Likert"
  - "Cronbach"
  - "EFA"
  - "TAM"
  - "UTAUT"
  - "nghiên cứu khoa học"
  - "bài báo"
version: "1.0.0"
---

# Academic Research Pipeline

Build reproducible, modular pipelines for Vietnamese academic papers (conference + journal). Handles survey data from raw Excel → clean → analysis → paper-ready tables/figures.

## When to Use

- User has survey data (Excel/CSV) and wants to write academic paper
- Vietnamese conference/journal paper with specific formatting requirements
- Likert scale data needing Cronbach's Alpha, EFA, descriptive stats
- TAM/UTAUT/e-wallet/adoption research in Vietnam context

## Architecture (MUST follow)

```
project/
├── Makefile                 # make all = run everything
├── config.yaml              # ALL parameters here, NOT in code
├── data/
│   ├── raw/                 # ORIGINAL files, NEVER modify
│   └── processed/           # Clean data (auto-generated)
├── src/                     # Analysis modules (one per concern)
│   ├── utils.py             # Shared: Cronbach, EFA, helpers
│   ├── 01_clean.py          # Load → validate → clean → save
│   ├── 02_descriptive.py    # Demographics + usage stats
│   ├── 03_reliability.py    # Cronbach's α + item analysis
│   ├── 04_factor.py         # EFA + correlation matrix
│   └── 05_compare.py        # T-test, ANOVA (group comparisons)
├── tables/                  # Auto-generated CSV (paper-ready)
├── figures/                 # Auto-generated PNG (300dpi)
├── refs/                    # Research notes (read-only)
└── paper/                   # Paper template + references
```

## Config-Driven Pattern

config.yaml holds ALL parameters:
```yaml
data:
  raw_files: [data/raw/file1.xlsx, data/raw/file2.xlsx]
  output_clean: data/processed/survey_clean.csv
  min_cronbach_alpha: 0.7
  min_item_total_corr: 0.3

constructs:
  PU:
    name: "Nhận thức hữu ích"
    items: [PU1, PU2, PU3, PU4, PU5]

labels:
  PU1: "Description of item"

output:
  tables_dir: tables
  figures_dir: figures
  figure_dpi: 300
```

## Pipeline Steps

### 01_clean.py — Data Cleaning + Validation
- Load raw Excel files
- Drop empty rows (pandas reads trailing empty rows)
- Normalize column whitespace (`c.strip()`)
- Normalize categorical values (thu_nhap variants)
- Parse multi-choice questions (regex for commas outside parentheses)
- Validate: null checks, Likert range [1-5], missing cells count
- Save clean CSV

### 02_descriptive.py — Desographics + Usage
- Frequency tables: gender, education, income
- Usage stats: which e-wallet, purposes (multi-choice), duration, spending
- Auto-generate: table1_demographics.csv, table2_usage.csv
- Auto-generate: fig1 (horizontal bar), fig3 (pie charts)

### 03_reliability.py — Cronbach's Alpha
- Compute α for each construct
- Item-level: Mean, SD, corrected item-total correlation, α-if-deleted
- Flag items with r_corrected < 0.3 or α_if_deleted > overall α
- Auto-generate: table3_reliability.csv, table3b_item_analysis.csv

### 04_factor.py — EFA + Correlation
- Bartlett's test (χ², p < 0.05 required)
- KMO (> 0.5 required, > 0.8 good)
- PCA eigenvalues → number of factors (eigenvalue > 1)
- Varimax rotation → factor loadings
- Correlation matrix between constructs
- Auto-generate: table4_efa_loadings.csv, table4_correlation.csv, fig4 (heatmap)

### 05_compare.py — Group Comparisons
- T-test: male vs female
- ANOVA: education levels
- T-test: users vs non-users
- Auto-generate: table5_gender_comparison.csv, table5b/c

## Vietnamese Conference Paper Format

| Requirement | Value |
|-------------|-------|
| Font | Times New Roman, 12pt |
| Line spacing | 1.2 |
| Margins | Top/Bottom 2cm, Left 3cm, Right 2cm |
| Paper size | A4 |
| Abstract | Max 250 words, italic, indented 1cm |
| Keywords | 3-5, italic |
| References | APA 7th edition |
| Language | Vietnamese or English |

### Paper Structure
1. Title + Authors + Affiliation
2. Abstract (250 words max)
3. Mở đầu/Đặt vấn đề
4. Cơ sở lý thuyết + Phương pháp nghiên cứu
5. Kết quả + Thảo luận
6. Kết luận
7. Tài liệu tham khảo (APA 7th)

## Common Frameworks (Vietnam E-wallet)

- **TAM** (Davis 1989): PU + PEOU → Intention → Usage
- **UTAUT** (Venkatesh 2003): PE + EE + SI + FC → Usage
- **Extended**: + Trust, + Perceived Risk, + Privacy/Security
- **Vietnam-specific**: TAM + Trust + Social Influence most common

## Support Files

- `references/survey-data-quality-pitfalls.md` — 7 verified pitfalls from real survey data
- `references/vietnamese-conference-paper-format.md` — exact formatting specs from ĐH Tây Nguyên PDF
- `templates/config-template.yaml` — copy and customize for new projects

## Pitfalls

### P1: Pandas reads empty rows from Excel
Excel files often have trailing empty rows. MUST `df.dropna(how="all")` after loading.
- nhom6 had 1 blank row at position 0 (42/42 null values)
- Without fix: 235 samples instead of 234

### P2: Column name whitespace mismatch
"Tên " (nhom2) vs "Tên" (nhom6) → pandas treats as different columns → concat creates extra column.
Fix: `df.columns = [c.strip() for c in df.columns]` BEFORE concat.

### P3: Multi-choice question parsing
"Thanh toán các khoản phí (điện, nước, internet, học phí)" contains commas inside parentheses.
Split by `,` naively → wrong count.
Fix: `re.split(r',\s*(?![^()]*\))', str(val))` — split only outside parentheses.

### P4: Cronbach's Alpha edge case
2-item constructs (like AB with AB1, AB2): α_if_deleted is NaN (can't compute α with 1 item).
Not a bug — just display as "N/A" or "—".

### P5: EFA factor_analyzer library compatibility
`factor_analyzer` has sklearn compatibility issues on Python 3.14 (`force_all_finite` renamed to `ensure_all_finite`).
Fix: implement EFA via scipy/numpy PCA + manual varimax rotation (see src/utils.py).

### P6: KMO = 1.000 is suspicious
If all correlations are very high (r > 0.57), KMO approaches 1.0. This is valid but unusual — check if constructs are too similar (possible common method bias).

### P7: Likert data NOT normally distributed
Likert 1-5 is ordinal, not interval. For conference papers, treating as interval is acceptable (common practice in Vietnamese business research). Note this limitation in methodology section.

### P8: Missing pyyaml
`config.yaml` parsing needs `pyyaml`. Install: `uv pip install pyyaml`.

## Chart Prompt Template (for ChatGPT/DALL-E)

When user needs publication-quality charts from data:

```
Tạo hình ảnh biểu đồ [TYPE] theo phong cách bài báo khoa học.

## Dữ liệu
| [Label] | [Count] | [Percentage] |
...

## Thiết kế
- Nền trắng (#FFFFFF), không lưới, không viền
- Thanh ngang xếp từ cao xuống thấp
- Mỗi thanh 1 màu khác nhau: [color scheme]
- Trên mỗi thanh ghi: "[count] ([%])" — font đen, in đậm, 11pt
- Trục X: [range], mỗi vạch [interval]
- Font: Times New Roman hoặc Arial
- Tiêu đề: "[Title]" — 14pt, in đậm, căn giữa
- Ghi chú: "Nguồn: [Source] (n = [total])" — 10pt, nghiêng, căn giữa
- Kích thước: 16:9, 300 DPI
- Phong cách: sạch sẽ, tối giản, chuyên nghiệp — ISI/Scopus style
```

## Workflow Preference (HM)

When user says "nghiên cứu tối thượng" or "setup kiến trúc":
1. Research architecture patterns FIRST
2. Simulate 10+ scenarios before implementing
3. Design modular pipeline (not monolith)
4. Config-driven (not hardcoded)
5. Verify end-to-end before reporting done
6. Present comparison table (before vs after)

When user says "goal + loop":
1. Create TODO list
2. Work through each item systematically
3. Mark complete as done
4. Present final status

## 06_render_paper.py — .docx Output

python-docx renders the final paper with correct formatting:
- Page setup: A4, margins top/bottom 2cm, left 3cm, right 2cm
- Font: Times New Roman, 12pt body, 14pt title, 11pt table/abstract
- Line spacing: 1.2, first-line indent 1cm
- Auto-inserts tables from `tables/*.csv` and figures from `figures/*.png`
- Sections: Title → Authors → Abstract → Keywords → 1-4 sections → References
- Placeholder `[...]` for content to be written by human

Install: `uv pip install python-docx`

## 50+ Simulation Pattern

Before declaring "done", stress-test the data:
1. Item-total correlation at thresholds 0.2/0.3/0.4/0.5
2. Cronbach's α stability (α_if_deleted for each item)
3. EFA bootstrap (10× random 80% subsamples)
4. Sample size sensitivity (100/150/200/234)
5. Exclude non-users → compare α and means
6. Gender t-test, education ANOVA, income ANOVA
7. Users vs non-users t-test
8. PR reverse code test (6 - value)
9. Split-half reliability (Spearman-Brown)
10. Bootstrap 95% CI for all construct means

## Pitfall P9: Percentage denominator mismatch (2026-07-02)
When filtering invalid responses (e.g., "Chưa sử dụng" in ví_phu_bien column), the percentage denominator MUST match the filtered count, NOT the total count.

Example: 209 people said "Đã sử dụng rồi" but 4 answered "Chưa sử dụng" for ví_phu_bien. Chart uses n=205 (filtered), not 209 (total).

ALWAYS verify: `count / denominator * 100` matches the displayed %. Cross-check: sum of all counts = denominator.

## Pitfall P10: Verify sum of parts (2026-07-02)
ALWAYS verify: `128+33+31+6+3+4 = 205` matches the stated n. If sum ≠ stated n, something is wrong.

## Chart Prompt Rule (2026-07-02)
When creating prompts for ChatGPT/DALL-E to generate charts/diagrams → MUST use prompt-master skill (Template I: Visual Descriptor + Anti-pattern #18: negative prompts). KHÔNG viết tay từ đầu.

## Verification Pattern

After building, run ad-hoc verification:
```python
# Data integrity
assert len(df) == expected_n
assert df[likert_cols].isnull().sum().sum() == 0
# Cronbach
assert all(alpha > 0.7 for alpha in alphas)
# Correlation matrix
assert (corr.values.diagonal() == 1.0).all()
# docx output
assert docx_path.stat().st_size > 100000
assert len(doc.tables) >= 5
```

## Running

```bash
source .venv/bin/activate
make all                    # Run full pipeline
python3 src/01_clean.py     # Run single step
python3 src/06_render_paper.py  # Generate .docx
```

## Example

```bash
# Load this skill
skill_view(name='academic-research-pipeline')
# Follow the workflow steps
```
