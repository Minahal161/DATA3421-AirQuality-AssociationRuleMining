<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/3fe5bb14-484b-47a2-a3cc-112ca9d52981" />

# DATA3421-AirQuality-AssociationRuleMining
This repository contains the methodology, code, and results of an air quality analysis project, along with presentation slides and final report. We use Apriori and FP-Growth association rule mining on the UCI Air Quality dataset to find combinations of weather conditions and chemical sensor responses that occur alongside high carbon monoxide (CO) and nitrogen dioxide (NO₂), and we check whether those patterns still hold in a later time period. Dataset: https://archive.ics.uci.edu/dataset/360/air+quality

## Overview

The goal of this project was to find understandable patterns between temperature, humidity, sensor responses, and relatively high CO and NO₂ concentrations, and to see how consistently those patterns appear later. It is not a forecasting model and it does not establish what causes pollution. We framed it around three research questions:

- **RQ1:** Which temperature and humidity conditions are associated with high CO or NO₂?
- **RQ2:** Which sensor responses are associated with high pollution, and does adding weather conditions help?
- **RQ3:** Do the discovered rules continue to meet our criteria in a later period?

We mined frequent itemsets with both Apriori and FP-Growth (they found identical results), then evaluated rules using support, confidence, and lift. Sensor-based rules were strong and fairly stable: 94 of 129 still met our criteria later. Atmosphere-only rules were weaker and much less stable: only 5 of 18 did. Adding weather to a sensor rule sometimes raised confidence in the discovery period, but the median gain fell to about zero in the later period.

## Summary of Work Done

### Data

- **Type:** Tabular time-series data from the UCI Machine Learning Repository. The input is a semicolon-separated CSV of hourly readings from a multisensor device at road level in a polluted Italian city.
- **Size:** 9,471 rows and 17 columns originally. After removing 114 completely empty rows and 2 empty columns, 9,357 hourly observations and 15 columns remained, covering March 10, 2004 to April 4, 2005.
- **Attributes:** Reference measurements for CO, NOx, NO₂, benzene, and NMHC; five metal-oxide sensor responses (S1 to S5); and temperature (T), relative humidity (RH), and absolute humidity (AH). Date and time were combined into one timestamp.
- **Outcomes:** High CO and high NO₂. High is a relative category (the top third of the discovery data), not a health threshold.
- **Instances (Split):** After cleaning, 6,941 complete observations were split chronologically, 70% discovery (4,858 hours, March 10 to December 21, 2004) and 30% later validation (2,083 hours, December 21, 2004 to April 4, 2005).

### Preprocessing / Data Clean Up

- The dataset uses -200 to mark missing values. We replaced it with `NaN`, which revealed 16,701 missing measurement cells.
- The NMHC reference column was excluded because 90.23% of it was missing.
- Missing values were not interpolated. The gaps were long (up to 173 hours for CO, NOx, and NO₂), so interpolation would have filled days with invented values. Instead, we used **complete-case analysis**, which kept 74.18% of the hourly records.
- High pollution readings were kept rather than removed as outliers, since unusually high values matter for the research question.
- Continuous variables were converted to Low / Medium / High using tertile cut points (1/3 and 2/3 quantiles) fitted only on discovery data and then applied unchanged to validation. Each hour became a one-hot transaction with 33 item indicators (11 variables × 3 levels).

| Variable | Low / Medium cut | Medium / High cut |
|---|---|---|
| CO (mg/m³) | 1.4 | 2.5 |
| NO₂ (µg/m³) | 81 | 116 |
| Temperature (°C) | 16.8 | 24.0 |
| Relative humidity (%) | 38.3 | 56.2 |
| Absolute humidity | 0.9383 | 1.2722 |

Each variable was split into thirds of the discovery data, so these cut points are the 33rd and 67th percentiles. For example, a CO reading below 1.4 mg/m³ is labeled CO=Low, 1.4 up to 2.5 is CO=Medium, and 2.5 or more is CO=High. These labels are relative to this dataset, not health thresholds, and the same cut points were reused unchanged on the later validation period.

### Data Visualization

<img width="1389" height="590" alt="image" src="https://github.com/user-attachments/assets/c5b87f6e-139c-4d37-bad5-339603980211" />

Missing readings were not evenly scattered. They appear in long blocks that overlap across variables, which is why simple interpolation was a poor choice.

<img width="1189" height="788" alt="image" src="https://github.com/user-attachments/assets/dde9351b-4514-461c-bb2e-78a858e3d371" />


CO, NOx, NO₂, and benzene all show a morning peak and an evening peak, with the evening peak higher for CO, NO₂, and benzene. These patterns fit daily changes in urban activity, but traffic or other causes cannot be established from this data alone.

<img width="1126" height="990" alt="image" src="https://github.com/user-attachments/assets/a5dca532-d611-428a-a295-75a98a7dfc58" />

Several pollutants and sensors are strongly correlated (CO and benzene about 0.93, S2 and benzene about 0.98, CO and NOx about 0.80). S3 and NOx are negatively correlated (about −0.66), a reminder that a higher sensor response does not always mean a higher concentration of the gas in its label. The strong S2 and benzene link is why S2 was left out of the primary sensor rules.

## Problem Formulation

### Input/Output

- **Input:** Discretized hourly categories for temperature, humidity, and sensor responses (S1, S3, S4, S5).
- **Output:** Directional association rules of the form antecedent → CO=High or antecedent → NO₂=High, each scored by support, confidence, and lift.

### Methods

Association rule mining fits this problem because the goal is to find readable combinations of conditions, not a black-box prediction. Apriori builds candidate itemsets level by level and prunes infrequent ones. FP-Growth compresses the data into a tree and mines it without candidate generation. We ran both on the same transactions as a cross-check.

| Metric | Meaning | Calculation |
|---|---|---|
| Support | How often both sides occur among all hours | P(A and B) |
| Confidence | How often B occurs when A is present | P(B given A) |
| Lift | Confidence relative to how common B already is | P(B given A) / P(B) |

Because high CO and high NO₂ each occur in about one-third of discovery hours, a lift of at least 1.10 is a stricter screen than the 30% confidence cutoff.

## Mining and Rule Evaluation

- Minimum itemset support of 2% (at least 98 hours) with a maximum itemset length of 3.
- Apriori and FP-Growth both found 3,174 frequent itemsets with identical support values.
- Rules were screened with support ≥ 2%, confidence ≥ 30%, and lift ≥ 1.10, leaving 4,822 directional rules before research-question filtering.
- Consequents were restricted to CO=High or NO₂=High, and contradictory categories of the same variable were not allowed in a rule.
- **RQ1** used atmospheric antecedents only (T, RH, AH): 18 rules.
- **RQ2** required at least one primary sensor in the antecedent, with an optional atmospheric condition: 129 rules.

## Results

### RQ1: Atmospheric conditions

| Rule | Support | Confidence | Lift |
|---|---|---|---|
| RH=Low → NO₂=High | 15.0% | 45.1% | 1.325 |
| AH=Low + T=High → NO₂=High | 2.4% | 50.9% | 1.496 |

High NO₂ appeared in about 45 of every 100 low-humidity hours, compared with 34 of every 100 hours overall. The second rule has the highest lift but is much rarer. T, RH, and AH are physically related, so these are not independent causes.

### RQ2: Sensor responses

| Rule | Support | Confidence | Lift |
|---|---|---|---|
| S1=High + S3=Low → CO=High | 23.0% | 93.5% | 2.650 |

**Did adding weather help?** We compared each sensor-plus-weather rule against its sensor-only parent.

| Measure | Result |
|---|---|
| Matched sensor-plus-weather rules | 85 |
| Improved confidence in discovery | 51 of 85 |
| Median confidence gain (discovery) | +2.57 percentage points |
| Median confidence gain (later period) | about 0.00 percentage points |
| Improved in both periods | 31 of 81 evaluable rules |

Weather sometimes added information, but not consistently.

### RQ3: Chronological validation

We re-scored the discovery rules on the later period using the same fixed cut points, with at least 1% support, 30% confidence, and 1.10 lift.

| Rule family | Discovered | Pass later (1% support) | Pass later (2% support) |
|---|---|---|---|
| RQ1: atmosphere | 18 | 5 (27.8%) | 2 |
| RQ2: sensors | 129 | 94 (72.9%) | 89 |


The mix of conditions changed a lot between periods. High NO₂ went from 34.0% of hours in discovery to 70.1% in validation under the same fixed cut points. For RH=Low → NO₂=High, confidence rose from 45.1% to about 77.7% while lift fell from 1.325 to about 1.108, because lift divides by how common the outcome already is. This is descriptive temporal consistency, not proof of prediction accuracy.

### Robustness checks

| Setting | RQ1 rules | RQ2 rules |
|---|---|---|
| Min support 1.5% | 20 | 129 |
| Min support 2.0% (primary) | 18 | 129 |
| Min support 3.0% | 17 | 121 |
| Min support 5.0% | 11 | 94 |
| Quartiles instead of tertiles | 24 | 158 |
| Including sensor S2 | n/a | 171 |

More rules does not mean better rules. Quartiles change what "High" means (the top 25% instead of the top 33%), and adding S2 simply gives the miner more features.

### Supplementary WHO threshold analysis

To check that a statistical tertile is not the same as a health level, we also tested the WHO one-hour NO₂ guideline value of 200 µg/m³ as a separate outcome. Only 94 of 4,858 discovery hours (1.93%) reached it, which is below the 2% support floor, so this analysis used 0.5% support, 5% confidence, and 1.10 lift. It produced 27 rules, 23 of which met the criteria later. These numbers should not be compared directly with the primary results, and this analysis does not show WHO compliance or health impact.

## Conclusions

Sensor responses showed the strongest associations with high CO and NO₂, and most of those rules (94 of 129) kept meeting our criteria later. Atmospheric conditions showed interpretable associations with high NO₂, but most of those rules did not hold in the later period. Adding weather to a sensor rule modestly improved confidence in discovery, but the gain did not hold in the later period. The results also show how much the outcome depends on choices made along the way, including the cleaning method, the category definitions, and the features offered to the miner. Changes in outcome prevalence and seasonality made confidence and lift harder to read in the later period.

### Limitations

- Missing data was uneven across hours and months. Complete-case selection may under-represent some periods (for example, only 25 of 390 original 03:00 observations were kept).
- The discovery and validation periods cover different seasons, so a rule that changes may reflect seasonality instead of a changed relationship.
- Sensors and weather variables are correlated with each other, so a strong co-occurrence is not an independent effect.
- Single monitoring location and a single period of about 13 months.
- Rule metrics describe co-occurrence. They are not causal effects, significance tests, or forecasting accuracy, and many candidate rules were screened.

## Future Work

### Next Steps

We would try binning with domain-informed cut points across more pollutants to see which rules survive. We would also add time of day as an item, since the hourly plots show clear morning and evening peaks that the current rules do not use. A record spanning multiple full years would let the validation period cover the same seasons as discovery.

### Other Potential Studies

Rules from this project could be tested as simple features in a predictive model to see whether they add anything beyond the raw sensor values. It would also be interesting to repeat the analysis at other monitoring sites to see whether the same sensor and weather patterns appear.

## How to Reproduce Results

### 1. Environment and Resources

We recommend running this locally in Jupyter Notebook or JupyterLab (Google Colab also works if you upload air+quality.zip to the session first). The following Python libraries are required:

- `pandas` and `numpy` for data handling
- `matplotlib` and `seaborn` for visualizations
- `mlxtend` for the reference Apriori and FP-Growth implementations

### 2. Execution Steps

1. **Download the data:** Download `air+quality.zip` from the [UCI repository](https://archive.ics.uci.edu/dataset/360/air+quality) and place it in the same folder as the notebook. You don't need to unzip it, since the notebook reads `AirQualityUCI.csv` directly from the zip.
2. **Load and clean:** Read the CSV with a semicolon separator and comma decimals, drop empty rows and columns, build the timestamp, and convert `-200` to `NaN`.
3. **Explore:** Run the missingness, distribution, correlation, and hourly-pattern cells.
4. **Complete cases and split:** Drop NMHC, keep complete cases (6,941 rows), and split chronologically 70/30.
5. **Discretize:** Fit tertile cut points on the discovery data only and apply them to both periods.
6. **Mine itemsets:** Run Apriori and FP-Growth with 2% support and maximum length 3, then confirm they agree (3,174 itemsets).
7. **Build rules:** Compute support, confidence, and lift, then filter for RQ1 and RQ2.
8. **Validate:** Re-score the discovery rules on the later period with the fixed cut points.
9. **Sensitivity checks:** Run the support, quartile, S2, and WHO-threshold checks.
    
## Overview of Files in Repository

- [`DATA3421_FinalProject (1).ipynb`](DATA3421_FinalProject%20%281%29.ipynb): The primary notebook containing the full pipeline, from loading and cleaning through itemset mining, rule evaluation, validation, and sensitivity checks. Running it also creates `tables/` (CSV outputs) and `figures/` (PNG charts) folders.
- [`DATA3421_Final_Report.pdf`](DATA3421_Final_Report.pdf): The written report with full methodology and discussion.
- [`DATA 3421 Final Project Presentation.pdf`](DATA%203421%20Final%20Project%20Presentation.pdf): The slide deck presented in class.
- `README.md`: This file.

## Software Setup

### Required Packages

- `pandas`: Data manipulation and analysis.
- `numpy`: Numerical operations, including `searchsorted` for category assignment.
- `matplotlib` and `seaborn`: The heatmaps, histograms, correlation matrix, and charts.
- `mlxtend`: Reference Apriori and FP-Growth implementations used to verify the custom versions.

### Installation Instructions

```bash
pip install pandas numpy matplotlib seaborn mlxtend jupyter
```

## Data

The dataset is the UCI Air Quality dataset: https://archive.ics.uci.edu/dataset/360/air+quality. The raw CSV uses a semicolon separator and comma decimal marks, and `-200` marks a missing measurement.


## Citations

De Vito, S., Massera, E., Piga, M., Martinotto, L., & Di Francia, G. (2008). On field calibration of an electronic nose for benzene estimation in an urban pollution monitoring scenario. *Sensors and Actuators B: Chemical*, 129(2), 750-757.

UCI Machine Learning Repository. Air Quality. https://archive.ics.uci.edu/dataset/360/air+quality
