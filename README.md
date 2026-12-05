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
*Introduction*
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
 - Setup
   - Created using series of TWFE regressions.
   - In the first regression, the pre-period is 2009, and the post-period is 2010; in the second regression, the pre-period is 2009 and 2010, and the post-period is 2011. This is repeated until the pre-period is 2009 to 2013 (the actual pre-period), and the post-period is 2014.
   - From this point, the TWFE regression is looped using the complete pre-period from 2009 to 2013 and each individual post period.
 - Takeaways
   - No anticipation assumption holds.
   - Policy takes about two years to be fully realized.

| year  | att     |
|-----:|-----------:|
| 2014 | 0.048579   |
| 2015 | 0.074952   |
| 2016 | 0.083816   |
| 2017 | 0.076859   |
| 2018 | 0.078850   |

<img width="630" height="470" alt="image" src="https://github.com/user-attachments/assets/90be1baa-859f-4dd9-9737-294777ac49b8" />

*Parallel Trends and Heterogenous Effects*
- Setup
  - Reminder: dins_2013 is the dins level of each state in 2013, just prior to the intervention.
  - Split the states into two groups, above median 2013 dins and below median 2013 dins.
  - Plot the average dins of these two groups over time split between treatment and control.
- Takeaways
  - Treatment and control groups have similar pre-treatment behavior.
  - The "Low" starting point states, on average, have a greater delta between the treatment and control in the post-period.
  - The policy corresponds to a change in non-treatment dins as well.
<img width="630" height="470" alt="image" src="https://github.com/user-attachments/assets/309be0a3-343b-4f3d-bc01-2cd19fef7b60" />

- Exploration of heterogenous treatment effects
  - Interact the dins group variable with W in the TWFE model so that the model returns an ATT for each group.
  - ATT dins_group = high: 0.092
  - ATT dins_group = low: 0.071
<img width="630" height="470" alt="image" src="https://github.com/user-attachments/assets/2a0ac49b-3d74-4bb4-95ba-81f4b6ca224e" />

## Staggered Adoption: Cohort Groups
*Introduction*
- TWFE regression directly estimated the ATT for all treated units.
- To handle staggered adoption, instead estimate the group-time effects for each treated cohort.
- For example, the ATT(g=2014, t=2014) is the treatment effect for units treated in 2014 in the year 2014.
- This quantity can be calculated manually using the difference-in-differences from four conditional means:
  - ATT(2014,2014)=(E[Y|D=1,t=2014]- E[Y|D=1,t=2013])-(E[Y|D=0,t =2014]- E[Y|D=0,t=2013])
- In this setup, D=1 refers to units that are treated in 2014 and D = 0 refers to units that are never treated.
  - This means that there must be parallel trends between the 2014 cohort and never treated units specifically.
  - Note: It is also valid and possible to use "not yet treated" as the D = 0.
- The ATT(2014, 2014) is 0.042.
  - I used this manually calculated result to confirm the results of the subsequent regression.<br>
- It is possible to return all group-time ATTs by altering the TWFE functional form and collecting the fitted τ_(g,t)
![Event study regression equation](equation.png)

*Results*
- Each group is positively influenced by the intervention
- No anticipation periods (except Group 2017).
- Notes:
  - The post 2014 cohorts are small.
  - CSDID library in python is great for these analyses.
<img width="990" height="536" alt="image" src="https://github.com/user-attachments/assets/3a1b342c-39d1-429c-80cb-f9a99fda5a76" />

-  These results can also be aggregated.
  -  ATT: 0.0668
  -  95% CI: [0.0517, 0.0819]
  -  No anticipation periods.
<img width="989" height="481" alt="image" src="https://github.com/user-attachments/assets/634a4558-84d9-47b6-bf78-11ff861313d8" />

- Takes about two years for the treatment to achieve its full effect.
- The treatment effect has dropped slightly.
  - This may be because all states, on average for both treated and untreated, start to see rises in dins in 2014 (as graphed above)

| Event Time | TWFE Model Excluding Units Treated After 2014 | Staggered Adoption with Cohort Groups |
|---|---:|---:|
| Treatment year | 0.049 | 0.043 |
| Treatment year + 1 | 0.075 | 0.065 |
| Treatment year + 2 | 0.084 | 0.075 |
| Treatment year + 3 | 0.077 | 0.071 |
| Treatment year + 4 | 0.079 | 0.073 |
| Aggregate ATT | 0.077 | 0.068 |

## Biased Model and Bacon Decomposition
*Introduction*
- If the standard TWFE is ran using all the data, the "biased" ATT is 0.070, which is very similar to the unbiased ATT of 0.068.
- Why do these data result in an ATT that is similar between the two approaches?
- One way to visualize "bias" is through Bacon Decomposition.
- Bacon Decomposition decomposes the TWFE ATT parameter into all the of 2 x 2 difference-in-differences combinations underlying the result.
  - For example, in a 3 group scenario: early treated units, late treated units, and untreated units.  The TWFE ATT parameter can be decomposed into a weighted average of the four 2 x 2 difference-in-differences calculations:
      1.	Early v. Untreated
      2.	Late v. Untreated
      3.	Early v. Late
      4.	Late v. Early ("Forbidden Comparison" b/c already treated "Early" units are the control)
- With six treatment cohorts (as there are in this data), there are 25 2x2 difference-in-differences comparisons.
  - Many will be forbidden (e.g., 2015 treated v. 2014 control)

*Results*
- Because a large majority of units are either untreated or treated in 2014, the existence of forbidden comparisons does not have a large impact on the overall ATT.
  -  Weight on Late vs Early is low.
  -  Note: bacondecomp python library can create these outputs quickly.

| # | Treated | Control | Estimate | Weight | Type |
|---:|---|---|---:|---:|---|
| 1 | 2014 | 2015 | 0.066569 | 0.019423 | Early vs Late |
| 2 | 2015 | 2014 | 0.030657 | 0.016186 | Late vs Early |
| 3 | 2014 | 2016 | 0.050191 | 0.025898 | Early vs Late |
| 4 | 2016 | 2014 | 0.054293 | 0.017265 | Late vs Early |
| 5 | 2015 | 2016 | 0.004156 | 0.002060 | Early vs Late |
| 6 | 2016 | 2015 | 0.041763 | 0.001177 | Late vs Early |
| 7 | 2014 | 2017 | 0.048755 | 0.019423 | Early vs Late |
| 8 | 2017 | 2014 | 0.077061 | 0.009712 | Late vs Early |
| 9 | 2015 | 2017 | 0.008627 | 0.002060 | Early vs Late |
| 10 | 2017 | 2015 | 0.063994 | 0.000883 | Late vs Early |
| 11 | 2016 | 2017 | 0.014519 | 0.000785 | Early vs Late |
| 12 | 2017 | 2016 | 0.031976 | 0.000294 | Late vs Early |
| 13 | 2014 | 2019 | 0.088171 | 0.064744 | Early vs Late |
| 14 | 2019 | 2014 | 0.025483 | 0.010791 | Late vs Early |
| 15 | 2015 | 2019 | 0.061097 | 0.008240 | Early vs Late |
| 16 | 2019 | 2015 | 0.027470 | 0.001177 | Late vs Early |
| 17 | 2016 | 2019 | 0.090775 | 0.004709 | Early vs Late |
| 18 | 2019 | 2016 | 0.005429 | 0.000589 | Late vs Early |
| 19 | 2017 | 2019 | 0.110885 | 0.001766 | Early vs Late |
| 20 | 2019 | 2017 | 0.033589 | 0.000196 | Late vs Early |
| 21 | 2014 | Never | 0.074936 | 0.621542 | Never vs timing |
| 22 | 2015 | Never | 0.046864 | 0.082401 | Never vs timing |
| 23 | 2016 | Never | 0.082729 | 0.050226 | Never vs timing |
| 24 | 2017 | Never | 0.102274 | 0.021189 | Never vs timing |
| 25 | 2019 | Never | 0.030944 | 0.017265 | Never vs timing |

![Bacon Decomo](bacondecomp_output.png)

*Results with an altering the dataset*
- Alteration
  - Two changes are made, both of which caused the TWFE to become biased.
  - First, remove untreated observations from the dataset.
    - This will mean a greater weight in the ATT will come from Late v. Early
  - Second, alter the post-treatment dins outcomes to increase by 0.01 each year.
    - This will create heterogenous treatment effects over time.
- What is the aggregate DID using the new, altered data and a staggered group-time approach?
  - ATT: 0.0936
<img width="989" height="481" alt="image" src="https://github.com/user-attachments/assets/900c32b3-2f52-4445-b1e1-bbee7c0fad1a" />

- What is the DID using the new, altered data a TWFE regression?
  - 0.0667, ~29% less than the unbiased ATT.
  - Now, almost 30% of weight is placed on forbidden comparisons.
![Bacon Decomo](bacondecomp_output_2.png)

- Takeaways
  - TWFE becomes more biased when there are more “forbidden” comparisons (e.g., few or no untreated units)
  - TWFE becomes more biased when treatment effects are heterogenous over time.

## Conclusions
- Expanded Medicaid eligibility resulted in a higher rate of insured in low-income childless adults.
- The average treatment effect on states that expanded eligibility was approximately 7 percentage points.
- Future work could look at whether Medicaid eligibility had an impact on health outcomes rather than enrollment, which would be a more powerful assessment of the policy.
- Additionally, examining more covariates and more granular time series data would be an interesting extension.
