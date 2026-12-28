# Grounding Pack

## 1. Grounding Data

The following facts are based on the synthetic Swiggy restaurant dataset and the analysis performed in Parts A, B and C.

| Metric | Value | Source |
|---|---|---|
| Raw rows | 1665 | outputs/part_a_results.txt |
| Duplicate rows removed | 45 | outputs/part_a_results.txt |
| Rows after deduplication | 1620 | outputs/part_a_results.txt |
| Missing ratings | 109 | outputs/part_a_results.txt |
| Tier-1 restaurant listings | 1257 | outputs/part_a_results.txt |
| Total monthly orders | 480255 | outputs/part_a_results.txt |
| Average monthly orders | 382.0644 | outputs/part_a_results.txt |
| Average customer rating | 4.0872 | outputs/part_a_results.txt |
| Biryani investment score | 0.8050 | outputs/part_c_scores.csv |
| South Indian investment score | 0.3730 | outputs/part_c_scores.csv |
| Mughlai investment score | 0.2326 | outputs/part_c_scores.csv |
| Stable cuisine | Biryani | outputs/part_c_results.txt |
| Number of stable cuisines | 1 | outputs/part_c_results.txt |

## 2. Investment Recommendations

| Cuisine | Mean Orders | Mean Rating | Restaurants |
|---|---:|---:|---:|
| Biryani | 590.3534 | 4.1004 | 116 |
| South Indian | 442.5410 | 4.1838 | 122 |
| Mughlai | 332.2267 | 4.2032 | 75 |

Source: outputs/part_b_cuisine_table.csv

## 3. Sensitivity Analysis

- Base: Biryani, South Indian, Mughlai.
- Demand: Biryani, North Indian, South Indian.
- Quality: Desserts, Bakery, Biryani.
- Headroom: Biryani, Mughlai, Bakery.

Source: outputs/part_c_results.txt

## 4. Decision Guidelines

1. Rank cuisines by their investment scores in descending order.
2. Consider demand, customer ratings and existing restaurant counts together.
3. Give priority to cuisines that remain stable across all four weight combinations.
4. Treat unstable recommendations as conditional and validate them through pilot tests.
5. Reject a statistical null hypothesis only when the p-value is below 0.05.
6. Do not interpret failure to reject a null hypothesis as proof of equality.
7. Do not confuse correlation with causation.

## 5. Guardrails

- Never invent numbers or use unsupported external information.
- Never upload or disclose personally identifiable information (PII) to a cloud assistant.
- Clearly communicate uncertainty and data limitations.
- Use only the supplied synthetic dataset and verified project outputs.
- Do not make autonomous investment decisions. Final approval remains with the category lead.
- A single monthly snapshot cannot establish long-term trends or guarantee future performance.
