# Viva notes

## 30-second summary

"We audited a hiring classifier for gender bias. On Company B's data, 14% of women and 45% of men were hired. A logistic regression learned this gap. We measured it with AI Fairness 360, reduced it with reweighing and post-processing, and explained individual decisions with SHAP. Reweighing gave the best balance: the Equalized Odds gap fell from 0.33 to 0.12 while accuracy only fell from 87% to 85%."

## Key terms

**Protected attribute:** the characteristic we check for unfairness (gender). *Privileged* group: male. *Unprivileged* group: female.

**Demographic Parity:** both groups should be selected at the same rate.
`P(hired | female) - P(hired | male)`, ideal 0. It ignores whether the person was qualified.

**Disparate Impact:** the ratio of those rates, ideal 1. Below 0.8 is a warning sign (the "four-fifths rule").

**Equalized Odds:** both groups should have the same
- True Positive Rate: of those who should be hired, how many are hired
- False Positive Rate: of those who should not be hired, how many are hired

We report `max(|TPR gap|, |FPR gap|)`, ideal 0.

## The two techniques

| Technique | Stage | How it works |
|---|---|---|
| Reweighing | Before training | Weight = P(group) x P(label) / P(group, label). Hired women get weight 2.22, hired men 0.68 |
| Equalized Odds post-processing | After training | Solves a linear program for probabilities of flipping predictions so TPR and FPR match |

## SHAP

- Based on Shapley values from game theory: each feature gets a fair share of the prediction.
- `base value + sum of SHAP values = model output` (log-odds). Above 0 means hire.
- In a waterfall plot, red pushes towards hire and blue towards reject.
- We used `LinearExplainer`, which suits logistic regression.
- One-hot columns (for example each sport) are added back into one feature. This is valid because SHAP values are additive.

**Example (Applicant A, a woman):** the baseline rejects her at 47% probability. Languages (+1.87), grade (+0.71) and master's degree (+0.62) helped; playing chess (-0.73) and an exact-science study (-0.55) hurt. Chess players in this data are 90% women. The reweighed model hires her at 80%.

## Likely questions

**Why logistic regression?** It is simple, works with sample weights, and its SHAP values are easy to interpret.

**Why not just remove the gender column?** Other features such as languages, debate club and sport differ by gender, so they can act as proxies for it.

**Why only Company B?** It has the largest gap, so it is the clearest case to audit.

**Why drop gender "other"?** Too few applicants to estimate TPR and FPR reliably. It is a limitation.

**How did you avoid data leakage?** The post-processor was fitted on cross-validated predictions of the training data. The test set was used only for evaluation.

**Would another split give the same numbers?** No. The test set is only about 300 people, so the numbers change with the split.

**Can Demographic Parity and Equalized Odds both be perfect?** Generally not when the base rates differ between groups, as they do here.

**Which method would you recommend?** Reweighing: it had the smaller Equalized Odds gap and lost less accuracy.

**Is the final model fair?** No. It is fairer. Disparate impact with reweighing is 0.59, still below 0.8.

**Any concern about reweighing here?** Yes. Gender is still an input, and the reweighed model adds points for being female (+0.73). That is explicit use of gender, which may not be legal in real hiring.

**Is Equalized Odds trustworthy here?** Only partly. The "true" labels are past hiring decisions, which are themselves biased.
