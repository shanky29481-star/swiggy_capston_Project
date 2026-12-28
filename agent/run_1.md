Which three cuisines should Swiggy’s category team invest in next, and how sure are we?
Based on the supplied synthetic Swiggy grounding pack (Parts A–C), the three cuisines ranked highest for catalog investment are Biryani, South Indian, and Mughlai.

Confidence is moderate-to-low overall: only Biryani is stable across all four weight scenarios (Base, Demand, Quality, Headroom), while South Indian and Mughlai are conditional recommendations sensitive to how weights are set. All figures come from synthetic data representing a single monthly snapshot and require human verification before any investment decision.

Recommended Cuisines
Rank	Cuisine	Investment Score	Mean Monthly Orders	Mean Rating	Restaurants	Stability Across Weight Sets	Supporting Evidence
1	Biryani	0.8050	590.3534	4.1004	116	Stable (appears in Base, Demand, Quality, and Headroom)	Highest score by a wide margin; orders are ~54.5% above the overall Tier-1 average (382.0644) and ratings slightly exceed the overall average (4.0872).
2	South Indian	0.3730	442.5410	4.1838	122	Unstable / Conditional (appears in Base and Demand only)	Second-highest score; strong demand (~15.8% above overall average) and above-average ratings, but drops out under Quality and Headroom weights.
3	Mughlai	0.2326	332.2267	4.2032	75	Unstable / Conditional (appears in Base and Headroom only)	Third-highest score; highest mean rating among the three, but orders sit below the overall average and it drops out under Demand and Quality weights.
Sensitivity & Stability Summary
Stable recommendation (1 cuisine): Biryani is the only cuisine present in all four sensitivity sets (Base, Demand, Quality, Headroom), making it the primary priority.
Unstable / conditional recommendations: South Indian and Mughlai do not hold across every scenario. Alternative weight sets surface North Indian (Demand), Desserts (Quality), and Bakery (Headroom), showing that secondary picks depend heavily on executive priorities.
Confidence & Correlation vs. Causation
Correlation vs. causation: Higher mean orders alongside specific ratings or restaurant counts show association, not proof that adding listings causes higher orders or that higher ratings drive volume. Missing ratings (109 rows) and deduplication removals (45 of 1,665 raw rows; 1,620 remaining; 1,257 Tier-1 listings) also limit precision.
Statistical caveats: Per the decision guidelines, statistical tests are not included in the grounding pack, so no p-values or hypothesis rejections can be claimed—and absence of proof of a difference does not prove equality.
Limitations
Synthetic & snapshot data: Results reflect a synthetic dataset and a single monthly snapshot (480,255 total monthly orders); they do not represent actual Swiggy business performance, establish long-term trends, or guarantee future demand.
Incomplete file context: Only the grounding pack values are supplied here (underlying CSV/TXT/MD files are not attached), so exact weight formulas, non-top-3 scores, and per-cuisine missing-rating counts cannot be verified.
Suggested Next Steps
Confirm weight priorities with the category lead: Decide whether the business prioritizes demand volume, quality, or catalog headroom before finalizing picks 2 and 3.
Run controlled pilot tests: Validate South Indian and Mughlai (and check North Indian, Desserts, and Bakery where relevant) with localized catalog experiments rather than full-scale rollout.
Audit data quality & refresh longitudinally: Inspect the 109 missing ratings and track multi-month actuals (with human sign-off) before committing capital.
