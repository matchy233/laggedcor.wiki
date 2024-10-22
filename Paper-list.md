# Method

## Alternative method for lagged correlation calculation

1. Plain old `ccf` 
  - [`funtimes/ccf_boot`](https://rdrr.io/cran/funtimes/src/R/ccf_boot.R)
    - calculates Spearman and Pearson at the same time with sieve bootstrapping
  - Requires stationary - Augmented Dickey-Fuller test (also automatically done by `ccf_boot`?
2. Fit a VAR model by minimizing BIC, and then look at the impulse-response function
3. [Visibility graph algorithm](https://pmc.ncbi.nlm.nih.gov/articles/PMC8925311/)
4. Detrended fluctuation analysis

## Causal Inference on Time Series

1. [A review from Nature](https://www.nature.com/articles/s43017-023-00431-y#Sec2) (it's for environmental science but the main idea is good)
2. [A very good arxiv preprint (not sure if it's published or not)](https://arxiv.org/pdf/[2102.05829](https://arxiv.org/pdf/2102.05829))