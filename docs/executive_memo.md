# D.4 – Executive Memo

**To:** Swiggy Category Lead  
**From:** Business Analytics Team  
**Subject:** Cuisine Catalog Investment Recommendation

## Problem

The category team needs to identify three cuisines for catalog investment to increase monthly orders while maintaining customer satisfaction and avoiding overcrowded categories. The cleaned Tier-1 dataset contains 1,257 restaurant listings generating 480,255 monthly orders.

## Challenge

The original dataset contained 45 duplicate rows, 109 missing ratings, inconsistent spellings and impossible values. These issues were addressed before analysis.

Total orders alone can favour cuisines with more restaurants. Additionally, statistical associations do not establish causation. Failure to reject a null hypothesis does not prove equality. Whether additional restaurant listings will increase demand remains uncertain: cause unknown.

## Resolution

Based on the investment scoring model, I recommend:

- **Biryani:** Investment score of 0.8050 and average monthly orders of 590.3534 per restaurant.
- **South Indian:** Investment score of 0.3730 and average customer rating of 4.1838.
- **Mughlai:** Investment score of 0.2326 and 75 existing restaurant listings.

Biryani should receive first priority because it remains stable across all four weight combinations. South Indian and Mughlai should be treated as conditional recommendations.

The main caveat is that changing the scoring weights could change the secondary recommendations. Furthermore, the synthetic dataset represents only a single monthly snapshot.

**Next step:** The Category Lead should review the scoring priorities and prepare a controlled pilot investment plan by 15 January 2027, subject to validation using actual business data.

**Sources:** outputs/part_a_results.txt, outputs/part_b_cuisine_table.csv and outputs/part_c_results.txt.
