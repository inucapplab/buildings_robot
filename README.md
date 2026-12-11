# Social Acceptance of Indoor Delivery Robots in Office Buildings: Analysis Code (R, release v3)

Analysis code for the manuscript "Social Acceptance of Indoor Delivery Robots in Office Buildings: Evidence from a Scenario-Based Visual Survey" (Buildings, third revision). All results in this version were generated in R.

## Contents

- `[script file name].R`: single script that scores the survey data and runs every analysis reported in the manuscript, including Appendix B.

Individual responses (N = 62) are **not** included in this repository (see "Data availability").

## Requirements

- R 4.5.1 (2025-06-13). `sessionInfo()` is printed at the end of the script and lists the package versions used.
- Packages: `readxl`, `dplyr`, `psych`, `lavaan`, `ggplot2`, `patchwork`

```r
install.packages(c("readxl", "dplyr", "psych", "lavaan", "ggplot2", "patchwork"))
```

## How to run

1. Place the survey export in a local folder.
2. Set `data_file` in section 0 of the script to the path of that file.
3. Run the script from top to bottom (`source("[script file name].R")`).

The script prints its results to the console. Random seed: 2026 (set before each bootstrap and the parallel analysis). Percentile bootstrap: 5000 resamples. Parallel analysis: 500 iterations.

Outputs written to the working directory: `Figure5_revised2.png` and `Figure5_revised.pdf` (Figure 5).

## Input data format

- File: Excel workbook (`.xlsx`), sheet name `Form Responses 1`, one row per respondent, 62 complete responses. The script stops if the number of rows is not 62 or any value is missing.
- Columns are read by position, so header text does not matter. Column 1 and columns after 25 (including formula columns) are not read.

| Column | Variable | Content |
|---|---|---|
| 2 | gender | Gender (script expects the label "여성" for female) |
| 3 | age | Age group (script expects "20대" for 20s) |
| 4 | job | Occupation (script expects "학생" for student) |
| 5 | use | Use experience |
| 6–7 | yield1, yield2 | Yielding scenario, Condition 1 and 2 ratings |
| 8–9 | clear1, clear2 | Clearance scenario, Condition 1 and 2 ratings |
| 10–11 | stairs1, stairs2 | Stairs / level change scenario |
| 12–13 | gate1, gate2 | Security gate scenario |
| 14–15 | obst1, obst2 | Sudden obstacle scenario |
| 16–20 | Q10–Q14 | Socio-psychological items |
| 21–24 | Q15–Q18 | Technical items |
| 25 | accept | Overall acceptance (outcome) |

- Rating items are numeric and positively worded (no reverse scoring). Scenario difference scores range from −6 to 6 and composite scores from 1 to 7.
- Scenario differences are Condition 2 − Condition 1. For clearance, Condition 2 is the less favorable condition, so the sign is reversed ("aligned" scores).

## Where results are produced in the script

- Section 3: Table 2 (respondent characteristics)
- Section 4: Table 3 (paired comparisons, Holm adjustment, Wilcoxon checks)
- Section 5: factor structure and reliability
- Section 6: original Table 4 routine (raw p-values only)
- Section 7: Table 5 (path model, bootstrap indirect effects)
- Section 8: moderation models and simple slopes
- Section 9(a)–(d): robustness checks
- Section 9(e): extended SEM fit indices
- Section 9(f): Table B2, clearance alignment and Q12 allocation (specifications 1–4)
- Section 9(g): Table B2, favorable-condition level (specification 6)
- Section 9(h): parallel analysis, Table B2 Q15 checks (specifications 7–8), and the **revised Table 4** with 95% CIs and Holm-adjusted p-values
- Section 9(i): full moderation tables, simple slopes with 95% CIs
- Section 9(j): Figure 5

## Data availability

Individual responses are not publicly shared, as stated in the Data Availability Statement of the manuscript. The code runs on any file in the format above.
