# FAERS Signal Detection: Nivolumab vs Pembrolizumab

A pharmacovigilance signal detection analysis comparing immune-related adverse 
events (irAEs) between two PD-1 checkpoint inhibitors using FDA FAERS data.

## Background

Nivolumab (Opdivo, BMS) and pembrolizumab (Keytruda, MSD) are both PD-1 
inhibitors approved for multiple oncology indications. While their mechanisms 
are similar, differences in molecular structure, dosing schedules, and approved 
indications may contribute to differences in adverse event profiles. This 
analysis applies quantitative signal detection methods to FAERS spontaneous 
reports to explore those differences.

## Data Source

- **Database:** FDA Adverse Event Reporting System (FAERS) via OpenFDA API
- **Query period:** All available reports up to API retrieval date
- **Reports retrieved:** 1,000 per drug (API limit; earliest reports returned)
- **Drugs queried:** nivolumab, pembrolizumab

> **Limitation:** OpenFDA returns the earliest 1,000 reports when no date filter 
> is applied. The dataset therefore reflects 2014–2015 reporting only. A 
> production analysis would use the full quarterly FAERS data files available 
> at fis.fda.gov.

## Methods

### Signal Detection
Disproportionality analysis was performed comparing nivolumab vs pembrolizumab 
as the reference drug (rather than the full FAERS background, to control for 
indication and class effects).

Two metrics were calculated for each reaction:

**Proportional Reporting Ratio (PRR):**
PRR = (a / (a+b)) / (c / (c+d))

**Reporting Odds Ratio (ROR) with 95% CI:**
ROR = (a × d) / (b × c)

Where:
- a = reports of reaction X with nivolumab
- b = reports of other reactions with nivolumab  
- c = reports of reaction X with pembrolizumab
- d = reports of other reactions with pembrolizumab

### Signal Threshold
Evans 2001 criteria applied — all three must be met:
- n ≥ 3 (minimum case count)
- PRR ≥ 2
- χ² ≥ 4 (Pearson chi-square, uncorrected)

### Data Quality Notes
- Only suspect drugs (drugcharacterization = "1") included
- "Malignant neoplasm progression" identified as a confounded PT 
  (disease progression miscoded as adverse event) — present in both 
  drugs at high frequency, expected in oncology FAERS data
- Zero-cell reactions (pembrolizumab n=0) flagged separately; 
  ROR calculated with 0.5 continuity correction per standard practice
- Clinical trial reports with "BLINDED: PLACEBO" as suspect drug retained 
  in dataset but noted as a source of noise

## Results

### Confirmed Signals (Evans criteria, finite PRR)

| Reaction | n (nivo) | n (pembro) | PRR | ROR | 95% CI |
|---|---|---|---|---|---|
| Lipase increased | 9 | 1 | 9.0 | 9.07 | 1.15–71.7 |
| Gamma-GT increased | 12 | 2 | 6.0 | 6.06 | 1.35–27.2 |
| Colitis | 78 | 16 | 4.9 | 5.20 | 3.02–8.98 |
| Transaminases increased | 14 | 3 | 4.7 | 4.72 | 1.35–16.5 |
| Hepatic function abnormal | 13 | 3 | 4.3 | 4.38 | 1.24–15.4 |
| Hyperthyroidism | 14 | 4 | 3.5 | 3.54 | 1.16–10.8 |
| Dehydration | 33 | 10 | 3.3 | 3.38 | 1.66–6.89 |
| Pyrexia | 98 | 37 | 2.6 | 2.83 | 1.92–4.17 |
| Cough | 19 | 7 | 2.7 | 2.75 | 1.15–6.57 |

### Clinical Interpretation

**Hepatotoxicity cluster:** Gamma-GT increased, transaminases increased, and 
hepatic function abnormal appear together as a coherent signal, suggesting 
higher hepatic irAE reporting for nivolumab in this dataset. This may partly 
reflect the higher proportion of nivolumab+ipilimumab combination reports, 
as combination therapy is associated with greater hepatotoxicity.

**Colitis:** The strongest signal by case count (n=78). Consistent with known 
irAE profile; combination regimens are a likely contributor.

**Hyperthyroidism:** Endocrine irAEs are a class effect for PD-1 inhibitors. 
The signal here may reflect indication mix or combination use differences.

**Lipase increased:** Statistically significant but wide CI (sparse data). 
Warrants monitoring; pancreatitis is a recognised but uncommon irAE.

## Outputs

| File | Description |
|---|---|
| `outputs/forest_plot_nivo_vs_pembro.png` | ROR forest plot with 95% CI |
| `outputs/heatmap_nivo_vs_pembro.png` | Reaction frequency heatmap |
| `outputs/time_trend_nivo_vs_pembro.png` | Quarterly report volume trend |
| `notebooks/01_data_exploration.ipynb` | Full analysis notebook |

## Limitations

1. **Data truncation:** Only 1,000 reports per drug retrieved; findings 
   reflect early post-approval period (2014–2015) only
2. **Indication confounding:** Nivolumab and pembrolizumab have different 
   approved indications; reported AEs may reflect patient population 
   differences rather than drug differences
3. **Combination therapy:** Many nivolumab reports include ipilimumab as 
   co-suspect drug, which inflates irAE rates relative to monotherapy
4. **Spontaneous reporting biases:** Notoriety bias, reporting fatigue, 
   and stimulated reporting affect all FAERS analyses
5. **No causality assessment:** Disproportionality analysis identifies 
   statistical signals only; clinical causality assessment requires 
   case-level review

## Reproducibility

All analysis code is in `notebooks/01_data_exploration.ipynb`. 
Requires an OpenFDA API key (free at open.fda.gov/apis/authentication/).

## Author

Slobodan Jerković | Senior Pharmacovigilance Specialist  
Portfolio project demonstrating signal detection methodology using public data.