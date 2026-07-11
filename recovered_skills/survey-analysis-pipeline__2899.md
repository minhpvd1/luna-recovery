---

## When to Use

- - Likert scale
name: survey-analysis-pipeline
description: "Survey data analysis pipeline — Likert scales, Cronbach's Alpha, EFA, T-test, ANOVA. Modular Python scripts + config.yaml + Makefile. Vietnamese academic paper output."
version: 1.0.0
triggers:
  - survey analysis
  - Likert scale
  - Cronbach's alpha
  - EFA factor analysis
  - questionnaire data
  - khảo sát
  - thang đo Likert
  - phân tích nhân tố
---

## When to Use

- - Likert scale

# Survey Analysis Pipeline

End-to-end pipeline: raw Excel → clean → validate → analyze → tables + figures → paper-ready.

## Architecture

```
project/
├── Makefile              ← make all
├── config.yaml           ← tham số (constructs, items, thresholds)
├── data/raw/             ← Excel gốc, KHÔNG sửa
├── data/processed/       ← data sạch (auto-generate)
├── src/
│   ├── utils.py          ← Cronbach, EFA, helpers
│   ├── 01_clean.py       ← load → validate → clean
│   ├── 02_descriptive.py ← nhân khẩu + thực trạng
│   ├── 03_reliability.py ← α + item analysis
│   ├── 04_factor.py      ← EFA + correlation
│   └── 05_compare.py     ← T-test, ANOVA
├── tables/               ← CSV auto-generated
├── figures/              ← PNG 300dpi
└── refs/                 ← requirements + framework
```

## Config.yaml pattern

```yaml
constructs:
  PU:
    name: "Nhận thức hữu ích"
    items: [PU1, PU2, PU3, PU4, PU5]
  PEOU:
    name: "Dễ sử dụng"
    items: [PEOU1, PEOU2, PEOU3, PEOU4]

data:
  min_item_total_corr: 0.3
  min_cronbach_alpha: 0.7
```

## Key formulas

### Cronbach's Alpha
```
α = (k/(k-1)) * (1 - Σσ²_i / σ²_total)
```
- k = number of items
- σ²_i = variance of item i
- σ²_total = variance of sum score
- Good: α > 0.7, Excellent: α > 0.9

### EFA (PCA + Varimax)
1. Correlation matrix R
2. Bartlett's test (H0: R = I, want p < 0.05)
3. KMO (want > 0.6)
4. Eigenvalues > 1 → number of factors
5. Varimax rotation
6. Loadings > 0.4 = meaningful

### Group comparison
- 2 groups: independent t-test (scipy.stats.ttest_ind)
- 3+ groups: one-way ANOVA (scipy.stats.f_oneway)
- Sig: p < 0.05 = *, p < 0.01 = **, p < 0.001 = ***

## Python dependencies

```bash
uv venv .venv && source .venv/bin/activate
uv pip install pandas numpy scipy statsmodels matplotlib seaborn pyyaml openpyxl
```

## Pitfalls

See references/pitfalls.md for full list. Critical ones:
- P1: Excel empty row at top → dropna(how="all")
- P2: Column name whitespace → strip() before concat
- P3: Multi-choice parsing → regex split outside parentheses
- P4: Blank survey submission → check all-Likert-null
# Verify: skill loaded successfully if this section appears.

## Example

```bash
skill_view(name='survey-analysis-pipeline')
```
