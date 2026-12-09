# Viva notes

## 30-second summary

"We audited a hiring classifier for gender bias. On Company B's data, 14% of women and 45% of men were hired. A logistic regression learned this gap. We measured it with AI Fairness 360, reduced it with reweighing and post-processing, and explained individual decisions with SHAP. Reweighing gave the best balance: the Equalized Odds gap fell from 0.24 to 0.11 while accuracy only fell from 88% to 86%."

## Key terms

**Protected attribute:** the characteristic we check for unfairness (gender). *Privileged* group: male. *Unprivileged* group: female.

**Demographic Parity:** both groups should be selected at the same rate.
`P(hired | female) - P(hired | male)`, ideal 0. It ignores whether the person was qualified.

**Disparate Impact:** the ratio of those rates, ideal 1. Below 0.8 is a warning sign (the "four-fifths rule").

**Equalized Odds:** both groups should have the same
- True Positive Rate: of those who should be hired, how many are hired
- False Positive Rate: of those who should not be hired, how many are hired

We report `max(|TPR gap|, |FPR gap|)`, ideal 0.

## The three techniques

| Technique | Stage | How it works |
|---|---|---|
| Reweighing | Before training | Weight = P(group) x P(label) / P(group, label). Hired women get weight 2.22, hired men 0.68 |
| Equalized Odds post-processing | After training | Solves a linear program for probabilities of flipping predictions so TPR and FPR match |
| Reject Option Classification | After training | Near the decision boundary, gives the favourable outcome to the unprivileged group |

## SHAP

- Based on Shapley values from game theory: each feature gets a fair share of the prediction.
- `base value + sum of SHAP values = model output` (log-odds). Above 0 means hire.
- In a waterfall plot, red pushes towards hire and blue towards reject.
- We used `LinearExplainer`, which suits logistic regression.
- One-hot columns (for example each sport) are added back into one feature. This is valid because SHAP values are additive.

**Example (Applicant A, a woman):** the baseline rejects her at 47% probability. Languages (+1.87), grade (+0.71) and master's degree (+0.62) helped; playing chess (-0.73) and an exact-science study (-0.55) hurt. Chess players in this data are 90% women. The reweighed model hires her at 80%.

## Likely questions

**Why logistic regression?** It is simple, works with sample weights, and its SHAP values are easy to interpret. The focus is fairness, not squeezing out accuracy.

**Why not just remove the gender column?** We tried: the gap barely changed (-0.291 to -0.285). Other features are proxies for gender.

**Why only Company B?** It has the largest gap, so it is the clearest case to audit. The first chart shows all four companies.

**Why drop gender "other"?** Too few applicants to estimate TPR and FPR reliably. It is a limitation.

**Why 20 splits?** The test set is only about 300 people, so one split can mislead. On the single split Reject Option has a parity gap of almost 0, but its average is -0.05.

**How did you avoid data leakage?** Post-processors were fitted on cross-validated predictions of the training data. The test set was used only for evaluation.

**Can Demographic Parity and Equalized Odds both be perfect?** Generally not when the base rates in the data differ between groups, as they do here.

**Which method would you recommend?** Reweighing, as the best trade-off. If the rule is the 80% threshold, only Reject Option met it on average.

**Is the final model fair?** No. It is fairer. Disparate impact with reweighing is 0.50, still well below 0.8.

**Any concern about reweighing here?** Yes. Gender is still an input, and the reweighed model adds points for being female (+0.73) to offset the proxies. That is explicit use of gender, which may not be legal in real hiring.

**Is Equalized Odds trustworthy here?** Only partly. The "true" labels are past hiring decisions, which are themselves biased.
