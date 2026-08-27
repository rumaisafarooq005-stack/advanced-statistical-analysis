# Advanced Statistical Analysis & Hypothesis Testing

One-day inferential statistics project.

## Included
- Jupyter Notebook
- Shapiro-Wilk normality test
- Kolmogorov-Smirnov normality test
- Welch two-sample t-test
- Mann-Whitney U test
- One-Way ANOVA
- Two-Way ANOVA
- Tukey HSD post-hoc tests
- Distribution plots and assumption checks
- Automatic findings summary

## Dataset
The notebook looks for `data/california_housing_train.csv`.
If it is absent, it attempts to load California Housing through scikit-learn.
If that is unavailable, it creates a reproducible fallback dataset.

## Run
```bash
pip install -r requirements.txt
jupyter notebook
```

Open:
`notebooks/advanced_statistical_analysis.ipynb`

Run all cells before submission.
