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



<img width="629" height="470" alt="image" src="https://github.com/user-attachments/assets/d9d07fab-ffb8-40f0-ae90-733f0b6e706f" />
