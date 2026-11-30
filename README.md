# Customer Segmentation & Churn Pattern Analytics in European Banking

## 1. Project Overview

This project focuses on analysing customer data from a European bank to understand customer behaviour, identify churn patterns, and explore the factors associated with customer attrition.

Using exploratory data analysis and visualisation, the project examines how customer demographics, account activity, geographical location, account balance, and product usage relate to customer churn.

The objective is to turn raw customer data into meaningful business insights that can help a bank improve customer retention.

## 2. Business Objective

The main objectives of this project are to:

- Analyse customer demographics and banking behaviour.
- Calculate the overall customer churn rate.
- Identify customer segments with higher churn rates.
- Explore patterns across geography, age, gender, account balance, and product usage.
- Provide data-driven recommendations to support customer retention strategies.

## 3. Dataset Overview

The dataset contains **10,000 customer records and 14 columns**.

Some of the key attributes include:

| Column | Description |
|---|---|
| CreditScore | Customer's credit score |
| Geography | Customer's country |
| Gender | Customer's gender |
| Age | Customer's age |
| Tenure | Number of years with the bank |
| Balance | Customer's account balance |
| NumOfProducts | Number of bank products used |
| IsActiveMember | Indicates whether the customer is active |
| EstimatedSalary | Customer's estimated salary |
| Exited | Indicates whether the customer left the bank |

The `Exited` column is used to identify customer churn.

## 4. Tools & Technologies

- **Python** – Data analysis
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Power BI** – Dashboard development
- **Jupyter Notebook / Google Colab** – Analysis environment

## 5. Analysis Workflow

The project follows these steps:

1. **Data Understanding:** Examined the dataset structure, dimensions, columns, and data types.
2. **Data Exploration:** Explored customer demographics, geographical distribution, account balances, and product usage.
3. **Churn Analysis:** Calculated the overall churn rate and compared churn across different customer segments.
4. **Visualisation:** Used charts and graphs to identify patterns and make comparisons.
5. **Customer Segmentation:** Examined customer groups based on age, geography, activity, balance, and product usage.
6. **Business Insights:** Interpreted the findings and developed recommendations for improving customer retention.

## 6. Key Findings

The analysis revealed several notable churn patterns:

- **Overall Churn:** Approximately 20.37% of customers in the dataset had exited the bank.
- **Geographical Pattern:** Germany recorded a churn rate of approximately 32.44%.
- **Age Group:** Customers aged 46–60 showed a churn rate of approximately 51.12%.
- **Customer Activity:** Inactive customers recorded a churn rate of approximately 26.85%.
- **Account Balance:** The analysis-defined low-balance segment showed a churn rate of approximately 34.67%.
- **Product Usage:** Customers using three products had a churn rate of approximately 82.71%, while the four-product segment showed 100% churn.
- **Gender:** Female customers recorded a churn rate of approximately 25.07%.
- **High-Value Segment:** The HighValue customer segment showed a churn rate of approximately 23.68%.

*Note: Segment-level percentages should be interpreted alongside the number of customers in each segment, particularly for smaller groups.*

## 7. Business Insights & Recommendations

Based on the analysis, the following recommendations could help the bank improve customer retention:

- **Focus on Germany:** Investigate the reasons behind the comparatively high churn rate and develop targeted retention strategies.
- **Strengthen Engagement:** Introduce personalised engagement initiatives for inactive customers.
- **Understand Older Customers:** Review the banking experience and service expectations of customers aged 46–60.
- **Monitor Product Usage:** Investigate why customers using three or four products show high churn rates.
- **Improve Customer Experience:** Use customer feedback and behavioural patterns to identify potential dissatisfaction.
- **Personalise Retention Strategies:** Develop targeted offers and support based on customer segments rather than using a one-size-fits-all approach.

## 8. Project Deliverables

- Exploratory Data Analysis (EDA) notebook
- Customer churn analysis and visualisations
- Power BI dashboard
- Business insights and recommendations

## 9. Conclusion

This project demonstrates how exploratory data analysis can help identify customer churn patterns and uncover meaningful relationships within banking data.

The findings highlight customer segments that may require further investigation and targeted retention efforts.

By combining Python-based analysis with Power BI visualisation, this project demonstrates the use of data analytics to support business understanding and data-driven decision-making.

Dash-Board Overview-"Power BI dashboard showing customer churn patterns."

![Customer Churn Dashboard](Churn_Dashboard_Overview.png)

---

**Project Category:** Data Analytics | Customer Segmentation | Churn Analysis

**Author:** Arooba Khan
