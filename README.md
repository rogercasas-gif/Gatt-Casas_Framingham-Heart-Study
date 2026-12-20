# What a Published Risk Score Can Teach the LASSO

Final project for Statistical Modelling and Inference (Barcelona School of Economics, MSc in Data Science Methodology), by Julian Gatt and Roger Casas, December 2026.

The project asks whether the published SCORE2 equations can guide a LASSO that predicts ten-year cardiovascular disease in the Framingham Heart Study, and whether the latent risk profiles that clustering uncovers carry new information and persist within a person. The report tells the whole story, the interactive summary retells it visually, and the notebook contains the code behind every number.

## Contents

```
01_report/                Framingham_Report_Gatt_Casas.pdf
02_interactive_summary/   framingham_summary_Gatt_Casas.html   (open in any browser)
                          framingham_summary_Gatt_Casas.qmd    (Quarto source)
                          project_overview.png                 (diagram used in the first tab)
03_notebook/              framingham_analysis_Gatt_Casas.html  (knitted notebook, code and output)
                          framingham_analysis_Gatt_Casas.Rmd   (R Markdown source)
                          results/results.rds                  (saved results read by the summary)
                          figures/                             (figures used in the report)
```

The report is the document to read first. Its Appendix B reproduces the notebook in full, so the PDF is self-contained. The summary and the notebook can be opened directly as HTML files, without installing anything.

## How to reproduce the results

1. Install R (we used version 4.3.3) together with `riskCommunicator`, the package that provides the data, and the packages `glmnet`, `mgcv`, `modelSelection`, `selectiveInference`, `mclust`, `lme4`, `knitr`, `rmarkdown`, `dplyr`, `tidyr` and `ggplot2`.
2. Knit `03_notebook/framingham_analysis_Gatt_Casas.Rmd`, for instance with the Knit button in RStudio or with `rmarkdown::render("framingham_analysis_Gatt_Casas.Rmd")` from that folder. A first run takes about half an hour, mostly in the nested cross-validation, and it rewrites `figures/` and `results/results.rds`. Later runs reuse the cached chunks.
3. To rebuild the summary, install Quarto together with the R packages `tidyverse`, `plotly`, `DT` and `gt`, and run `quarto render framingham_summary_Gatt_Casas.qmd` inside `02_interactive_summary`. The summary reads `../03_notebook/results/results.rds`, so the three folders should keep their relative positions.

Every random step uses a fixed seed. The Bayesian model selection relies on posterior sampling, however, so results obtained with other versions of R or of the packages may differ slightly in the last digits from those reported.

## Data

The data are the Framingham Heart Study teaching dataset prepared by the NHLBI (BioLINCC), which the notebook loads directly from the R package `riskCommunicator`, so no data file is included here. The extract was anonymised for teaching, and its documentation states that it is not appropriate for publication purposes, so the results are meant as a methodological exercise rather than as epidemiological findings.
