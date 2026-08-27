# 💳 Credit Card Financial Dashboard

### End-to-End Data Analytics Project using SQL & Power BI

![SQL](https://img.shields.io/badge/SQL-PostgreSQL-blue) ![PowerBI](https://img.shields.io/badge/PowerBI-Dashboard-yellow) ![Status](https://img.shields.io/badge/Status-Completed-success)

## 🎯 About the Project

To develop a comprehensive **credit card weekly dashboard** that provides real-time insights into key performance metrics and trends, enabling stakeholders to monitor and analyze credit card operations effectively. 💼

This project simulates the role of a **Data Analyst**, working with transaction and customer data to uncover revenue drivers, usage patterns, and customer segments that need attention.

## 📊 Dashboard Preview

### 💳 Credit Card Transaction Report
![Transaction Report]<img width="1760" height="992" alt="Screenshot 2026-08-27 130444" src="https://github.com/user-attachments/assets/3d4dc522-598d-4197-985f-7a4e73757216" />


### 👥 Credit Card Customer Report
![Customer Report]<img width="1770" height="995" alt="Screenshot 2026-08-27 130508" src="https://github.com/user-attachments/assets/36a87d51-5cc2-4adb-aa08-224f70c952b3" />


## 🛠️ Tech Stack

- 🗄️ **SQL** — PostgreSQL (Database design & data import)
- 📊 **Power BI** — Data Modeling, DAX, Power Query
- 🎨 **Visualization** — Interactive dashboards, cards, charts, slicers
- 📝 **Reporting** — Executive-level business insights

## 🗂️ Database Schema

**Database:** `ccdb`

| Table | Key Columns |
|---|---|
| 👤 `cust_detail` | Client_Num, Customer_Age, Gender, Education_Level, Marital_Status, State_cd, Income, Cust_Satisfaction_Score |
| 💳 `cc_detail` | Client_Num, Card_Category, Annual_Fees, Credit_Limit, Total_Trans_Amt, Total_Trans_Ct, Avg_Utilization_Ratio, Use_Chip, Exp_Type, Interest_Earned |

🔗 Tables joined on `Client_Num`

## 🚀 Project Roadmap

- 🔌 **Connect** PostgreSQL database — SQL & CSV import (`COPY` command)
- 🧹 **Data Cleaning** — data types, date formats, missing values
- 🔗 **Data Modeling** — building relationships between `cc_detail` & `cust_detail`
- ⚙️ **Feature Engineering** — Age Group, Salary Group, calculated columns (DAX)
- 🔍 **Data Analysis** — aggregations, KPIs, trend analysis
- 🎨 **Data Visualization** — Power BI dashboards (cards, bar & line charts, slicers)
- 📝 **Insights on PPT** — key insights, next steps, impact to show in resume

## 📐 Key Metrics Calculated

- 💰 Revenue = `SUM(Total_Trans_Amt)`
- 📈 Total Interest = `SUM(Interest_Earned)`
- 🔢 Transaction Count = `SUM(Total_Trans_Ct)`
- 📊 Avg Utilization Ratio = `AVG(Avg_Utilization_Ratio)`
- 🏷️ Revenue by Card Category (Blue/Silver/Gold/Platinum)
- 🛍️ Revenue by Expenditure Type
- 🎯 Customer Acquisition Cost by Card Category
- 👥 Age Group & Salary Group segmentation
- ⭐ Avg Satisfaction Score

## 💡 Key Insights

- 📊 **Revenue:** 57M | **Total Interest:** 7.98M | **Transactions:** 46M / 667K count
- 🔵 **Blue card category** drives ~83% of revenue (47.19M of 56.5M total)
- 💳 **Swipe transactions** lead revenue (36M) vs Chip (17M) & Online (4M)
- 🎓 **Graduates** contribute the highest revenue by education level (23M)
- 👔 **Businessman** segment leads by job type (18M revenue)
- 📅 **Q4** recorded the highest revenue (14.5M) & transaction count (173.2K)
- 💵 **Total Income:** 588M | **Avg Satisfaction Score:** 3.19
- 💍 **Married customers** contribute more revenue (29M) than Single (24M)

## ✅ Action Items

- 🔎 Investigate why **Online transactions** generate the lowest revenue — improve digital engagement
- 🎯 Target **Blue-card** customers for upsell to Silver/Gold/Platinum tiers
- 📚 Boost engagement in **Doctorate/Post-Graduate** segments (lowest revenue contribution)
- 🤝 Design retention offers for **Retirees & Blue-collar** segments (lowest revenue)

## 👨‍💻 Author

**Ujjwal Sharma** — B.Tech CSE
🔗 [LinkedIn](#) https://linkedin.com/in/ujjwal-sharma-934100379

⭐ If you found this project useful, don't forget to star the repo!
