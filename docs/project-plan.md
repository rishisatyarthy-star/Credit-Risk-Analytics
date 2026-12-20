# Credit Risk Analytics: Project Plan

_Last updated: 20 December 2026_

## Highlights

1. **A business decision, not just a model.** The project ends with a credit policy recommendation: which customers to flag, at what score cutoff, and what that does to default rate and expected loss.
2. **Industry credit-risk methods.** Weight of Evidence binning, Information Value, a points-based scorecard, and the metrics banks report (Gini, KS, calibration).
3. **Genuinely relational SQL.** A normalised schema with a long-format statement table, window functions, views, and data-quality checks written as SQL.
4. **Reproducible delivery.** One script rebuilds everything (renv, `run_all.R`), with a Quarto report on GitHub Pages and a one-page executive summary.
5. **Fairness check.** The model is compared with and without SEX, including a proxy check.

## Project overview

**Headline question:** if a card issuer used this data to set a credit policy, which customers should it flag as high risk, and what would that policy save?

The project builds a relational database of 30,000 credit card customers in SQLite, analyses default drivers with SQL and R, develops a logistic regression scorecard, and turns the model into a cutoff policy with a quantified trade-off between defaults caught and good customers declined. It also tests whether the model treats demographic groups differently.

The emphasis is on practical SQL and R proficiency and sound statistical reasoning, not on model complexity.

## Research questions

The original five questions stay. Questions 2 and 3 get sharper, and two new questions carry the business and fairness angle.

1. **Demographic risk:** How do default rates vary by age, education, marital status and credit limit, with confidence intervals?
2. **Repayment behaviour:** Do customers who fall further behind month on month default more than customers with the same current arrears but a stable history?
3. **Credit utilisation:** Is the utilisation trend over six months (rising, flat, falling) a stronger signal than a single month’s utilisation?
4. **Statistical significance:** Which characteristics are significantly associated with default, and which of those have a practically meaningful effect size?
5. **Predictive modelling:** How well does a logistic regression scorecard rank risk (AUC, Gini, KS) and how well calibrated are its probabilities, compared with a one-variable baseline?
6. **Credit policy (new):** At what score cutoff does the model best balance defaults avoided against good customers turned away, under stated cost assumptions?
7. **Fairness (new):** Does removing SEX from the model change accuracy or approval rates by group, and do other variables act as proxies for it?

## Dataset

**Source:** [UCI Machine Learning Repository, Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients) (Yeh and Lien, 2009). 30,000 Taiwanese cardholders, six months of history (April to September 2005), and a binary target. About 22% of customers default.

Known quirks to resolve and document in a data-decisions log before any analysis:

| Issue | Detail | Planned handling |
| --- | --- | --- |
| Target name | Column is `default payment next month` | Rename once, to `default_next_month`, in the load script |
| Repayment column gap | Columns run PAY\_0, PAY\_2 to PAY\_6 (no PAY\_1) | Rename to month names in the long table |
| Undocumented repayment codes | PAY\_ values -2 and 0 are not in the data dictionary | Treat -2, -1, 0 as “no arrears”; keep a flag for -2 (no usage) |
| Undocumented categories | EDUCATION has 0, 5, 6; MARRIAGE has 0 | Merge into “other” and state why |
| Negative bills | Some BILL\_AMT values are below zero (overpayment) | Floor utilisation at 0 and add an overpaid flag |
| Class imbalance | About 22% positive | Stratified split; threshold chosen on purpose |

Limitations to state up front: one country, one bank, one year (2005), and no application-time data, so it is a behavioural rather than an application scorecard.

## Technical stack

| Tool | Purpose |
| --- | --- |
| SQLite | Relational database |
| SQL | Schema, data-quality checks, views, window functions |
| R + RStudio | Analysis and modelling |
| DBI + RSQLite | R queries the database directly, no CSV hand-offs |
| dplyr, tidyr | Data manipulation |
| ggplot2 | Visualisation |
| scorecard (R package) | WoE binning, Information Value, points scaling |
| pROC or yardstick | ROC, AUC, threshold metrics |
| Quarto | Report with code, results and text together; published to GitHub Pages |
| renv | Locks package versions so anyone can rerun it |
| Git + GitHub | Version control, commits per phase |

## Methodology

### Phase 1: Data acquisition and preparation

- Download the raw file and keep it untouched in `data/raw/`.
- Profile every column: ranges, undocumented codes, duplicates, negative values.
- Write `docs/data_decisions.md`: each quirk, the choice made, and why.
- Design the schema on paper before writing SQL.

### Phase 2: SQL database and analysis

Schema, built by one script `sql/01_schema.sql`:

- `customers`: one row per customer (id, limit, sex, education, marriage, age, default flag).
- `monthly_statements`: one row per customer per month, 180,000 rows (month, repayment status, bill amount, payment amount), with a foreign key to `customers`.
- Lookup tables for education, marriage and repayment-status codes.

Analysis, each query saved as a numbered `.sql` file with a comment saying what it answers:

- Data-quality checks as queries that should return zero rows (orphans, impossible ages, unmapped codes).
- Default rates by segment with `GROUP BY`, `CASE` bands and joins to lookups.
- Window functions (core, not optional): months in arrears, longest arrears streak, month-on-month change in utilisation with `LAG`, ranking customers within limit bands.
- A view `customer_features` that produces one modelling row per customer. R reads this view, so feature logic lives in SQL.

### Phase 3: Exploratory analysis in R

- Connect with DBI and read `customer_features`.
- Distributions, with log scales for skewed bill and payment amounts.
- Default rate by segment with 95% confidence intervals.
- Correlation check among the 18 bill, payment and status columns to spot redundancy.

### Phase 4: Statistical inference

- Chi-squared tests for categorical variables, with Cramér’s V as effect size.
- Wilcoxon rank-sum tests for skewed amounts (t-tests on log values as a cross-check), with effect sizes.
- Holm correction across all tests.
- Write each result as “significant and meaningful”, “significant but tiny”, or “not significant”. With 30,000 rows this distinction is the finding.

### Phase 5: Scorecard modelling

- Stratified 70/30 train/test split, fixed seed.
- Baseline: logistic regression on the latest repayment status alone.
- WoE binning and Information Value on the training set; drop variables with IV below 0.02.
- Main model: logistic regression on WoE variables, including the SQL-engineered behavioural features.
- Interpret coefficients and odds ratios; check coefficient signs make business sense.
- Convert to a points scorecard (for example 600 points at 50:1 odds, 20 points to double the odds).
- Evaluate on the test set: AUC, Gini, KS, a calibration plot, and a lift table by score decile.
- Optional extension: one tree-based benchmark (random forest or gradient boosting) to show what the simpler model gives up, if anything.

### Phase 6: Credit policy and fairness

- State a cost assumption, for example a missed default costs 5 times the profit lost by declining a good customer. Vary it as a sensitivity check.
- Plot expected cost against score cutoff and recommend a cutoff.
- Report what that cutoff means in plain numbers: share of customers flagged, defaults caught, good customers declined.
- Fairness: refit without SEX; compare AUC and flag rates by sex in both models; test whether other variables predict SEX (proxy check).

### Phase 7: Reporting

- Quarto report published to GitHub Pages.
- One-page executive summary for a non-technical reader: the question, the recommendation, three charts.
- README with a results snapshot, a how-to-run section, and the data-decisions log linked.

## Deliverables and repository layout

1. SQLite database rebuilt from raw data by one command, with a schema diagram.
2. Numbered SQL files covering checks, segmentation, window functions and the feature view.
3. R scripts for EDA, inference, scorecard and policy analysis.
4. A points-based scorecard with documented bins and coefficients.
5. Evaluation: AUC, Gini, KS, calibration, lift, and the cutoff recommendation.
6. A fairness section with the with-and-without-SEX comparison.
7. Quarto report on GitHub Pages, one-page executive summary, and a README.

```
credit-risk-analytics/
  README.md
  run_all.R              # rebuilds db, runs analysis, renders report
  renv.lock
  data/raw/              # original file, never edited
  sql/
    01_schema.sql
    02_load.sql
    03_quality_checks.sql
    10_segment_default_rates.sql
    20_window_arrears.sql
    30_customer_features_view.sql
  R/
    01_eda.R
    02_inference.R
    03_scorecard.R
    04_policy_fairness.R
  report/
    report.qmd
    executive_summary.qmd
  docs/
    data_decisions.md
    schema.png
```

## Success criteria

- [ ] A fresh clone runs `run_all.R` and reproduces the database, every result and the report.
- [ ] Every data-cleaning choice is written down with a reason.
- [ ] Data-quality queries all return zero rows.
- [ ] At least three window-function queries answer real questions, not demos.
- [ ] Each statistical test reports an effect size and a plain-English reading.
- [ ] The scorecard beats the one-variable baseline on test-set AUC, and the report says by how much.
- [ ] The report recommends a specific cutoff and shows what changes if the cost assumption changes.
- [ ] The fairness comparison is reported with numbers, whatever it finds.
- [ ] A non-technical reader understands the executive summary in two minutes.

## Timeline

About 15–19 working days, or roughly 3–4 weeks part time. If time runs short, cut the tree-based benchmark first, then the GitHub Pages publishing; keep the policy and fairness sections.

| Phase | Days |
| --- | --- |
| 1. Data acquisition, profiling, decisions log | 1–2 |
| 2. SQL schema, checks, analysis, feature view | 4–5 |
| 3. EDA in R | 2 |
| 4. Statistical inference | 1–2 |
| 5. Scorecard modelling and evaluation | 3 |
| 6. Credit policy and fairness | 2 |
| 7. Report, executive summary, README | 2–3 |
