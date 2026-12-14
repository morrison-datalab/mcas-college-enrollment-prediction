# Exploring Grade 10 MCAS Achievement as an Early Indicator of College Enrollment

Can grade 10 test scores help identify Massachusetts high schools at risk of low college enrollment, two years before students graduate?

This project uses public data from the Massachusetts Department of Elementary and Secondary Education (DESE) and random forest regression to test whether grade 10 MCAS results improve predictions of a high school's college enrollment rate beyond school demographics alone.

## The Problem

College enrollment among Massachusetts public high school graduates fell from **73.6%** for the class of 2016 to **57.7%** for the class of 2025. By senior year, there is little time left to help students who are not on track. Grade 10 is the last year students take the state ELA and mathematics MCAS tests, which makes it a natural early checkpoint.

**Research question:** Can grade 10 MCAS achievement serve as an early indicator of college enrollment rates at Massachusetts public high schools?

**Hypothesis:** Adding grade 10 MCAS achievement significantly improves predictions of college enrollment rates beyond school demographics.

## Data

Three public DESE datasets, joined on school code:

| Dataset | Used for |
|---|---|
| [Enrollment: Grade, Race/Ethnicity, Gender, and Selected Populations](https://educationtocareer.data.mass.gov/Students-and-Teachers/Enrollment-Grade-Race-Ethnicity-Gender-and-Selecte/t8td-gens/about_data) | Demographics: % low income, English learners, students with disabilities |
| [Graduates Attending Institutions of Higher Education](https://profiles.doe.mass.edu/statereport/gradsattendingcollege.aspx) | Outcome: each school's college enrollment rate |
| [MCAS Achievement Results](https://educationtocareer.data.mass.gov/Assessment-and-Accountability/MCAS-Achievement-Results/i9w6-niyt/about_data) | Predictors: % of students meeting or exceeding expectations in grade 10 ELA and math |

The analysis follows the **class of 2025**, matched to the same students' spring 2023 grade 10 MCAS results and 2022–23 enrollment data. The raw files are not included because of their size (the MCAS file alone has over 2.3 million rows), but they can be downloaded from the links above.

## Approach

**Data preparation (Python, pandas)**
1. Filtered each dataset to school-level records for all students, matched to the class of 2025
2. Converted percentages and counts stored as text into numbers
3. Reshaped MCAS results into one row per school with separate ELA and math columns
4. Calculated each school's college enrollment rate (graduates enrolled in college ÷ total graduates)
5. Merged the three datasets and removed schools with missing or withheld data

**Final dataset:** 354 Massachusetts public high schools

**Analysis (scikit-learn, SciPy)**
- **Model 1:** Random forest using demographics only
- **Model 2:** Random forest using demographics + grade 10 ELA and math results
- Both models were evaluated on the same 50 train/test splits (repeated 5-fold cross-validation) using mean absolute error
- A paired t-test compared the two models' errors
- Permutation feature importance identified which features Model 2 relied on most

## Key Findings

- **The null hypothesis was rejected.** Adding grade 10 MCAS results significantly improved predictions (p < 0.001).
- **Prediction error dropped from 8.11 to 7.45 percentage points**, about an 8% improvement.
- **ELA was by far the strongest predictor** (importance 0.630), much more than math (0.102).
- **ELA and low-income percentage were strongly correlated (–0.85)**, meaning ELA and school demographics capture much of the same information.

**Bottom line:** Grade 10 MCAS scores, especially ELA, can flag college enrollment risk early, but they work best combined with demographic data.

## Recommendations

1. **Strengthen reading and writing instruction** for all high school students, since ELA was the strongest predictor.
2. **Use grade 10 ELA results with demographic data** to identify schools that may need additional college-readiness support.
3. **Pair MCAS with interim assessments** throughout the year to catch students who are falling behind sooner.
4. **Study schools that outperform their predicted enrollment rate** and share what works.

**Why it matters:** With 71,405 graduates in the class of 2025, every 1-point increase in the statewide college enrollment rate means about 714 more students going to college each year.

## Limitations

- **School-level data:** Results describe patterns across schools, not individual students.
- **Association, not causation:** The analysis shows MCAS scores and college enrollment are related, not that one causes the other.
- **No simple formula:** Random forest does not produce an equation showing each factor's exact effect.
- **Testing overlap:** Cross-validation splits reuse the same schools, which can make the significance result appear stronger than it is.
- **Missing schools:** 27 schools with college counts withheld for privacy were removed, so very small schools are underrepresented.

## Repository Contents

```
├── README.md
├── analysis.ipynb        # Data preparation and analysis
├── merged_dataset.csv    # Cleaned dataset of 354 high schools
└── early indicator presentation.pdf      # Project presentation slides
```

## Tools

Python · pandas · scikit-learn · SciPy · Jupyter Notebook

## Author

**Michael Morrison**
M.S. Data Analytics (Data Science specialization), Western Governors University

*This project was completed as the capstone for the M.S. in Data Analytics at WGU.*
