# Hypothesis Test Notes

## Objective
To determine whether the new onboarding campaign (Treatment group) improves the paid conversion rate compared to the existing experience (Control group).

---

## Hypotheses

### Null Hypothesis (H0):
There is no difference in paid conversion rate between Control and Treatment groups.

### Alternate Hypothesis (H1):
The Treatment group has a higher paid conversion rate than the Control group.

---

## Type of Test
One-tailed test

---

## Significance Level
0.05 (5%)

---

## Metric Tested
Paid Conversion Rate

---

## Reason for Choosing Metric
This metric directly reflects revenue growth and is the primary business goal of the experiment.

---

## Test Method
A two-sample proportion (Z-test) was conducted to compare conversion rates between Control and Treatment groups.

---

## Test Inputs

- Control Conversion Rate = (from analysis file)
- Treatment Conversion Rate = (from analysis file)
- Sample sizes = number of users in each group

---

## Decision Rule

- If p-value < 0.05 → Reject Null Hypothesis
- If p-value ≥ 0.05 → Fail to Reject Null Hypothesis

---

## Result Interpretation

- If p-value is less than 0.05:
  → The Treatment group performs significantly better
  → Campaign is effective

- If p-value is greater than 0.05:
  → No strong evidence of improvement
  → More testing needed

---

## Business Interpretation

The hypothesis test helps determine whether observed improvements in conversion are statistically significant and not due to random chance.

This result supports the final decision on whether to launch the new onboarding experience.