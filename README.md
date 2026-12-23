# PETase Screening Project


## 1. Data cleaning and top variants

This report compares 75 PETase designs with the wild type (WT) at 30 °C
and 50 °C to pick three variants for validation and to guide Round 2.

- **Data:** Four files were downloaded from MetaCentrum into a local
  `data/` folder; all analysis was run locally in R.
- **Cleaning:** two `#` comment rows skipped; `ND`, `below_LOD` and `-`
  set to `NA`. V072–V075 have no data.
- **QC:** only the 8 assays in `qc_failed.csv` were removed (they cover
  all extreme, zero or negative values), so other valid assays were
  kept.
- **Ranking:** WT keeps only 22% of its activity at 50 °C (22 vs 100
  U/mg), so variants were ranked by 50 °C activity, with retention, Tm
  and expression as support.
- **Top three:** **V067**, **V010** and **V053** reach 107.1–117.9 U/mg
  at 50 °C (4.9–5.4× WT) and retain 84–98% of 30 °C activity. V067 and
  V053 also exceed WT Tm (46.5 °C); V010 lacks Tm (minor risk).

| Variant | Mutation | Region | Method | 30 °C (U/mg) | 50 °C (U/mg) | Retention | Tm (°C) | Expression (mg/L) |
|:---|:---|:---|:---|---:|---:|---:|---:|---:|
| WT | None | Wild_Type | Reference | 100.0 | 22.0 | 22% | 46.5 | 42.0 |
| V067 | M119Y | Loop | Rational | 139.6 | 117.9 | 84% | 51.5 | 45.4 |
| V010 | Y200L | Core | Rational | 114.0 | 110.5 | 97% | n/a | 39.6 |
| V053 | A106W | Loop | Rational | 109.0 | 107.1 | 98% | 54.1 | 35.2 |

Table 1: Wild type and the three recommended variants.

<div id="fig-scatter">

<img src="README_files/figure-commonmark/fig-scatter-1.png"
data-fig-alt="Scatter plot of activity at 30 versus 50 degrees. WT is low at 50 degrees; V067, V010 and V053 are highlighted at the top."
alt="Scatter plot of activity at 30 versus 50 degrees. WT is low at 50 degrees; V067, V010 and V053 are highlighted at the top." />

Figure 1: Activity at 30 °C vs 50 °C for the 59 variants with valid data
at both temperatures.

</div>

## 2. Round 2 strategy

To guide Round 2, performance at 50 °C was compared between protein
regions and design methods.

<div id="fig-region">

<img src="README_files/figure-commonmark/fig-region-1.png"
data-fig-alt="Box and dot plot of 50 °C activity by region and design method. Active_Site designs sit near zero; ML_Model and Rational designs in Core, Loop and Surface sit above WT."
alt="Box and dot plot of 50 °C activity by region and design method. Active_Site designs sit near zero; ML_Model and Rational designs in Core, Loop and Surface sit above WT." />

Figure 2: Activity at 50 °C by region and design method (65 designs).
Dashed line = WT (22 U/mg).

</div>

| Region      | Method   |   n | Median 50 °C (U/mg) | Beats WT |
|:------------|:---------|----:|--------------------:|---------:|
| Core        | ML_Model |   6 |               73.60 |      6/6 |
| Loop        | Rational |   8 |               68.70 |      6/8 |
| Surface     | ML_Model |   4 |               56.85 |      4/4 |
| Loop        | ML_Model |   8 |               47.00 |      7/8 |
| Core        | Rational |   4 |               37.85 |      4/4 |
| Surface     | Rational |   5 |               27.70 |      5/5 |
| Loop        | Random   |   7 |               26.00 |      4/7 |
| Surface     | Random   |   3 |               23.00 |      2/3 |
| Core        | Random   |   6 |               16.75 |      2/6 |
| Active_Site | ML_Model |   2 |                4.35 |      0/2 |
| Active_Site | Rational |   7 |                3.30 |      1/7 |
| Active_Site | Random   |   5 |                1.00 |      0/5 |

Table 2: Median 50 °C activity and number of designs above WT, per
region and method.

- **Region:** `Active_Site` is clearly worst (medians 1.0–4.35 U/mg; 1
  of 14 designs above WT), whereas `Loop`, `Core` and `Surface` reach
  16.75–73.6 U/mg.
- **Method:** `Random` designs are weak (medians 1.0–26.0 U/mg; 8 of 21
  above WT). Outside `Active_Site`, `ML_Model` beats WT in 17/18 cases
  and `Rational` in 15/17.
- **Why a Rational trio, then ML?** Single best variants are all
  `Rational`, but by group median `ML_Model` leads in `Core` (73.6) and
  `Surface` (56.85), while `Rational` leads in `Loop` (68.7 vs 47.0).
  Both methods deserve a place.

### Recommendations

1.  **Drop** `Active_Site` and deprioritize `Random` designs.
2.  **Focus** on `Core + ML_Model`, `Loop + Rational` and
    `Surface + ML_Model`.

> Groups contain only 4–8 variants with one assay per temperature, so
> these are preliminary trends, not firm effects.

## 3. Check against the raw files

The two assays of **V067** were traced in the unmodified
`data/assay_results.tsv`. Their values (139.6 and 117.9 U/mg) match this
report, and neither ID appears in `data/qc_failed.csv`.

| Assay ID | Variant | Temp (°C) | Raw activity (U/mg) | In qc_failed.csv |
|:---------|:--------|----------:|--------------------:|:-----------------|
| A135     | V067    |        30 |               139.6 | No               |
| A136     | V067    |        50 |               117.9 | No               |

Table 3: Raw records of the top hit.
