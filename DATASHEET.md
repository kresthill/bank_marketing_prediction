📘 1. DATASET CARD (DATA SHEET)
Dataset Overview

- Name: Bank Marketing Dataset

- Source: UCI Machine Learning Repository

- File Used: bank-additional-full.csv

- Total Records: 41,188

- Total Features: 20 input variables + 1 target variable (y)

- Problem Type: Binary Classification

Goal: Predict whether a client will subscribe to a term deposit (y = "yes").


**Motivation and Use Case**

The dataset originates from a Portuguese banking institution, where direct marketing campaigns (phone calls) were used to promote term deposits.
The objective is to build a model that can identify which clients are most likely to subscribe, helping marketing teams optimize contact strategies and reduce operational costs.


**Data Composition**
| Feature        | Description                               | Type        | Example             |
| -------------- | ----------------------------------------- | ----------- | ------------------- |
| age            | Age of the client                         | Numeric     | 35                  |
| job            | Type of job                               | Categorical | “admin.”            |
| marital        | Marital status                            | Categorical | “married”           |
| education      | Level of education                        | Categorical | “university.degree” |
| default        | Has credit in default?                    | Categorical | “no”                |
| housing        | Has housing loan?                         | Categorical | “yes”               |
| loan           | Has personal loan?                        | Categorical | “no”                |
| contact        | Contact communication type                | Categorical | “cellular”          |
| month          | Last contact month                        | Categorical | “may”               |
| day_of_week    | Last contact day of the week              | Categorical | “mon”               |
| duration       | Last contact duration (seconds)           | Numeric     | 487                 |
| campaign       | Number of contacts during this campaign   | Numeric     | 2                   |
| pdays          | Days since last contact (999 means never) | Numeric     | 999                 |
| previous       | Number of contacts before this campaign   | Numeric     | 0                   |
| poutcome       | Outcome of previous campaign              | Categorical | “nonexistent”       |
| emp.var.rate   | Employment variation rate                 | Numeric     | 1.1                 |
| cons.price.idx | Consumer price index                      | Numeric     | 93.994              |
| cons.conf.idx  | Consumer confidence index                 | Numeric     | -36.4               |
| euribor3m      | Euribor 3 month rate                      | Numeric     | 4.857               |
| nr.employed    | Number of employees                       | Numeric     | 5191                |
| **y**          | Client subscribed a term deposit?         | Target      | “yes” / “no”        |


**Preprocessing Steps**

1. Missing values: None (dataset is clean).

2. Encoding: Label Encoding applied to all categorical variables.

3. Split: 80% training / 20% testing with stratification on y.

4. Imbalance Handling: Models evaluated on recall/F1; no resampling applied.


**Ethical Considerations**

1. Avoid bias toward demographic variables (age, job, marital status).

2. Predictions should support marketing decisions, not replace human judgment.

3. Sensitive information (personal identifiers) has been removed from dataset.


**Intended Uses**

1. Customer segmentation & targeted marketing.

2. Predictive campaign planning.

3. CRM automation for financial products.