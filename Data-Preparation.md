# Data cleaning processes
## Checking for duplicates, missing values and inconsistent data formatting
There were no duplicates or inconsistent data formatting. Missing values were already labelled as 'Unknown'.

## Major changes
Income column: 
* Symbols such as '+', 'K' and '$' were removed from the Income column for convenience

Dropped columns: 
* `Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_1` 
* `Naive_Bayes_Classifier_Attrition_Flag_Card_Category_Contacts_Count_12_mon_Dependent_count_Education_Level_Months_Inactive_12_mon_2`
* `Total_Amt_Chng_Q4_Q1`
* `Contacts_Count_12_mon`
* `Total_Ct_Chng_Q4_Q1`

# Feature engineering techniques
## Class conversion
Categorical features such as:
* 'Attrition_Flag' 
* 'Gender'
* 'Education_Level' 
* 'Marital_Status'
* 'Income_Category'
* 'Card_Category'
* 'Income'  

were converted into categorical variables type.

## Label encoding
For categorical features, label encoding was used to convert textual categories into numeric values, making them suitable for machine learning algorithms. Here’s an overview of how encoding was applied:

* **`Attrition_Flag`**: The values were encoded to represent 'Existing Customer' as 1 and 'Attrited Customer' as 0. This transformation aligns with binary classification needs, where 1 represents retention and 0 signifies attrition.

* **`Card_Category`**: Categories were encoded based on tier levels, with 'Blue' as 1, 'Silver' as 2, and higher tiers encoded progressively. Low-frequency values, such as 'Other,' were excluded to maintain relevance.

* **`Gender`**: Gender was encoded with 'F' (Female) as 0 and 'M' (Male) as 1. This binary encoding is efficient for models that require numerical input.

* **`Marital_Status`**: Encoded categories included 'Divorced' and 'Single' as 0 and 'Married' as 1, to capture distinctions in marital stability, which could influence customer behavior.

* **`Income_Category`**: Symbols like '+', 'K', and '$' were removed for consistency, and then the cleaned categories were label-encoded. This encoding process helps capture income ranges numerically for models to interpret income tiers more effectively.



## Specific changes for Subgroups and Questions 
We realised that the features in the dataset were insufficient for our projects. Thus, we have added additional data with various methods from other datasets. Refer to 'Data sources and collection methods' in 'Data Understandings' for more information.

| Subgroup | Question (if any)  | Changes|
| ------------- | ------------- | ------------- |
| A | NA | Added 'Outcome' and 'Savings' from other datasets (Using K-Means clustering) |
| A | 1 | Added 'CreditScore', 'Outstanding Loans', and 'Balance',  from other datasets (Using K-Means clustering & Normal distribution) |
| A | 1 | Added 'PhoneService', 'InternetService', 'TechSupport', 'PaperlessBilling', and 'PaymentMethod',  from other datasets (Using K-Means clustering & KernelDensity distribution) |
| B | 1 | Added products 'A', 'B', 'C', 'D', 'E', 'F', 'G' and 'risk_factor' from other datasets (Using KernelDensity distribution) |
| B | 3 | Added 'CampaignChannel', 'CampaignType' by random assignment and 'AdSpend', 'ConversionRate', 'LoyaltyPoints', and 'ClickthroughRate' from other datasets (Using Normal distribution) |