# Data cleaning processes
## Checking for duplicates, missing values and inconsistent data formatting
There were no duplicates or inconsistent data formatting. Missing values were already labelled as 'Unknown'.

## Major changes
Income column: 
* Symbols such as '+', 'K' and '$' were removed from the Income column for convenience

Dropped columns: 
* 'Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_1' and
* 'Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_2' 
were dropped

## Specific changes for Subgroups and Questions
| Subgroup | Question (if any)  | Changes|
| ------------- | ------------- | ------------- |
| Subgroup A | NA | Added 'Outcome' and 'Savings' from other datasets (refer to 'Data Understandings') due to insufficient features |
|  |  |  |