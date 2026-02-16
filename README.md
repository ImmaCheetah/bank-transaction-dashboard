# Anti-Money Laundering (AML) & Risk Analytics Dashboard

## Project Overview
This Power BI dashboard was developed to identify high-risk financial behavior and large transactions using a mock retail banking dataset. The goal is to provide actionable insights into customer risk profiles and transactions.

## Key Features
* **Large Transaction Tracking:** A DAX-based measure identifying transactions > $40,000.
* **Risk Analysis:** A scatter plot correlating 'Sum of Amount' against 'Risk Index' to isolate outliers.
* **KYC Status Distribution:** Real-time visibility into account review statuses (Open, Closed, Under Review, UTR Filed).

## Data Dictionary
* **Risk Index:** A calculated score from 1 to 10 based on occupation and transaction values
* **KYC Status:** Level of verification done on the customer

## Dashboard Preview
*Overview of main dashboard.*
<img width="1903" height="1058" alt="image" src="https://github.com/user-attachments/assets/50912209-f995-4e75-9816-9dcff24dffb0" />

*Data showing critical risk transactions.*
<img width="1915" height="1062" alt="image" src="https://github.com/user-attachments/assets/b7a71448-d592-4c21-939b-977c24bec273" />

*Data displayed for cash intensive occupations.*
<img width="1913" height="1058" alt="image" src="https://github.com/user-attachments/assets/9f67a4b2-aa95-46d6-8042-f8df7b190fb8" />

