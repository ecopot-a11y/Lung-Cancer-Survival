Executive Summary

This study examines 2,000 records in the Kaggle Lung Cancer Risk Factors and Survival Dataset, spanning diagnosis years 2015–2026. Its purpose is to identify descriptive associations between recorded survival and clinical, demographic, behavioral, and treatment variables, not to establish clinical causation. Overall, 37.8% of records are marked as surviving and average recorded survival duration is 31.8 months. Cancer stage is the clearest unadjusted separator: recorded survival falls from 69.8% in Stage I to 5.5% in Stage IV. An engineered severity grouping yields 48.8 versus 13.0 average survival months. The results support prioritizing stage-aware descriptive reporting and data-quality checks; they do not support treatment-effect claims or individual patient predictions.

Background and Problem

Lung cancer survival varies with disease characteristics, patient characteristics, and care pathways. This project asks which available attributes show the largest differences in recorded survival outcomes. A practical decision context is designing a responsible monitoring dashboard for analysts and healthcare leaders: where should analysts investigate variation, and which comparisons require clinical review? The project follows the approved proposal and uses Microsoft Power BI as the primary visualization platform.  Research questions:
1. How does survival differ by cancer stage and metastasis?
2. How do recorded survival patterns vary by smoking exposure, treatment, and age?
3. Can an interpretable engineered severity grouping summarize important differences?
The emphasis is on transparent exploratory comparison rather than prediction or clinical recommendation.
Source: Laxmikanta Roy, Lung Cancer Risk Factors and Survival Dataset, Kaggle.
https://www.kaggle.com/datasets/laxmikantaroy/lung-cancer-risk-factors-and-survival-dataset 
The supplied CSV contains 2,000 rows and 46 columns. Records contain patient identifiers, diagnosis year/date, demographics, exposures, clinical features, treatment, Survival_Months, and a categorical Survived outcome.  It is important to keep in mind that the project materials do not establish that these are audited clinical records or a representative probability sample. They may be simulated or curated. All reported values describe this supplied dataset, not estimated global patient survival rates.

Data Preparation

Using the supplied CSV, I checked structure, missing cells, duplicate full rows, and unique Patient_ID values. There are 0 missing cells, 0 exact duplicate rows, and 2,000 distinct patient IDs. These checks do not independently validate clinical coding, follow-up duration, or record provenance. Categorical values were kept as labels and numeric variables were analyzed using their provided units.
A binary Survived_Flag was defined as 1 when Survived = "Yes" and 0 otherwise.
A descriptive Disease Severity Group was defined as Advanced/Metastatic when Metastasis = "Yes" or Cancer_Stage is Stage III/IV, and Earlier Stage/Non-metastatic otherwise. This is an analytical grouping, not a clinical staging guideline.
Age Band was grouped into under 50, 50–59, 60–69, and 70+. Smoking Exposure Group uses 0, 1–19, and 20+ pack-years.

Descriptive and Statistical Approach

Categorical group sizes and unadjusted proportions are shown as number of records marked "Yes" divided by number of records with a known outcome in each group.
Mean survival duration is the arithmetic average of Survival_Months.

Interpretation, Recommendations and Limitations

The analysis reinforces the importance of examining several dimensions of lung cancer outcomes rather than focusing exclusively on cancer stage. Smoking exposure shows a decreasing pattern in recorded survival as cumulative exposure increases, while treatment categories exhibit substantial differences in survival proportions. Age, by comparison, shows relatively small differences across the selected groups.
Taken together with the earlier findings on cancer stage and metastasis, the results suggest that disease characteristics and selected behavioral and treatment-related variables are important areas for further investigation.
The analysis remains descriptive and exploratory. The source data have not been established as representative clinical observations, and the statistical tests do not account for confounding variables or uncertainty about survival follow-up. Therefore, these findings are best used to demonstrate quantitative analysis and identify questions for future research, rather than to make clinical decisions.

Conclusion

The dataset does support a clear descriptive story: recorded survival in figure 2 is substantially higher in earlier-stage/non-metastatic records than in advanced-stage/metastatic records.
