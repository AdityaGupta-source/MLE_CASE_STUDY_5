# Case Study 5: Bias Audit of a Hiring/Loan Algorithm

Audit of an approval classifier for gender bias using IBM AI Fairness 360. It measures Demographic Parity and Equalized Odds, reduces bias with reweighing and Equalized Odds post-processing, and explains individual decisions with SHAP.

**To run it, see [SETUP_VSCODE.md](SETUP_VSCODE.md).**

## Files

| Path | Contents |
|---|---|
| `bias_audit.ipynb` | The whole project: code, results, graphs |
| `SETUP_VSCODE.md` | How to run it in VS Code |
| `VIVA_NOTES.md` | Explanation and likely questions |
| `figures/` | Graphs saved by the notebook |

## Data

A synthetic 10,000-row loan dataset generated inside the notebook (no download needed). It has two built-in problems for the audit to find: historical bias against women in the approval labels, and a proxy feature (`industry_sector`) correlated with gender. `gender` is not used to train the model.

## Results

| Stage | Statistical Parity Diff | Disparate Impact | Equal Opportunity Diff | Average Odds Diff |
|---|---|---|---|---|
| Historical labels | -0.194 | 0.621 | - | - |
| Baseline model | -0.043 | 0.883 | 0.046 | 0.027 |
| + Reweighing | -0.015 | 0.957 | 0.057 | 0.052 |
| + Equalized Odds post-processing | -0.041 | 0.887 | 0.096 | 0.036 |

Reweighing improves demographic parity but worsens equalized odds; post-processing does the reverse. The two goals pull against each other.
