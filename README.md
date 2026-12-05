# Difference in Differences Example with Medicaid Enrollment Data

## Background

### Causal Question
- Starting in 2014, individual states within the U.S. rolled out expanded Medicaid coverage as part of the Affordable Care Act (“ACA”).
- Several natural questions arise. Was the policy successful? How do is "success" measured? One initial measure of success is the rate of uninsured. 
- What was the effect of expanded Medicaid coverage under the Affordable Care Act on the share of low-income childless adults with health insurance? (Medicaid eligibility is based in part on low-income status) 

### Data Summary and Feature Engineering
| Raw Variable Name                          | Description   | Final Variable Name    | Notes             |
|:----------------------------------|:--------------|:-------------|:--------------------------------|
| stfips                               | Name of the state      | state      | Unit variable             |
| year                 | Year        | year      | Time variable             |
| dins                | share of low-income childless adults with health insurance      | dins      | Outcome variable         |
| yexp2                | Year a state expanded Medicaid        | intervention_year        |          |
| W             | A population weight        | NA      | Variable is dropped. I do not consider population weights for this analysis             |

| Created Variable                          | Description   |
|:----------------------------------|:--------------|
| post                               | A flag for the post-intervention periods for each unit      |
| D                 | A flag for whether the unit is treated at any point in time        |
| W                | The interacted term post × D, which is a flag for treated units in a post-intervention period      |
| state_id                | Year a state expanded Medicaid        |
| dins_2013             | dins level in 2013, the year prior to the earliest intervention date        |

## Exploratory Data Analysis
*Intervention cohorts*
- There are 46 states in the data.
- Not all states are treated.
- Cohorts in 2015 to 2019 are small.

| intervention_year | Count |
|------------------|-------|
| never            | 16    |
| 2014             | 22    |
| 2015             | 3     |
| 2016             | 2     |
| 2017             | 2     |
| 2019             | 1     |

*Distribution of dins in 2008 and 2013*
- During the pre-period for all states the distribution of dins by state is very similar.
- Lowest states are around 0.550 and the highest states are around 0.775.
- States that start lower have more “room” to increase.  This could lead to heterogenous treatment effects.
<img width="629" height="470" alt="image" src="https://github.com/user-attachments/assets/6199be9d-243a-447f-96bf-ec22673e4aa0" />

*Distribution of dins in 2013 and 2019*
- Notable change in the distribution of dins between 2013 and 2019.
- Median in 2019 is near the maximum in 2013.
- Note that the histogram includes the never treated states, so it is possible that dins were trending upward over time absent the intervention.
<img width="629" height="470" alt="image" src="https://github.com/user-attachments/assets/d9d07fab-ffb8-40f0-ae90-733f0b6e706f" />

## Two-way Fixed Effects (“TWFE”) Model Excluding States with Post-2014 Interventions
*Setup*
- As a starting point, I exclude the eight states that are treated in 2015 or later.
- Creates a 2 x 2 setup where the ATT can be determined using a TWFE regression.
  - “state” (denoted as α) are the unit-fixed effects
  - “year” (denoted as λ) are the time-fixed effects
  - fitted parameter τ is the average treatment effect on the treated units:  
Yᵢₜ = αᵢ + λₜ + τWᵢₜ + εᵢₜ

*Results*
- ATT: 0.075
- P-Value: <0.0001
- 95% Confidence Interval, clustered standard errors: [0.055, 0.094]
  - This results in a wider confidence interval and helps correct for the fact that “regular” standard errors rely on an expectation of independent, identically distributed data, which does not hold in panel data.
- Interpretation: Expanded Medicaid coverage under the Affordable Care Act caused the share of low-income childless adults with health insurance to rise by about 7.5 percentage points.

*Assumptions*
1. Parallel Trends: The trajectory of outcomes across time would be the same, on average, for treatment and control groups in the absence of treatment.
2. No Anticipation: There is no “spillover” effect in pre-intervention years. For example, individuals do not enroll in Medicaid in anticipation of upcoming rule changes.

*Effect Dynamics Over time*
 - Created using series of TWFE regressions.
 - In the first regression, the pre-period is 2009, and the post-period is 2010; in the second regression, the pre-period is 2009 and 2010, and the post-period is 2011. This is repeated until the pre-period is 2009 to 2013 (the actual pre-period), and the post-period is 2014.
 - From this point, the TWFE regression is looped using the complete pre-period from 2009 to 2013 and each individual post period.
<img width="630" height="470" alt="image" src="https://github.com/user-attachments/assets/90be1baa-859f-4dd9-9737-294777ac49b8" />



