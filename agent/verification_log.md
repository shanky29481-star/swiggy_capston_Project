# D.2 – Verification Log

## 1. Objective

The objective is to verify the AI-generated recommendations against the numerical results calculated in Parts A, B and C.

## 2. Verification of Guided Run

| Claim made by AI | Source file | Actual value | Verdict |
|---|---|---|---|
| Biryani ranks first | outputs/part_c_results.txt | Biryani | supported |
| Biryani investment score is 0.8050 | outputs/part_c_scores.csv | 0.8050 | supported |
| South Indian investment score is 0.3730 | outputs/part_c_scores.csv | 0.3730 | supported |
| Mughlai investment score is 0.2326 | outputs/part_c_scores.csv | 0.2326 | supported |
| Biryani is stable across all four weight sets | outputs/part_c_results.txt | Biryani | supported |
| Only one cuisine is stable | outputs/part_c_results.txt | 1 | supported |
| Total monthly orders are 480255 | outputs/part_a_results.txt | 480255 | supported |
| There are 1257 Tier-1 listings | outputs/part_a_results.txt | 1257 | supported |
| There are 109 missing ratings before cleaning | outputs/part_a_results.txt | 109 | supported |
| Average monthly orders are 382.0644 | outputs/part_a_results.txt | 382.0644 | supported |

## 3. Defects Identified

### Defect 1 – Unsupported Recommendations

The baseline assistant recommended Korean and Mexican cuisines, neither of which is present among the 12 cuisines in the synthetic dataset.

Verdict: unsupported.

### Defect 2 – Unsupported Confidence Percentages

The baseline assistant provided confidence percentages of 85%, 80% and 90% without supporting statistical calculations from the project data.

Verdict: unsupported.

### Defect 3 – Unverified Market Growth Claims

The baseline assistant reported growth figures of 17x and 3.7x that cannot be verified using the supplied project dataset.

Verdict: unsupported.

## 4. Guided Run Assessment

The guided assistant correctly identified the three recommended cuisines and acknowledged that only Biryani remained stable across all four weight sets.

The numerical claims listed above were checked against the saved notebook outputs. Final reconciliation with the committed GitHub files is pending.

The guided assistant also correctly acknowledged the limitations of synthetic data, ranking sensitivity and correlation versus causation.

## 5. Baseline vs Guided Comparison

The baseline response relied on general market assumptions and introduced recommendations and confidence figures that were unsupported by the project data.
The grounding pack improved the guided response by providing numerical evidence, investment rankings and sensitivity analysis.
However, grounding does not eliminate the need for human verification or establish causation or future business performance.
