# Case Study 5: Bias Audit of a Hiring Algorithm

Audit of a hiring classifier for gender bias using IBM AI Fairness 360, with mitigation (reweighing and post-processing) and SHAP explanations.

## Run it

Full VS Code instructions: [SETUP_VSCODE.md](SETUP_VSCODE.md).

Open the notebook (from this folder, in PowerShell):

```powershell
.\.venv\Scripts\jupyter.exe notebook bias_audit.ipynb
```

In VS Code, open `bias_audit.ipynb` and pick the `.venv` kernel. The notebook is already saved with all outputs, so you can present it without re-running.

Setting up on another computer (Python 3.12):

```powershell
py -3.12 -m venv .venv
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Files

| Path | Contents |
|---|---|
| `bias_audit.ipynb` | The whole project: code, results, charts, conclusions |
| `SETUP_VSCODE.md` | Setup steps and rules for running in VS Code |
| `VIVA_NOTES.md` | Explanation and likely questions for the evaluation |
| `data/` | Kaggle dataset |
| `figures/` | Charts saved by the notebook |
| `results/` | Metric tables as CSV |

## Dataset

[Utrecht Fairness Recruitment Dataset](https://www.kaggle.com/datasets/ictinstitute/utrecht-fairness-recruitment-dataset) by ICT Institute, from Kaggle, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (Burda, P. and Van Otterloo, S., "Fairness definitions explained and illustrated with examples", https://doi.org/10.54822/PASR6281). Synthetic data; the file used is `recruitmentdataset-2022-1.3.csv` (4,000 rows). The audit uses Company B, female and male applicants (981 rows).

## Main result (average of 20 splits)

| Model | Accuracy | Demographic Parity diff | Equalized Odds diff |
|---|---|---|---|
| Baseline | 0.880 | -0.355 | 0.243 |
| Reweighing | 0.864 | -0.198 | 0.105 |
| Equalized Odds post-processing | 0.807 | -0.152 | 0.107 |
| Reject Option post-processing | 0.777 | -0.050 | 0.208 |

Differences are female minus male; closer to 0 is fairer. Bias is reduced, not removed.
