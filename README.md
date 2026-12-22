## Project Overview

An interactive Power BI dashboard analyzing loan distribution, borrower profiles and default trends to identify patterns in credit risk and loan portfolio exposure.

## Problem Statement/ Business Requirements

1. Loan Default & Overview
- Loan amount by purpose and age group.
- Income and default rate by employment type.
- Year-wise default rate trends.
2. Applicant & Financial Profile
- Loan distribution by credit score category.
- Loan patterns by age, marital status and education.
- Loan exposure by mortgage and dependent status.
3. Financial Risk Metrics
- Year-over-year loan amount and default changes.
- Year-to-date loan amount by borrower segment.
- Decomposition of loan amount by income bracket and employment type.


## Observations
1. Employment status 'Unemployed' borrowers have a highest default rate followed by 'part-time'. 'Full-time' borrowers.
-Total loan amount sits within very narrow range across all five categories (Home, Business, Education, Auto, other)
- The Average loan amount by age group shows less than 1% variation across life stages
- The average income by Employment type sits also very close with difference of just 0.75%
- Year-wise default rate trend fluctuate within a tight range of 1.90% to 1.96% returning to 1.95% in 2018.
2. Flat average ticket size across Credit tiers
- High portfolio concentration (for Adult) in Medium/High Credit score followed by notable total loan amount (for Adult) for Very-low credit score following them. 
- Uniform High-credit Loan sizes across age group & marital status.
- Identical loan volume across Mortgage & dependant status. 
- Even loan count distribution across Education levels
3. Cyclic YOY loan growth swings between every 1-2 years from 2014 to 2018.
- YOY default loan change swings mirroring YOY loan amount change. Notably in 2016 the default still rose even though the loan amount change was flat.
- YTD loan amount volume was driven by Medium and High credit score across all marital groups. Very low credit YTD loan amount is double the low-credit score across every marital status. 
- High Income borrowers generate 22Bn of total loan amount followed by Medium-income of 7Bn loan amount and Low-income of 4Bn loan amount. Within all 3 income categories, volume is distributed evenly across Full-time, Part-time, unemployed and self-employed.



## Insights:
1. Income stability matters more than income level.
2. Balanced dataset values across loan purpose, age group, employment income, mortgage/dependent, education. marital status suggest either synthetic dataset or data-entry issues. 
3. Borrowers in the Very-low credit score category receive nearly the same average loan size as High credit borrowers.
4. Growth years show loosened credit discipline.
5. High-income Non-salaried exposure is substantial.




## Business Recommendations
- Tighten Underwriting and pricing for non-full-time segments.
- Cross-tabulate Employment type by Loan purpose and age.
- Audit data pipelines and Age/Income definitions. 
- Cap maximum loan amounts or required co-signers for Very-Low credit applicants than offering the same ticket size as prime borrowers. 
- Add income verification and cash flow checks for high income non-full-time borrowers. 
- Audit very low credit YTD pipeline as Very low credit YTD loan amount is more than double the low-credit score across every marital status. review approval rules to ensure high-risk applicants aren't bypassing tier filters. 



## Tools & Technologies
Power BI | Power Query | DAX | Data Visualization



