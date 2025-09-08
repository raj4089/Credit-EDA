# Exploratory Data Analysis


Exploratory Data Analysis of Credit Risk
This project presents an in-depth Exploratory Data Analysis (EDA) of a credit risk dataset. The primary objective is to uncover hidden patterns, identify key risk indicators, and understand the factors that correlate with loan defaults. The analysis provides actionable insights for developing a strategic credit risk mitigation protocol.

📊 Dataset at a Glance
The analysis was performed on a dataset containing 

45,000 loan records with 14 key features. The overall 




default rate across the dataset is 22.22%.


Key Demographics & Averages

Average Age: 27.8 years 


Average Income: $80,319 


Average Loan Amount: $9,583 


Average Interest Rate: 11.01% 

The features cover a range of attributes including personal demographics (age, education), financial metrics (income, loan amount, interest rate), and credit history (credit score, previous defaults).

📈 Key Findings & Analysis
Correlation with Default Risk
The analysis revealed several factors that are strongly correlated with the probability of a loan default.

High-Risk Indicators (Positive Correlation)

Loan Percent Income: This is a critical risk factor. A higher ratio of loan amount to personal income has a strong positive correlation (+0.42) with default risk.



Interest Rate: Higher interest rates are positively correlated (+0.38) with an increased likelihood of default.


Loan Amount: Larger loan amounts show a positive correlation (+0.29) with default probability.

Protective Factor (Negative Correlation)

Person Income: Higher personal income is negatively correlated with default risk, acting as a protective factor.

Analysis of Categorical Features
Categorical data provided clear distinctions between high-risk and low-risk groups.


Previous Defaults: This is the strongest single predictor of future defaults. Applicants with a history of defaults have an 


88% default rate in this dataset.


Home Ownership: Renters are at a significantly higher risk (35% default rate) compared to homeowners (18% default rate).





Loan Intent: Loans taken for Debt Consolidation show a high default rate of 42%.


Identified Risk Profiles

High-Risk Profile: A combination of being a renter and seeking a loan for debt consolidation was identified as a high-risk profile.


Low-Risk Profile: A combination of being a homeowner and seeking a loan for education was identified as a low-risk profile.

📋 Strategic Recommendations for Risk Mitigation
Based on the findings, the following action plan is recommended to mitigate credit risk:


Implement Strict Income Verification: Stricter income verification protocols should be enforced when the loan-to-income ratio exceeds critical thresholds. Setting maximum debt-to-income ratios is advised.



Enhance High-Risk Screening: Applications with high interest rates and large loan amounts should undergo enhanced screening and require additional risk mitigation measures.


Prioritize Previous Default History: Loan applications from individuals with previous defaults on file should be prioritized for denial. If approved, they should require significant collateral.



Target Monitoring: Focus monitoring efforts on applications from renters, those with high interest rates, and applicants with a credit score below 600
