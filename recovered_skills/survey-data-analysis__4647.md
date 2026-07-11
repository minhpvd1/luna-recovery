---
name: survey-data-analysis
description: "Survey/questionnaire data analysis for Vietnamese academic papers — Cronbach's Alpha, EFA, descriptive stats, Likert scales, multi-choice parsing, chart generation prompts. Covers full pipeline from raw Excel to publication-ready output."
version: 1.0.0
triggers:
  - "khảo sát"
  - "survey"
  - "questionnaire"
  - "Cronbach"
  - "Likert"
  - "EFA"
  - "phân tích nhân tố"
  - "bài báo khoa học"
  - "research paper"
  - "thống kê mô tả"
---

# Survey Data Analysis for Vietnamese Academic Papers

## When to use
User has survey data (Excel/CSV) and wants to analyze it for an academic paper (conference, journal, thesis). Common in Vietnamese university context.

## Pipeline

### 1. Extract requirements from PDF/source
- If PDF is scanned (pdftotext returns 0 chars): use `fitz` (PyMuPDF) to convert pages → PNG → `vision_analyze`
- Save extracted requirements to `refs/01_yeu_cau_*.md`
- Verify EVERY requirement: format, deadline, structure, word limits, reference style

### 2. Data integrity check (MANDATORY before analysis)
```python
# ALWAYS run these checks first:
# a) Drop empty rows (pandas reads trailing empty rows from Excel)
df = df.dropna(how="all").reset_index(drop=True)

# b) Check total: n_used + n_unused == n_total
# c) Check Likert range: all values must be 1-5
# d) Check missing values: > 1% = problem
# e) Check multi-choice fields parse correctly
```

**Pitfall:** `pd.read_excel()` includes empty trailing rows that `openpyxl read_only` filters out. ALWAYS `dropna(how="all")` after loading. Verified: nhom6 had 125 pandas rows but only 124 real + 1 empty.

### 3. Multi-choice field parsing
Survey "select all that apply" fields often have commas INSIDE parentheses:
`"Thanh toán các khoản phí (điện, nước, internet, học phí)"`
Naive `.split(",")` breaks this. Fix:
```python
import re
items = re.split(r',\s*(?![^()]*\))', text)
```
This splits on commas NOT inside parentheses.

### 4. Standard constructs for Likert analysis
| Test | Purpose | Threshold |
|------|---------|-----------|
| Cronbach's Alpha | Reliability | ≥ 0.7 (good), ≥ 0.8 (excellent) |
| Item-total correlation | Item validity | ≥ 0.3 |
| α if deleted | Item contribution | Should NOT increase α |
| Bartlett's test | Factorability | p < 0.05 |
| KMO | Sampling adequacy | ≥ 0.6 |
| Eigenvalue > 1 | Factor extraction | Kaiser criterion |

### 5. EFA implementation (when factor_analyzer fails)
Use scipy/numpy PCA + varimax rotation as fallback. See `scripts/efa_pca_varimax.py` for implementation. The `factor_analyzer` library often breaks with newer sklearn (`force_all_finite` → `ensure_all_finite` API change).

### 6. Chart generation prompt (for ChatGPT/DALL-E)
Embed ALL data in prompt — no file needed. Template in `references/chart-prompt-template.md`.

### 7. Folder structure
```
project/
├── README.md
├── .venv/              ← uv venv + scipy statsmodels matplotlib seaborn
├── data/               ← raw .xlsx files (short names)
├── analysis/
│   └── analyze.py      ← single script, all analysis
├── output/             ← CSV + PNG charts
└── refs/               ← requirements + framework + methodology
```

## Pitfalls

1. **Empty Excel row:** pandas reads trailing empty rows. `dropna(how="all")` immediately after `read_excel`.
2. **Multi-choice comma split:** commas inside parentheses break naive split. Use regex `(?![^()]*\))`.
3. **Nhóm/Nguồn thu nhập normalization:** free-text fields have variants ("Cả 2", "cả 2", "Cả hai cái trên", "đi làm thêm và trợ cấp gia đình"). Normalize with keyword matching, not exact match.
4. **Cronbach's α with 2 items:** `α_if_deleted` returns NaN for 2-item constructs (can't compute). Display "—" not NaN.
5. **factor_analyzer + sklearn 1.4+:** `check_array()` renamed `force_all_finite` → `ensure_all_finite`. Use scipy/numpy PCA fallback.
6. **Chart prompt incomplete:** must include total sample, ALL categories (including small ones grouped as "Khác"), color specifications, font, academic style. Missing 4 out of 209 = wrong chart.
7. **Reverse coding risk items:** check if PR items are negatively worded BEFORE computing means. In this case: higher score = higher perceived risk = no reverse needed.

## Dependencies
```bash
uv venv .venv && source .venv/bin/activate
uv pip install scipy statsmodels pingouin matplotlib seaborn openpyxl pandas numpy
```
Note: `pip install --user` blocked by PEP 668 on Ubuntu 26.04. Use `uv venv` + `uv pip install` (no --system flag needed inside venv).
