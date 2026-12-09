# Viva notes

## 30-second summary

"We audited a loan-approval classifier for gender bias using AI Fairness 360. The historical approvals were biased: 32% of women and 52% of men were approved. A logistic regression trained without the gender column was less biased, but a proxy feature, industry sector, still leaked some of it. Reweighing brought Demographic Parity close to fair, while Equalized Odds post-processing improved Equalized Odds instead. We then used SHAP to explain individual decisions."

## Key terms

**Protected attribute:** gender. *Privileged* group: male (1). *Unprivileged*: female (0). Differences are female minus male, so 0 is fair.

**Demographic Parity:** both groups approved at the same rate.
- Statistical Parity Difference: `P(approved | female) - P(approved | male)`, ideal 0
- Disparate Impact: the ratio of the two rates, ideal 1; below 0.8 fails the "four-fifths rule"

**Equalized Odds:** both groups have the same True Positive Rate and False Positive Rate.
- Equal Opportunity Difference: the TPR gap, ideal 0
- Average Odds Difference: the average of the TPR gap and the FPR gap, ideal 0

**Fairness through unawareness:** leaving the protected attribute out of the model. It is not enough, because proxy features carry the same information.

## The techniques

| Technique | Stage | How it works |
|---|---|---|
| Reweighing | Before training | Gives each (group, label) combination a sample weight so group and label become independent. No rows are changed or relabelled |
| Equalized Odds post-processing | After training | Learns group-specific rules, with some randomization, so TPR and FPR match. Needs no retraining, so it suits a vendor model you cannot change. Fitted on one half of the test set and evaluated on the other half |

## SHAP

- Splits one prediction into a contribution from each feature. The contributions add up to the model output.
- `LinearExplainer` is exact for logistic regression. We explain the reweighed model.
- Applicant #9003 was denied (39% approval probability): late payments (-0.27) and income (-0.08) pushed towards denial, credit score (+0.27) and debt-to-income (+0.24) pushed towards approval.
- Matched pair: two applicants with identical finances, differing only in `industry_sector`, get approval probabilities of 0.425 and 0.412. That gap is the proxy at work.

## Likely questions

**Why synthetic data?** It lets us plant a known bias so we can check the audit finds it, and it needs no download. The code is the same for real data: replace the data-generating cell with a DataFrame.

**Why is the baseline less biased than the labels?** Credit score, income and the other legitimate features predict approval better than gender did, so the model partly ignores the bias in the labels.

**Why does Equal Opportunity / Average Odds get worse after reweighing?** Demographic Parity and Equalized Odds cannot generally both be satisfied when group base rates differ, so improving one can hurt the other. Which one to prioritize is a policy decision.

**When use pre- vs post-processing?** Pre-processing (reweighing) when you can retrain and want an audit-friendly fix. Post-processing when the model is frozen or belongs to a vendor.

**Is the final model fair?** It is fairer, not perfectly fair. The proxy feature still has a small effect (mean |SHAP| 0.027).

**What does the matched-pair test show?** That "we do not use gender" is not the same as "our model is fair".

**What is the real root cause?** The biased historical labels. Model-side fixes treat the symptoms; the approval process itself needs review.

**Any limitations?** Synthetic data, one random split, and a single protected attribute. The post-processing figures come from only half of the test set (about 1,500 people).
