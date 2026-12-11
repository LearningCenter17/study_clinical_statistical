 Methods layer** (how you calculate). This is the largest layer. Its main axis is **endpoint type × analysis purpose**, which you can lay out as a matrix:

| Endpoint type | Descriptive | Two-group comparison | Covariate / stratification adjustment | Repeated measures |
|---|---|---|---|---|
| Continuous | Mean, SD, median | t-test / Wilcoxon | ANCOVA | MMRM |
| Binary | n (%) | Chi-square / Fisher | CMH, logistic | GEE / GLMM |
| Ordinal | Frequencies | Wilcoxon | Proportional odds model | GLMM |
| Count | Event rate | Poisson | Negative binomial (with offset) | GEE |
| Time-to-event | KM median | Log-rank | Stratified Cox | Recurrent event models |



