# Part C.3 – Investment Recommendations

## 1. Recommended Cuisines

Based on the investment score, the following three cuisines are recommended for catalog investment.

| Cuisine | Mean Orders | Mean Rating | Restaurants | Score |
|---|---:|---:|---:|---:|
| Biryani | 590.3534 | 4.1004 | 116 | 0.8050 |
| South Indian | 442.5410 | 4.1838 | 122 | 0.3730 |
| Mughlai | 332.2267 | 4.2032 | 75 | 0.2326 |

## 2. Sensitivity Analysis

- Base: Biryani, South Indian, Mughlai
- Demand: Biryani, North Indian, South Indian
- Quality: Desserts, Bakery, Biryani
- Headroom: Biryani, Mughlai, Bakery

Biryani is the only stable cuisine across all four weight combinations. Therefore, it should receive first priority for catalog investment.

South Indian and Mughlai are conditional recommendations because their rankings depend on the selected weights. A small-scale pilot is recommended before expanding investment.

## 3. Score Gap

The score gap between third-ranked Mughlai and fourth-ranked Desserts is 0.0262, calculated using the full-precision scores in Python.

This small gap indicates that the third investment choice is sensitive to changes in scoring weights.

## 4. Caveats and Limitations

Correlation does not imply causation. Adding more restaurants does not necessarily increase monthly orders.

The dataset is synthetic and represents only a single monthly snapshot. It cannot capture seasonal demand or long-term customer behaviour.

## 5. Conclusion

Prioritise Biryani for catalog investment and conduct pilot tests for South Indian and Mughlai before making larger investment decisions.

Sources: outputs/part_b_cuisine_table.csv, outputs/part_c_scores.csv and outputs/part_c_results.txt.
