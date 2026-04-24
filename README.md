# 💳 Credit Card Financial Dashboard

## 📌 Overview

This project is an end-to-end **Financial Analytics Dashboard** built using **SQL (PostgreSQL) and Power BI** to analyze credit card transactions and customer behavior.

It processes **650K+ transactions** and delivers insights on **56M+ revenue**, helping financial institutions make **data-driven strategic decisions**.

---

## 🚀 Key Features

* Large-scale transaction analysis (**650K+ records**)
* Revenue, interest, and income tracking
* Customer segmentation (age, income, education, job)
* Transaction behavior analysis (Swipe / Chip / Online)
* Regional and demographic insights
* Quarterly and weekly trend analysis
* Interactive Power BI dashboards (Customer + Transaction view)

---

## 📊 Dashboard Insights

* 💰 Total Revenue: **56.52M**
* 💳 Total Interest: **12M**
* 📊 Transactions: **667K**
* 👥 Customer Income: **588M**

📌 Key observations:

* **Blue card category** contributes ~80% of total revenue
* **Swipe transactions dominate (~36M)** compared to chip & online
* **Top states:** Texas, New York, California
* **Middle-age group (40–50)** generates highest revenue
* **Business & white-collar customers** are top contributors
* Bills and entertainment are major spending categories

---

## 📊 Dashboard Highlights

### 1️⃣ Customer Report Dashboard

* Revenue distribution by:

  * Age group
  * Income group
  * Education level
  * Marital status
* Customer job-based revenue segmentation
* Dependent-based analysis
* Weekly revenue trend tracking

---

### 2️⃣ Transaction Report Dashboard

* Revenue by:

  * Card category (Blue, Silver, Gold, Platinum)
  * Expenditure type (Bills, Entertainment, Fuel, etc.)
  * Transaction method (Swipe, Chip, Online)
* Quarterly revenue & transaction trends
* Category-wise contribution analysis

---

## 📸 Dashboard Preview (Customer Report)

<img width="1255" height="734" alt="image" src="https://github.com/user-attachments/assets/7e61b06f-3f1a-49eb-9539-92320a75d037" />


---

## 📸 Dashboard Preview (Transaction Report)

<img width="1267" height="731" alt="image" src="https://github.com/user-attachments/assets/fd7cd61a-a06f-480d-9da2-04d3326e8280" />


---

## 🛠️ Tools & Technologies

* SQL (PostgreSQL) – Data extraction & transformation
* Power BI – Data visualization & dashboarding
* DAX – KPI calculations
* Excel / CSV – Dataset

---

## 🧠 Data Processing (SQL)

* Created structured tables:

  * `cc_detail` (transaction data)
  * `cust_detail` (customer data)
* Imported CSV files using `COPY`
* Handled date formatting using:

```sql
SET datestyle TO 'ISO, DMY';
```

## 📥 How to Use

### 1️⃣ SQL Setup

* Create database
* Run table creation queries
* Import CSV files using `COPY`

### 2️⃣ Power BI

* Load data into Power BI
* Create relationships
* Apply DAX measures
* Build and explore dashboard visuals

---

## 📈 Business Value

This dashboard helps financial institutions to:

* Identify high-value customers
* Understand spending behavior
* Track revenue and transaction trends
* Optimize marketing strategies
* Improve payment channel adoption

---

## 💡 Business Recommendations

* 🎯 Target **mid-age (40–50)** and high-income customers
* 💳 Promote **premium card categories** (Gold/Platinum)
* 🌍 Focus on high-performing regions (TX, NY, CA)
* 📲 Increase adoption of **online transactions**
* 🎁 Introduce loyalty programs for top segments

---

## 🔮 Future Improvements

* Real-time data pipeline integration
* Machine learning for customer segmentation
* Fraud detection analytics
* Deployment on **Power BI Service**

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

---

## 📬 Contact
Adnan 
LinkedIn: https://www.linkedin.com/in/adnanhrc/  
Email: mohammadnan88@gmail.com

---

## 💡 Why This Project Matters

* Demonstrates **end-to-end analytics workflow (SQL → BI)**
* Handles **large-scale financial data**
* Focuses on **real-world business insights**
* Strong portfolio project for **banking & fintech roles**

---

⭐ If you found this project useful, consider giving it a star!
