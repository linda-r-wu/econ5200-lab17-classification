[README.md](https://github.com/user-attachments/files/35649597/README.md)
# Classification: Ranking Is Not Calibration

## Objective

I studied why ranking loans by risk is different from giving accurate default probabilities, and how that affects lending decisions.

## Methodology

- Simulated 8,000 loans and fitted logistic regression and random forest models.
- Compared AUC, Brier scores and reliability diagrams.
- Trained another forest on a balanced sample and checked its predictions against the actual default rate.
- Used separate calibration and evaluation rows to test Platt scaling.
- Compared decision costs when a missed default costs 8 times a false alarm.
- Wrote an expected calibration error function and used a module that reports ranking and calibration separately.

## Key Findings

The logistic regression and random forest had AUCs of **0.8389** and **0.8232**, but the forest’s predicted probabilities never exceeded **0.735**.

Balancing the training sample kept AUC at **0.8249**, but raised the mean predicted default rate to **38.8%**, compared with the actual **13.3%**.

On the evaluation rows, Platt scaling reduced the balanced forest’s Brier score from **0.1710 to 0.0930**, while AUC stayed unchanged. At the cost-based threshold, the cost fell from **791.7 to 508.3 per 1,000 decisions**, measured in units of one false alarm.

Expected calibration error was about **0.2613 before calibration** and **0.0242 afterward**. My function produced a small difference from the check’s hard-coded Platt value, so I documented the mismatch rather than claiming every check passed.
