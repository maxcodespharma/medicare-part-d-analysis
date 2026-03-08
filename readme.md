# Medicare Part D 2023 Data Analysis with PANDAS

## Overview
This is a data analysis project designed to help me improve my mastery over PANDAS techniques through analyzing the Medicare Part D data-set for 2023. The data set was narrowed from all of the CMS Medicare Part D information across the U.S. to only include California. The goal of this project was to apply the PANDAS skillset I learned through self-taught LLM supplemented learning to an actual real-world dataset in order to learn more about the innerworkings of Medicare by analyzing trends and organizing the data. 

## Dataset
- Source: https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers/medicare-part-d-prescribers-by-provider-and-drug
Note: this dataset was filtered using the cms.gov website filters to only include 'CA' as the state, then this was confirmed prior to proceeding with the analysis. 

- Size: 2,457,348 rows
Columns: 22
- Coverage: There are too many columns to list each one individually and they have varying levels of relevance. For my analysis purposes, I focused on using prescriber name, NPI, specialty type, prescriber city, brand vs generic drug names, total drug cost, and total claims. These were the most important categories to specify providers and drugs while also analyzing by cost, claims, and specialty. 


## Questions Answered
Q1: Prescriber analysis - understand prescriber behavior
How many unique prescribers in CA? What specialties are the most common? Who are the highest-volume prescribers?

Q2: Drug utilization - understand what drugs are most prescribed
Top 10 drugs by claims, top 10 drugs by cost, generic vs brand name usage

Q3: Cost analysis - understand spending patterns
Total medicare spending in CA, avg cost/claim, which drugs have highest-cost/claim, cost distribution

Q4: Specialty patterns - How do different doctor types prescribe
Claims by specialty, cost by specialty, average claims per prescriber by specialty

Q5: Geographic patterns - where is prescribing concentrated?
Top cities/claim, top cities/cost, are there hotspots?

Q6: Prescriber behavior - understand individual prescriber patterns
Find high-vol prescribers, their specialty distribution, and what drugs they rx the most

Q7: Drug-Prescriber relationships - what specialty prescribes which drugs
For top 5 drugs, which specialty prescribes them the most?
Do certain specialties cluster around certain drug classes?

## Key Findings
Finding #1: 
The unique prescriber analysis showed that the most common types of specialties in CA were internal medicine, family practice, NP, PA, and cardiology, yet the #1 prescriber in CA by total prescriptions sent was actually an emergency medicine specialist, Dr. Azad. This was highly irregular because emergency medicine is not even among the top 10 most common specialties in CA. In the Q6 data analysis, I discovered the reason for the outlier.  Upon investigating the top 5 drugs per top 5 high-volume prescribers, the trend was revealed. Dr. Azad runs a vaccination clinic with extremely high volume because each of his top 5 medications are various types of vaccinations - Varicella-Zoster, Diphth, Pertuss, etc. Notably, Dr. Ray (Internal Medicine, #2 by total claims) shares an identical top 5 drug list to Dr. Azad, consisting entirely of the same vaccinations.


Finding #2
The Q3 cost analysis of spending patterns revealed several interesting data points that can be used to better understand Medicare spending in CA. 

28.2% of ALL Medicare funds (~$20.9 BILLION) was spent on the Top 10 most expensive drugs. 
Looking at the list of these drugs, we find GLP-1s, Eliquis, Jardiance are All Brand Name drugs.
But why are these the outliers? What separates these from the others? There are many other brand name drugs that have much lower total costs yet have more claims filled. Upon further research, these top 10 most expensive 'brand name' drugs were all actually patented drugs, so they essentially have a monopoly over the drug production (higher prices) resulting in 1/4 of all Medicare spending. I would be willing to be that performing a similar analysis on other years of Medicare data or across different states would reveal similar findings. 

Finding #3:
The top drugs and costs comparing generic drugs to brand name drugs in Q2 revealed that while the overall volume of claims made for generic drugs is significantly higher (76%) compared to brand drugs (24%), the overall cost of brand drugs is much more expensive on average per claim. 

Finding #4:
In the geographic patterns analysis section, the cities with the most claims were large metropolitan areas, but the top cities/cost were slightly different. While LA, SD, and SF still dominated the majority of the metrics, smaller population sized cities like Stanford appeared in the city/cost analysis, indicating that less populated locations with highly acclaimed academia or research can result in expensive costs due to treating outlier cases through experimental treatments and highly specialized drug treatments.

Finding #5: 
This specialty patterns analysis in Q4 showcased some notable distinctions between 'most claims per specialty' and 'total cost per speciality'. A higher amount of claims =/= a higher cost necessarily. Notable standouts in terms of cost would be specialties like oncology or infectious disease, where they are nowhere near the top 20 of the 'most claims', but still require significant cost to pay for complex interventional treatments.

## Technical Skills Demonstrated
- Loading and filtering large real-world CSV datasets with pandas (2.5M rows)
- DataFrame inspection and data quality assessment (missing value analysis)
- Groupby aggregation with .sum(), .mean(), and .agg()
- Multi-column groupby for complex aggregations
- Boolean indexing and conditional filtering
- Creating derived columns (e.g. is_generic flag)
- Multi-level sorting with sort_values()
- Using .isin() for list-based filtering
- Groupby slicing with .groupby().head() to extract top-N per group
- Data cleaning and column renaming

## Methodology Notes
- is_generic assumption: For this data set, I assumed that CMS properly labeled each brand name and generic drug. The assumption here is that if the brand name is Lipitor, I am trusting that the CMS has properly labeled the generic drug to be Atorvastatin. This is extrapolated across all brand name drugs. Therefore, 1 brand name drug = 1 generic drug, and assumes correct labeling.
- This data set is only representing the Medicare Part D data from CA in 2023 that was posted on the official CMS.gov website. Certain values have been redacted from this information to protect patient privacy, such as cases where the drugs claimed are extremely uncommon and could lead to HIPAA violations.
- The analysis primarily used grains -> one row = one prescriber x one drug. The same prescriber can appear multiple times: once per each drug they prescriber. NPIs and other means can be used to differentiate between prescribers with the same name.

## About
I'm Max, an incoming PharmD student (South College, 2026). This was an LLM guided project that I built for the purpose of improving/familiarizing myself with PANDAS through real-world data analysis with the goal of utilizing my self-taught programming skillset to investigate actual pharmaceutical data sets to analyze Medicare trends in 2023. 

