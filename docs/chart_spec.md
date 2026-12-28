# D.3 – Chart Specification

## Chart 1: Total Monthly Orders by Cuisine

- **Business question:** Which cuisines contribute the highest total monthly orders?
- **Chart type:** Horizontal bar chart.
- **Visualisation rule:** Comparison across categories.
- **X-axis:** Total monthly orders (number of orders).
- **Y-axis:** Cuisine name.
- **Baseline:** Zero, to prevent exaggeration of differences and avoid a lie factor greater than 1.
- **Colour:** Use colour-blind-friendly blue bars and orange to highlight the selected cuisine.
- **Source:** outputs/part_b_cuisine_table.csv

| Cuisine | Total Orders |
|---|---:|
| North Indian | 97609 |
| Fast Food | 72194 |
| Biryani | 68481 |
| South Indian | 53990 |
| Chinese | 53622 |
| Pizza | 32215 |
| Mughlai | 24917 |
| Desserts | 21060 |
| Street Food | 20337 |
| Bakery | 16951 |
| Continental | 10464 |
| Healthy Bowls | 8415 |

## Chart 2: Customer Ratings vs Demand

- **Business question:** How are average customer ratings associated with average monthly orders across cuisines?
- **Chart type:** Scatter plot.
- **Visualisation rule:** Relationship between two numerical variables.
- **X-axis:** Mean customer rating (out of 5).
- **Y-axis:** Mean monthly orders per restaurant.
- **Baseline:** Both axes start at zero to provide context and avoid exaggerating differences.
- **Colour:** Use blue points and orange for the selected cuisine. Label points with cuisine names and avoid rainbow colours.
- **Source:** outputs/part_b_cuisine_table.csv

| Cuisine | Mean Rating | Mean Orders |
|---|---:|---:|
| Biryani | 4.1004 | 590.3534 |
| South Indian | 4.1838 | 442.5410 |
| Mughlai | 4.2032 | 332.2267 |
| Desserts | 4.5202 | 219.3750 |
| Bakery | 4.3551 | 242.1571 |
| North Indian | 4.0635 | 508.3802 |
| Pizza | 4.0125 | 332.1134 |
| Healthy Bowls | 4.2581 | 150.2679 |
| Fast Food | 3.8124 | 465.7677 |
| Street Food | 3.9636 | 282.4583 |
| Chinese | 3.8902 | 380.2979 |
| Continental | 4.0751 | 160.9846 |

Correlation between ratings and orders does not establish causation.

## Chart 3: Cuisine Investment Score

- **Business question:** Which three cuisines should receive priority for catalog investment?
- **Chart type:** Diverging horizontal bar chart.
- **Visualisation rule:** Comparison and ranking across categories.
- **X-axis:** Investment score (dimensionless).
- **Y-axis:** Cuisine name.
- **Baseline:** Zero, allowing positive and negative scores to be compared accurately without exaggeration.
- **Colour:** Use colour-blind-friendly blue for positive scores and orange for negative scores. Label the top three recommendations.
- **Source:** outputs/part_c_scores.csv

| Cuisine | Investment Score |
|---|---:|
| Biryani | 0.8050 |
| South Indian | 0.3730 |
| Mughlai | 0.2326 |
| Desserts | 0.2063 |
| Bakery | 0.1634 |
| North Indian | 0.0914 |
| Pizza | -0.1612 |
| Healthy Bowls | -0.2448 |
| Fast Food | -0.2628 |
| Street Food | -0.2928 |
| Chinese | -0.3842 |
| Continental | -0.5259 |

## Dashboard Layout and Filters

The dashboard will use a tiled layout, with Chart 1 and Chart 2 placed side by side and Chart 3 positioned below them. Chart 1 will act as an interactive cuisine filter for Charts 2 and 3. A cuisine selection filter will allow the category lead to examine individual cuisines or all cuisines. Investment scores will retain their original values rather than being recalculated when filters are applied. All charts will use consistent labels, readable scales and colour-blind-friendly colours.

The dashboard supports investment decisions using synthetic data from a single monthly snapshot and does not establish future performance.
