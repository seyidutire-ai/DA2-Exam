# MMBA-8 Data Analytics II — Capstone Case Study 1

**Reading the FGN Sovereign Yield Curve: An Exploratory and Inferential Analysis of Daily Bond Yields, January – May 2026**

Author: **Seyi Dutire** · Lagos Business School · April 2026

## What this is

A reproducible Quarto analysis of 101 trading days of closing yields for the
Nigerian sovereign curve — the 1-year NTB and 11 FGN bond benchmarks — covering
5 January to 25 May 2026. Built for the Data Analytics II capstone (Case Study 1
— Exploratory & Inferential Analytics).

Five techniques applied:

1. Exploratory Data Analysis (Adi 2026, Ch. 4)
2. Data Visualisation (Adi 2026, Ch. 5)
3. Hypothesis Testing — one-way ANOVA and Welch's t-test (Adi 2026, Ch. 6)
4. Correlation Analysis — Pearson, Spearman, partial (Adi 2026, Ch. 8)
5. OLS Linear Regression (Adi 2026, Ch. 9)

Every technique is implemented in **both R and Python** inside Quarto panel-tabsets,
so the reader can switch languages with one click.

## Repo layout

```
.
├── analysis.qmd              # The single Quarto source document
├── analysis.html             # Rendered, self-contained HTML (3.2 MB)
├── data/
│   └── DA Primary Data.xlsx  # Raw daily-yield blotter (wide format)
├── README.md
└── .gitignore
```

## How to render locally

You need **R ≥ 4.3** and **Python ≥ 3.10** with the following packages.

R packages

```r
install.packages(c("tidyverse","readxl","lubridate","gt","scales",
                   "broom","ggcorrplot","lmtest","car","reticulate"))
```

Python packages

```bash
pip install pandas numpy openpyxl scipy statsmodels matplotlib seaborn jinja2
```

Render

```bash
quarto render analysis.qmd
```

If your Python interpreter is not auto-detected, pin it before rendering:

```bash
# Linux / macOS
RETICULATE_PYTHON=$(which python) quarto render analysis.qmd

# Windows (PowerShell)
$env:RETICULATE_PYTHON = (Get-Command python).Source
quarto render analysis.qmd
```

The output is a single self-contained `analysis.html` ready to publish on
[RPubs](https://rpubs.com/) or
[Posit Connect Cloud](https://connect.posit.cloud/).

## Data provenance

- **Source:** internal "Runs" workbook of a Nigerian inter-dealer brokerage,
  the same blotter used to drive daily client mail-outs.
- **Sample:** 12 instruments × 101 trading days = **1,212 yield observations**.
- **Period:** 5 January 2026 – 25 May 2026 (Mondays–Fridays, public holidays
  excluded).
- **Privacy:** zero PII; only publicly-priced sovereign benchmarks. The
  brokerage's name is withheld for commercial confidentiality; the yields
  themselves are public-domain market data observable to any FMDQ-licensed
  dealer.

## Headline findings

1. The FGN curve is **humped, with an inverted ultra-long** — the belly trades
   ~190 bp through the 50s/53s.
2. The 1-year NTB yield fell **135 bp** between January and May (Welch t-test
   p < 0.001, Cohen's d ≈ 3.0).
3. Mean cross-instrument Pearson correlation is **0.78**; the **1-yr NTB / 37s
   pair sits at r = 0.33** — the genuine relative-value opening on the curve.
4. Regressing the 30s on the 1-year NTB and the 53s yields R² ≈ 0.81 with
   yield-betas of 0.62 (front) and 0.66 (ultra-long) — directly usable as the
   sensitivity inputs for hedge-ratio construction.

## Single trade recommendation

**Long 32s / short 37s** — mean-reversion of the standout 37s selloff
(+61 bp Jan→May while every neighbour rallied or held).

## License

Personal academic submission. The data are public-domain market levels; the
analysis and prose are © 2026 Seyi Dutire.
