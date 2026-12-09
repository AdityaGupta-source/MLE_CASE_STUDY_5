# Case Study 5: Bias Audit of a Hiring Algorithm

Audit of a hiring classifier for gender bias using IBM AI Fairness 360, with mitigation (reweighing and post-processing) and SHAP explanations.

**To run it, see [SETUP_VSCODE.md](SETUP_VSCODE.md).**

## Files

| Path | Contents |
|---|---|
| `bias_audit.ipynb` | The whole project: code, results, graphs, conclusions |
| `SETUP_VSCODE.md` | How to run it in VS Code |
| `VIVA_NOTES.md` | Explanation and likely questions |
| `data/` | Dataset |
| `figures/`, `results/` | Graphs and metrics saved by the notebook |

## Dataset

[Utrecht Fairness Recruitment Dataset](https://www.kaggle.com/datasets/ictinstitute/utrecht-fairness-recruitment-dataset) by ICT Institute, from Kaggle, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (Burda, P. and Van Otterloo, S., "Fairness definitions explained and illustrated with examples", https://doi.org/10.54822/PASR6281). It is synthetic data. The audit uses Company B, female and male applicants (981 rows).

## Results

| Model | Accuracy | Demographic Parity diff | Equalized Odds diff |
|---|---|---|---|
| Baseline | 0.871 | -0.291 | 0.332 |
| Reweighing | 0.854 | -0.136 | 0.123 |
| Equalized Odds post-processing | 0.810 | -0.116 | 0.179 |

Differences are female minus male; closer to 0 is fairer. Bias is reduced, not removed.
