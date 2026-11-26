# Crop-Insurance Payout Prediction: Does Pooling Crops Help Chickpea?

Course project (CS2994, Question 34). Score: 9.9/10.

## Question
Under India's crop insurance scheme (PMFBY), a payout is triggered when a district's yield falls below a threshold (80% indemnity level). Chickpea has limited history, so would training on rice, pearl millet and groundnut as well improve how well we predict chickpea payouts?

## Data
- ICRISAT district-level agricultural data, 1990-2015
- 20,000 labelled district-years: rice 8,595, pearl millet 3,118, groundnut 4,028, chickpea 4,259
- Train: harvests up to 2010. Test: 2011-2014 (879 chickpea rows), used once at the end

## Method
- Four training sets: chickpea-only, pooled (all four crops), pooled with crop-by-feature interactions, and kharif-only (no chickpea)
- Three model families: logistic regression, random forest, gradient boosting
- Tuned with year-by-year validation (2006-2010)
- Baselines: "never pay" and "last year repeats"
- 95% confidence intervals from 1,000 bootstrap resamples (seed 42)
- Leakage checks run, not assumed

## Findings
- Pooling does not help. It made logistic regression worse (test AUC 0.070 lower) and made no detectable difference for random forest or boosting.
- The kharif-only model, which never sees chickpea, ranked chickpea risk worse than chance (AUC 0.449).
- Pooling also lost when chickpea data were scarce. With 25% of districts, pooled AUC was 0.495 vs 0.607 for chickpea-only.
- Likely reason: chickpea is sown after the monsoon, so the kharif rain pattern does not carry over.

## Files
- `CS2994_CIA_Q34_Notebook.ipynb`: full analysis (Google Colab)
- `CS2994_CIA_Q34_Report.docx`: written report

## Tools
Python, pandas, scikit-learn, Google Colab
