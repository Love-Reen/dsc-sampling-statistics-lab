# Sampling Statistics: Sampling Error and Standard Error

![Standard error by sample size](images/standard_error_by_sample_size.png)

How well does a sample mean estimate a population mean, and how does that improve with sample size? This notebook answers both questions exactly. It lists **every possible sample** from a small population: six pumpkins weighing 19, 14, 15, 9, 10 and 17 lbs (μ = 14).

## What the notebook shows

- **Sampling error:** with n = 2 there are 15 possible samples, and only 1 of them has a mean exactly equal to 14. Individual samples are usually wrong.
- **Unbiasedness:** for every sample size (n = 1 to 5), the average of all possible sample means is exactly **14.0**, the population mean.
- **Standard error shrinks with n.** The spread of sample means drops from 3.56 lbs (n = 1) to 0.71 lbs (n = 5). That matches the theoretical value σ/√n × √((N−n)/(N−1)), which includes the finite-population correction because samples are drawn without replacement.

| n | Possible samples | Standard error (lbs) |
|---:|---:|---:|
| 1 | 6 | 3.56 |
| 2 | 15 | 2.25 |
| 3 | 20 | 1.59 |
| 4 | 15 | 1.13 |
| 5 | 6 | 0.71 |

## Run it

```bash
pip install -r requirements.txt
jupyter notebook index.ipynb
```

**Tools:** Python, NumPy, itertools, Matplotlib

*Originally a Flatiron School / Moringa School data science lab, completed and written up.*
