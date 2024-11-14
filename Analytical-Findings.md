# Subgroup A
### Question 1
#### How can we effectively segment our customers based on their banking behaviour and preferences?
For customer segmentation, we developed a rule-based model incorporating composite scores derived from features related to **Digital Capability**, **Financial Status**, and **Loyalty**. These scores helped categorize customers based on their engagement level and financial health.

#### Feature Engineering Rules
- **Digital Capability**: This score, ranging from 0 to 6, evaluates customer engagement with digital services, such as phone service, internet type, tech support, paperless billing, and payment methods.
- **Financial Status**: Points are assigned based on income, credit score, outstanding loans, and account balance. The score ranges from 0 to 12, where higher values indicate stronger financial health.
- **Loyalty**: **Loyalty**: This score, ranging from 0 to 9, is calculated by combining features related to transaction frequency and total transaction amount, along with the number of products each customer uses. Higher Loyalty scores indicate customers who are highly engaged through frequent transactions and diverse product usage.

#### Segment Classification
Using percentiles, we classified customers based on **Loyalty** and **Financial Status** scores:

- **Low Financial status, Low Loyalty**: Focus on retention strategies for less engaged, lower-income customers.
- **High Financial status, High Loyalty**: Offer personalized premium services and loyalty rewards for engaged, financially stable customers.
- **High Financial status, Low or Moderate Loyalty**: Encourage engagement for financially capable customers who may not fully utilize the bank’s products.
- **Low or Moderate Financial status, High Loyalty**: Offer value-driven products and educational resources to loyal customers with modest finances.
- **Moderate or Low Financial status, Moderate or Low Loyalty**: Target occasional users with bundled products or financial education.

## Analysis
**Analysis of Segments**:
- **Moderate or Low Financial status, Moderate or Low Loyalty**: This segment, the largest at 83,840 customers, represents occasional users with limited financial activity and engagement. They may benefit from targeted educational campaigns or bundled product offerings to encourage increased interaction with the bank.

- **High Financial status, Low or Moderate Loyalty**: Comprising 14,244 customers, this segment includes financially stable clients who lack strong loyalty to the bank. These customers might respond well to exclusive offers, premium credit cards, or investment products to enhance their engagement.

- **Low Financial status, Low Loyalty**: With 7,576 customers, this group has limited financial means and engagement. Retention strategies should focus on trust-building and promoting accessible products, as these customers may need encouragement to establish a stronger relationship with the bank.

- **Low or Moderate Financial status, High Loyalty**: This smaller segment (3,876 customers) demonstrates high loyalty despite limited financial resources. Value-driven products like cashback rewards or budgeting tools can strengthen their loyalty and improve financial health.

- **High Financial status, High Loyalty**: As the smallest yet most valuable group (588 customers), these customers are both financially capable and highly engaged. They are ideal candidates for premium, customized services, as they are likely to be the bank’s most profitable clients.

The results suggest that the bank should prioritize maintaining engagement with high-loyalty, high-financial-status customers while creating tailored campaigns to boost loyalty among financially capable but less engaged customers. Additionally, providing support and accessible products to low-income, low-loyalty customers can foster trust and potentially grow this segment’s engagement over time.

**Conclusion**: The segmentation model has identified key customer groups, allowing for targeted marketing and product strategies that align with each segment's specific needs and preferences.


### Question 2
#### What are the key factors influencing customer engagement with our marketing campaigns?
#### Feature Importances
The most important features were found with RandomTreeClassifier.  
`Balance` is the most important feature. This is followed by, `Outstanding Loans`, `Credit Score`, `Total_Trans_Amt` and `Duration_of_Contact`.

##### Analysis
- `Balance` and `Outstanding Loans`: These 2 variables indicate that customers who have higher balances and existing loan obligations are more likely to respond positively to the campaign.  This is logical, as these individuals are more embedded in the bank’s ecosystem, suggesting they have a greater level of trust and an ongoing relationship with the institution.
- `Credit Score`: A higher credit score generally reflects financial stability, which may lead to an increased willingness to accept offers from the bank. These customers are also less risky to offer more premium campaigns to.
- `Total_Trans_Amt`: This feature indicates the total amount the customer spends through bank services. Higher transaction amounts often suggest more frequent use of the bank’s services, suggesting a deeper connection and a higher chance of the customer accepting a new product or service.
- `Duration_of_Contact`: The length of time spent on the call between the customer and the call centre agent also plays a significant role. Longer call durations may suggest that the customer is more engaged or interested, making them more receptive to the campaign.

The analysis of these top features suggests that the most effective customers to target for the campaign are those with an established relationship with the bank, including frequent transactions, loans, and a good credit score. Additionally, call centre agents play a critical role in persuading these customers. Ensuring that agents are well-trained to engage customers for longer periods and provide convincing information is key to improving campaign success.

Thus, it would be beneficial to focus marketing efforts on customers who already have a robust and ongoing relationship with the bank and equip call agents with strategies to maintain longer more engaging conversations.

<img width="992" alt="Feature Importances" src="https://github.com/user-attachments/assets/9054655e-61e8-4f1d-b119-3ff7bc51357f">  

**Figure 2.1 Table of top 5 important features for the outcome of the campaign**

#### Proposed Metrics for Tracking Campaign Effectiveness
1. Engagement Rate:  
Tracks the overall interaction with campaigns (e.g., email opens, clicks). This is a key indicator of initial interest across all customer segments.
![image](https://github.com/user-attachments/assets/2aad7a4e-96d8-4c3d-bf1a-49adbabafbcd)

2. Conversion Rate:  
Measures the percentage of customers who complete the desired action (e.g., purchase, sign-up), giving direct insight into campaign success.
3. Customer Lifetime Value (CLV):  
It helps track long-term profitability and how successful campaigns are in retaining and increasing the value of customers over time.
![image](https://github.com/user-attachments/assets/6c331667-ff23-453b-8984-07e7756f01bc)

4. Return on Marketing Investment (ROMI):  
Shows the financial impact of campaigns by comparing revenue generated to campaign costs, ensuring resources are allocated efficiently.
![image](https://github.com/user-attachments/assets/9ede7d67-2f25-4135-ac86-24c13444624f)


### Question 3
#### How do customer behaviors and preferences vary across different segments?
We used the segmentation based on **Loyalty** and **Financial Status** to analyse **Product Usage** and **Transaction Pattern**, while using the segmentation on **Digital Capability** to examine **Digital Engagement**.

## Product Usage
![](https://github.com/yionna/DSA3101-Object-Not-Found/blob/main/data/subgroupA_visuals/output1.png)

#### **Analysis**:
All customers in **Loyal Savers** and **Premier Partners** have at least 3 products. However, **Loyal Savers** is the only segment that there are more customers holding 5 products instead of 6 products, and the gap does not seem trivial. Since **Loyal Savers** has **High Loyalty** but **Low or Moderate Financial Status**, this suggests an opportunity to encourage our loyal customers to hold more products.

Also, in all three other segments, the number of customers holding 3 products are always the most and the distribution skews to the right. One possible way of promotion is to provide benefits for customers holding at least 3 products to keep them loyal to the bank.

## Transaction Pattern
![](https://github.com/yionna/DSA3101-Object-Not-Found/blob/main/data/subgroupA_visuals/output3.png)
![](https://github.com/yionna/DSA3101-Object-Not-Found/blob/main/data/subgroupA_visuals/output4.png)

#### **Analysis**:
Regarding transaction behaviour, transaction amount and frequency seem to share a common pattern across the segments, suggesting the need to **boost the two factors together**. 

## Digital Engagement
![](https://github.com/yionna/DSA3101-Object-Not-Found/blob/main/data/subgroupA_visuals/output5.png)
![](https://github.com/yionna/DSA3101-Object-Not-Found/blob/main/data/subgroupA_visuals/output6.png)

#### **Analysis**:

**Insights** gained from the graphs:

Segmentation: Most customers have **High Digital Capability**.

`PhoneService`: Most customers have access to phone service, regardless of their level of digital capability. However, it is still clear that it is more likely for one with **High Digital Capability** to have access to phone service, as compared to one with **Low Digital Capability**.

`InternetService`: More than 80% of **High Digital Capability** customers and nearly half of the customers with **Low Digital Capability** have access to internet.

`TechSupport`: The rate of using technical support is low for both segments.

`PaperlessBilling`: Even for the **High Digital Capability** segment, one third of the customers are not using paperless billing.

`Payment Method`: Most customers with **Low Digital Capability** are using mailed check for payment, while customers with **High Digital Capability** are using automatic payment methods or at least electronic check. 

**Possible improvements** on bank campaigns based on **Digital Engagement**:
1. Using phone call to promote the campaign, ensuring customers from both segments have access to the information about the campaign. 
2. However, since most customers have access to the Internet, the bank should still use the internet as the main channel of promotion which is more cost-efficient than phone calls.
3. The bank can provide some benefits to customers using automatic payment methods, preserving the loyalty of customers that are already them and increasing work efficiency by attracting more customers to use them. 


## Additional Questions
### Question 1
#### How can we implement a natural language processing system to analyze customer feedback and extract actionable insights?

### Question 2
#### What is the potential impact of implementing a dynamic customer segmentation model that updates in real-time?

### Question 3
#### How can we predict and mitigate customer churn using machine learning techniques?
- Accuracy: Approximately 86% of the predictions are correct. While this is a decent accuracy, in the case of imbalanced datasets, accuracy alone is not sufficient to measure the model’s performance, especially if the data is skewed (in our data, only ~19% of the customers churned).
- F1 Score: The F1 score is much lower, which suggests that the model may be struggling to classify the minority class ("Churn") correctly. The F1 score is the harmonic mean of precision and recall, and a low F1 score indicates that the model has poor precision or recall (or both) for the minority class, even though the accuracy may still appear high.
- AUC-ROC Score: The model has a good ability to distinguish between the two classes. This is often seen as a better metric than accuracy, especially in imbalanced datasets, because it evaluates performance across all classification thresholds (not just the default 0.5).

Given that the AUC-ROC score is higher than the accuracy and F1 score, this suggests that the model might be overpredicting the majority class (customers who did not churn; "No"). However, the model still can separate the two classes fairly well.

Other models like Linear Regression could be tried to attain better scores. However, most models might give similar scores because of the low churning rate (this is good for the bank but not for the model).

<img width="569" alt="AUC-ROC Score" src="https://github.com/user-attachments/assets/4e0accaf-fc55-4fa2-bcb3-2aa5a6a7c819">  
**Figure 6.1: AUC**

<img width="886" alt="Churn Rate Distribution" src="https://github.com/user-attachments/assets/931fa2f0-23ef-4523-bbd9-e5f269ae1078">  

**Figure 6.2: Distribution of Likelihood of Customer Churn**

The plot shows the distribution of the likelihood that a customer churns. The green bars signify low likelihoods (<=0.5) and the red bars signify high likelihoods (>0.5).  
This distribution is to be expected since most of the customers did not churn.

To better understand the behaviour of churned versus non-churned customers, we analyzed two key metrics: Financial Status and Loyalty. We defined the following criteria to flag high-risk customers: 
* Churn Status: Customers who are already flagged as churned (Churn = 1).
* Financial Stability: Customers with a Financial_Status below 4.0.
* Loyalty: Customers with a Loyalty score below 3.

We came up with these thresholds by selecting the 25th percentile of each criterion. The rationale behind selecting the 25th percentile is that we think it is better to overflag than to underflag. If we overflag, we would just be applying retention strategies on customers who are not intending to churn. However, if we underflag, we are missing out on customers that will churn. This is worse off for the bank. 

Using these criteria, we assigned customers an alert status: 
* High risk of churn - follow-up needed: For customers meeting any of the above criteria.
* Low risk: For customers who don’t meet any of these risk criteria.

![image](https://github.com/user-attachments/assets/a35f7806-6e4f-44b9-9a4b-9df3788177f8)

** Figure 6.3: Number of high and low risk customers from training data**

To address high-risk customers effectively, we recommend the following tailored retention strategies:
* Personalized Communication Targeted Messaging
* Incentives and Rewards Loyalty Programs
* Enhanced Customer Support Dedicated Account Management

By implementing this early warning system and the associated retention strategies, we can proactively identify and engage high-risk customers, reducing churn and enhancing customer satisfaction.

# Subgroup B
### Question 1
#### How can we accurately predict individual customer preferences and needs?
Predicting customer preferences and needs is vital for the bank as the bank offers many products and clients would be overwhelmed and likely become disengaged if we were to promote all of them, particularly if our clients are not interested in those products. We can thus use client data to identify the key features that affect a client’s decision to purchase products and utilise those features to build a recommendation system using XGBoost.

#####Product
It is important to have a variety of products so that the bank will be able to meet most of their clients’ needs, increasing convenience for the client and fostering loyalty to the bank, while also creating more streams of revenue. In this problem, we focus on the 7 product types below, which are labelled `A` to `G` for convenience where:

`A`: credit cards\
`B`: savings accounts\
`C`: investments\
`D`: personal insurance\
`E`: commercial insurance\
`F`: personal loans\
`G`: commercial loans

#####Identifying the overall key factors
Some factors are more important in determining whether clients choose to purchase products and services, and not all factors are equally important for all products. After observation of the pairwise correlation matrix and utilising automated feature selection methods like SelectKBest, 6 features were identified as most important to all the products, namely: `Total_Trans_Count`, `Total_Trans_Amt`, `Dependent_count`, `Gender`, `F` (product), `Marital_Status` and `A`. As each product have their own key features, the top 6 product-specific key features were identified for each product in each cluster, and the highest recurring features out of the set of all product-specific key features were identified as the overall key features.

##### Clustering for modelling
Utilising insights derived from Subgroup A's analysis, users are segmented into clusters base on income: low, medium and high as shown below. The 5 segments are split as shown below. We have chosen to create clusters based on income as it affects clients’ willingness and ability to purchase products the most.
- `high_income`: Segments: 4 (Affluent Observers) and 5 (Premier Partners),
- `medium_income`: Segments: 2 (Casual Browsers) 
-`low_income`: Segments: 1 (Minimal Engagers) and 3 (Loyal Savers)

#####The XGBoost recommendation system
A recommendation system using XGBoost is then used to train a model for each product in each cluster, resulting in 21 models, one model per product in each cluster. Thus, each product in each cluster has its own model, trained on its own key features as identified earlier

XGBoost was chosen for a few main reasons: firstly, its strong predictive capabilities; secondly, its relative interpretability and third, for scalability. The model outputs a probability score that indicates the willingness of clients’ to purchase the product, where 1 would mean greater willingness. 

#####Performance metrics
The threshold value was set to 0.65. Thus, any probability greater than 0.5 would be considered 1 while equal or below are labelled 0.

The main metrics evaluated were: accuracy, F1 score and AUC-ROC.Confusion matrixes were also generated.
| ------------- | ------------- | ------------- | ------------- | --------- ------------- |---- | ------------- | ------------- |
| Metric | A  | B | C | D  | E | F | G |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Accuracy | 0.62 | 0.52 | 0.74 | 0.79 | 0.55 | 0.66 | 0.73 |
| F1 score | 0.75  | 0.38 | 0.85 | 0.88 | 0.20 | 0.78 | 0.84 |
| ROC AUC | 0.54 | 0.51 | 0.50 | 0.50  | 0.52 | 0.55 | 0.50 |

Since metric values can vary wildly at different thresholds, graphs of metric against thresholds were also created.

![graph(1)](https://github.com/user-attachments/assets/0f72d6b1-7bd3-43dc-b353-181ad734542f)
![graph(2)](https://github.com/user-attachments/assets/5b3040b1-a0c9-48f2-ab9f-876c290e4879)
![graph(3)](https://github.com/user-attachments/assets/1dbbf459-8554-469b-910e-12e682d2c659)


### Question 2
#### What strategies can we implement to optimize our marketing campaigns in real-time?

### 1. **Question Interpretation**

**What is the purpose of this System**
We have tried various approach to deal with this answer. Initially, we thought that we should simply dynamically adjust our offer to the customer based on the `outcome` from the `campaign_data`. However, we realize that this is no difference between building a recommendation engine. Then, what shall we do?
1. First, we tried building a rule-based strategy. With an event trigger system, we direct customer to various product based on their incoming transaction and app_interaction_data. However, due to the lack of app_interaction_data, we were unable to simulate our system and determine its influence on campaign_effectiveness
2. As I started on building machine learning pipeline using diagram, I realized that most of the campaign offer adjustment action in my original multi-arm bandit model was too intuitive (people would definitely be attracted by a cashback with lower spending threshold, etc.) The main part of our system is still similar to recommendation engine (Event Trigger System)
3. Then, How are we able to connect other system with building a dynamically campaign strategy?
- We realized that segmentation system has already done the work for us in personalization
- Recommendation System has already helped us identified recommended product based on customer's segmentation
- To dynamically adjust the campaign strategy, we notice the keyword **campaign effectiveness**
- We realize that the ultimate purpose is to let customers to be able to converted by our campaign. 
- Therefore, we built an entire new rule

**Campaign Pipeline**
- We separate our campaign into three types: retention, consideration, conversion. Customers who are alerted by Early Warning System is then offering with the **retention campaign** - CashBack. Customers who are not alerted - are input into the recommendation system to find out what kind of products they have. For customer who are offering with basic product: `credit_card`, `saving_accounts`, we consider we provide them **consideration campaign**. For customer who are offering products other than basic products, we consider this as **conversion campaign**.
- Ideally, the campaign system would then update campaign dataset, which records the campaign a customer is currently involved in.
- **We will try to incorporate our AIMarketing System into our entire campaign system in the future**

**Where is the dynamic Campaign**
- With a campaign dataset recording campaign of customer, and a campaign_log dataset record the campaign parameters, we realize that we can increase our campaign effectiveness by using real-time evaluated metric: **engagement score**
- By using a multi-arm bandit model adjusting the timing, frequency, and channel, we realize a dynamic campaign strategy
**Where is the dynamic part**
- Our Campaign Strategy assumed that every day, EWS(`Early Warning System`) would run through entire customer demographic dataset, to see if anyone is alerted, this allow real-time **retention campaign**
- We also assumed that every week, `Segmentation System` would update the demographic dataset regarding its segmentation, so that we allow real-time **campaign** occur
- **the most important part is that we allow our optimizer dynamically adjust the timing, frequency, and channel based on the real-time evaluation metric**

### 2. **Model Implementation**
- we tried engagement score to be a weighted sum of conversion rate and click through rate
- the model tries to incorporate customer feature using dot product to allow model adjust based on customer feature
- below is the performance of static strategy (default setting: send campaign once a week at 6pm
![image](https://github.com/user-attachments/assets/b38bd542-f668-4148-8d19-569a04e99e7a)
#### **Performance Evaluation**
- It is unsurprised that our personalized dynamic model does not beat the baseline(static strategy), this is because we only generate a small size of dataset, and the dynamic model needs time to make more adjustment
- But there does exists significant change in conversion rate for some segment
### 3. **Model Improvement**
- To improve our model, we take into the consideration of engagement score
#### **Engagement Score**：

   $\text{Engagement Score} = \alpha \cdot (\beta \cdot \text{Conversion Rate} + (1 - \beta) \cdot \text{CTR}) + (1 - \alpha) \cdot \text{RFM Score}$
##### 1. **Recency (R)**
- **Definition**: Measures how recently a customer has interacted with your brand.
- **Calculation**:
$\text{Recency Score} = 1 - \frac{\text{Days Since Last Transaction}}{\text{Max Days Since Transaction}}$
The closer to 1, the more recent the interaction.

##### 2. **Frequency (F)**
- **Definition**: Measures the number of interactions a customer has made in the last month.
- **Calculation**:
  $\text{Frequency Score} = \frac{\text{Number of Transactions in Last Month}}{\text{Max Transactions in Last Month}}$
  The more frequent a customer transacts, the higher the frequency score.

##### 3. **Monetary (M)**
- **Definition**: Measures the total amount spent by a customer, adjusted by their financial status.
- **Calculation**:
  $\text{Monetary Score} = \frac{\text{Total Spending}}{\text{Max Total Spending}} \times \text{Financial Status Score}$
  Where **Financial Status Score** is a customer’s financial health score.

##### 4. **Final RFM Score**
- **Formula**:
  $\text{RFM Score} = 0.3 \times \text{Recency Score} + 0.3 \times \text{Frequency Score} + 0.4 \times \text{Monetary Score}$

 
#### The ultimate Optimizer compared with previous one
![image](https://github.com/user-attachments/assets/3f245b20-e9ba-43d5-9390-ff036b519e91)
**Model Evaluation**
We succeed in improve our model. This is because that Adjusted Model has advantage in taking consideration of historical and recency data, allowing model to more comprehensively capture the customers' preference.
### 4. **Add-on Feature**
- while adjusting parameters such as offering size discount are currently infeasible based on our technical complexity, we actually can adjust the CashBack Parameters to find a balance point between ROI and conversion rate
![image](https://github.com/user-attachments/assets/3d43e848-f91c-4878-80ea-e4bd0c0b9b33)
![image](https://github.com/user-attachments/assets/94449659-8546-40d0-aa15-c316a063ba06)
**We achieved in attaininng higher ROI**

### 5. **Business_insights**
This AI-driven marketing strategy enhances business performance by offering personalized marketing content that significantly boosts customer engagement and loyalty compared to generic approaches. The system’s real-time dynamic adjustments to campaign timing, frequency, and channels enable swift responses to customer behavior, making marketing strategies more effective. The **Engagement Score**, which combines conversion rate, click-through rate, and RFM data, ensures precise customer targeting. Additionally, the Early Warning System proactively reduces customer churn by initiating targeted retention campaigns, while adaptive adjustments to campaign parameters help maximize ROI and optimize resource allocation.

The strategy’s multi-channel flexibility ensures that messages are delivered through the best channels at the right times, increasing the likelihood of conversion. Automation minimizes manual intervention, allowing marketing teams to focus on strategic efforts rather than routine management. With continuous learning from real-time and historical data, the system adapts to evolving market conditions and customer preferences, keeping campaigns effective and the business competitive. Overall, this comprehensive approach maximizes customer lifetime value and optimizes resource use for better business outcomes.


### Question 3
#### How can we measure and maximize the ROI of our personalized marketing efforts?

## Additional Questions
### Qustion 2
#### What is the potential impact of implementing an AI-driven content generation system for personalized marketing messages?
## Key Features
- **Personalized Message Generation**: Uses GPT-2 to generate marketing messages tailored to customer demographics such as age, gender, education level, and income category.
- **Language Style Flexibility**: Generates messages in different tones and styles, including Formal, Friendly, Humorous, Urgency, Inspirational, Technical, Emotional, Direct, Luxury, and Educational.
- **Sentiment Analysis**: Evaluates generated messages using the VADER SentimentIntensityAnalyzer to ensure positive and engaging content.
- **Readability Assessment**: Measures the readability of messages using `textstat` to ensure they are accessible and easy to understand.
- **Best Style Selection**: Compares different styles of messages for each customer and selects the one with the highest sentiment score and readability.
- **Customer Preferences Tracking**: Updates a campaign database with the best-performing messages and the preferred language style for each customer.
- **Visualization**: Includes the ability to generate charts that display customer preferences for different language styles.

## How It Works
1. **Data Input**: The system takes demographic data and a campaign database as input.
2. **Message Creation**: It generates multiple marketing messages for each customer, each in a different style.
3. **Evaluation**: Each message is analyzed for sentiment and readability, and the best message is selected based on these criteria.
4. **Database Update**: The system updates the campaign database with the best-performing message and the customer's preferred style.

## Loophole
1. This current prototype takes too long to run
2. **Distraction in Simulation**: Since it's hard to run the simulation, we simply generate a simulated pattern that will show how banks can have an analysis of customer's perference in marketing message
![image](https://github.com/user-attachments/assets/d1c59b33-fd37-4f70-8e2c-5644e2f31cd9)
This is an example showcasing how bank would be able to analyze customer's perference.

### Question 3
#### How can we use reinforcement learning to optimize the timing and frequency of marketing communications?