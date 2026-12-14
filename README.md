# Socioeconomic Factors and School Performance
This analysis assesses how socioeconomic background and study habits are associated with students' final grades. 

The main finding is that students' background (such as their parents' education and family income) is much more closely linked to their final grades than the things students can control (like study hours and attendance).

Even so, no single factor determines an individual student's final grade.

## Data source
- **Dataset:** [Grade prediction based on socioeconomic factors](https://www.kaggle.com/datasets/chaitanyajamble/grade-prediction-based-on-socioeconomic-factors) by Chaitanya Jamble, Kaggle
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (Creative Commons Attribution 4.0 International)
- **Changes:** The raw file in `data/raw/` is unmodified. The cleaned version, created by `notebooks/02_cleaning.ipynb`, is saved in `data/processed/`.

**Note:** This is a synthetic dataset, so findings illustrate analysis methods rather than real-world conclusions.

## Key findings

### Q1: Which factors are most strongly associated with final grades?

To compare factors, students are split into groups for each factor (for example, income brackets from Low to High), and the average final grade of each group is calculated. The **gap** is the difference between the highest and lowest scoring groups: if one group averages 70% and another 60%, the gap is 10 points. Comparing these gaps across all factors shows that:

-	**Parents' education and family income** are most strongly associated with final grade (gaps of about 14 to 15 points).
-	**Study hours and attendance** have the next strongest association (gaps of about 5 to 6.5 points).
-	**Gender, age and school type** show almost no difference in final grades (gaps of under 1 point).

![Factors ranked by difference in average grade](figures/q1_factor_ranking.png)

Looking more closely at family income, grades rise steadily from the lowest to the highest bracket, but the groups overlap a lot: many students from lower-income families score higher than students from higher-income families. So even the strongest factors don't determine an individual student's grade.

![Final grade by family income bracket](figures/q1_income_boxplot.png)

Full analysis: [notebooks/03_eda.ipynb](notebooks/03_eda.ipynb)

### Q2: Do "controllable" factors matter more than background?

To answer this question, the factors were divided into three groups: controllable (e.g. study hours, attendance), partly controllable (e.g. internet access, tutoring) and background (e.g. parents' education, family income). For each group, a linear regression (a method that predicts final grades from that group's factors) was used to measure what share of the differences in final grades the group explains. The results show that:

-	**No:** background factors are much more closely linked to final grades than controllable ones. Together, they explain about 17% of the differences between students' grades, compared with about 7% for controllable factors and 6% for partly controllable ones.
-	**Most of the differences in final grades are not explained** by any single group of factors. Even the group most strongly associated with final grades explains only about 17% of the differences in grades.

![Share of differences in final grades explained by each group of factors](figures/q2_r_squared_by_group.png)

Full analysis: [notebooks/04_regression.ipynb](notebooks/04_regression.ipynb)

## Method
-	**Load and check:** Checked the data types, missing values, duplicates and unusual values. Planned the analysis and grouped the factors. ([notebook 01](notebooks/01_load_and_check.ipynb))

-	**Cleaning:** Removed duplicates, set implausible study-hours values to missing, and dropped columns that were not needed. ([notebook 02](notebooks/02_cleaning.ipynb))

-	**Exploration:** Correlations for numeric factors, average grades per group for categorical factors, and a ranking of all factors by grade gap. ([notebook 03](notebooks/03_eda.ipynb))

-	**Regression:** Linear regression to predict final grades from each group's factors and compare the results between groups. The comparison was also checked for fairness by using the same students for every group and comparing adjusted R-squared, which accounts for the number of factors. ([notebook 04](notebooks/04_regression.ipynb))

## Limitations
-	**Synthetic data:** The findings illustrate the method, not real schools.

-	**Association, not causation:** The analysis shows which factors go together with higher grades, but not whether they cause them.

-	**Grouping:** The factor grouping is a judgement call. A different grouping could shift the Q2 results.

-	**Few controllable factors:** Only 3 controllable factors were measured, compared with twelve background factors, so the Controllable group's lower result may partly reflect having fewer factors rather than less importance.
- **Overlapping factors:** Internet access, computer access and extra tutoring are all more common in higher-income families (for example, internet access rises from 35% in the Low income bracket to 72% in the High bracket). Part of their association with final grades may reflect income, and this analysis does not separate the effect of these factors from the effect of income.

-	**Most of the variation is unexplained:** Even the strongest group of factors explains only about 17% of the differences in final grades, so most of what affects grades isn't captured in this dataset.

## Next steps

If I were to extend this project, I would like to:

- **Repeat the analysis on real data**, to check whether the patterns hold outside a synthetic dataset.

- **Include more controllable factors** (e.g. homework completion, sleep or screen time), to test whether students' behaviour matters more than this data suggests.

## How to run

1. Download or clone this repository.
2. Install the required libraries: `pip install -r requirements.txt`
3. Open the notebooks in the `notebooks` folder in order (01 to 04), using Jupyter or VS Code, and run all cells. Notebooks 03 and 04 can also be run on their own, using the cleaned data included in `data/processed/`.