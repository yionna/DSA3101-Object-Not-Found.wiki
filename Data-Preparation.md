# Data cleaning processes
## Checking for duplicates, missing values and inconsistent data formatting
There were no duplicates or inconsistent data formatting. Missing values were already labelled as 'Unknown'.

## Major changes
Income column: 
* Symbols such as '+', 'K' and '$' were removed from the Income column for convenience

Dropped columns: 
* `Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_1` and
* `Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_2`

## Specific changes for Subgroups and Questions (refer to 'Data Understandings' for more information)
| Subgroup | Question (if any)  | Changes|
| ------------- | ------------- | ------------- |
| A | NA | Added 'Outcome' and 'Savings' from other datasets |
| B | 1 | Added products 'A', 'B', 'C', 'D', 'E', 'F', 'G' and 'risk_factor' from other datasets  |
|  |  |  |


# Feature engineering techniques
Categorical features such as:
* 'Attrition_Flag' 
* 'Gender'
* 'Education_Level' 
* 'Marital_Status'
* 'Income_Category'
* 'Card_Category'
* 'Income'  

were converted into categorical variables type.

We realised that the features in the dataset were insufficient for our projects.
Hence, using K-Means clustering we added variables like ‘Outcome’ and ‘Savings’ from multiple other datasets mentioned in Data Understandings → Data sources and collection methods.