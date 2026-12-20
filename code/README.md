# Code

`All_Code.Rmd` contains the full R solution for Q1 to Q5, one section per question. Each section is self-contained and can be run on its own.

## Where this code comes from

`All_Code.Rmd` is the code printed in the appendix of the team paper (pages 24–80), extracted from the PDF text. The code logic, parameters and random seeds are unchanged; nothing was added. The only changes are:

- comments, printed messages and the column names of the exported Excel tables are translated from Chinese into English;
- indentation was re-applied (it was lost in the PDF).

## Requirements

R ≥ 4.2 and these packages:

```r
install.packages(c("knitr", "rmarkdown", "writexl", "openxlsx"))
```

## Run

Open `All_Code.Rmd` in RStudio and run the chunks in order, or knit the whole file:

```r
rmarkdown::render("All_Code.Rmd")
```

| Section | What it does | Output | Approx. runtime* |
|---|---|---|---|
| Q1 | Exact cover time for the given plan | console | < 1 s |
| Q2 stage 1 | Multi-start L-BFGS-B on a smoothed objective | console | ~2 s |
| Q2 grid search | Grid seeding + L-BFGS-B, Top-20 table | console | ~1 min |
| Q3 | Random search + local refinement + bisection | `result1.xlsx` | ~5 min |
| Q4 | Line-of-sight candidates + combination search | `result2.xlsx` | ~5 min |
| Q5 | Two-stage greedy over 5 drones and 3 missiles | `result3.xlsx` | ~1 min |

\* single core of a cloud VM.

## Verified results

Re-running this file reproduces every result in the paper exactly:

| | Paper | This code |
|---|---|---|
| Q1 cover time | 1.435082 s | 1.435082 s |
| Q2 best (stage 1) | 4.726 s | 4.726 s |
| Q2 Top-1 (grid) | v = 110.0119, θ = 3.114266, 4.702 s | identical |
| Q3 cover time | 5.390449 s | 5.390449 s |
| Q4 union cover time | 8.390 s | 8.390 s |
| Q5 total cover (M1 / M2 / M3) | 20.78 s (9.19 / 6.84 / 4.75), 8 grenades | identical |

Random seeds are fixed in the code (`2025`, `20250905`, `20250906`).

## Known issue (Q4)

The grenade-vs-own-drone safety check (`check_ballistic_vs_uav()`) returns `FALSE` for every one of the 4,096 combinations, because a grenade starts at its drone's position at the moment of release. This contradicts the paper's assumption 3 (no collision between a grenade and the drone that drops it), so the code falls back to the best combination overall. That plan (8.390 s) passes all grenade-to-grenade checks. A cleaner fix is to start the check a short time after release or drop it, in line with assumption 3.
