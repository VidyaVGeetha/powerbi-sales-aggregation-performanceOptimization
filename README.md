# 📊 Power BI Sales Performance Optimization using Aggregation

## 🔹 Overview
This project demonstrates how to improve Power BI report performance by creating an aggregated table from a large transactional dataset. The objective is to reduce query load and enhance dashboard responsiveness.

---

## 🔹 Problem Statement

The original Sales table contains high-volume transactional data, which causes slow report performance when interacting with visuals and filters. Each query scans the full dataset, increasing processing time.

---

## 🔹 Solution Approach

To address this issue, an aggregated table (**Sales_Agg**) was created using Power Query to summarize data at a higher level (Order Date). This reduces the number of rows queried and improves performance.

---

## 🔧 Steps Performed (Learning & Implementation)

* Loaded Adventure Works dataset into Power BI and reviewed the data model (Sales, Products, Date tables)

* Identified performance issue caused by large transactional Sales table

* Created a new aggregated table (**Sales_Agg**) using Power Query by referencing the Sales table

* Selected only required columns:

  * Order Date
  * Quantity
  * Cost
  * Total Sales

* Applied **Group By** on Order Date to aggregate data at daily level

* Created aggregated metrics:

  * Total Quantity (Sum of Quantity)
  * Total Sales (Sum of Total Sales)
  * Total Cost (Sum of Cost)

* Observed reduction in data size from transactional level to aggregated level

* Ensured data type consistency between original and aggregated columns

* Established relationship between **Sales_Agg** and **Date** table using Order Date

* Applied star schema principles for efficient data modeling

* Attempted aggregation mapping and identified limitation due to Import mode (Excel data source)

* Understood requirement of DirectQuery for implementing full aggregation optimization in Power BI

---

## 📊 Data Model

* Fact Table: Sales (original transactional data)
* Aggregated Table: Sales_Agg (summarized data)
* Dimension Tables: Date, Products

---

## ⚠️ Limitation

Aggregation mapping in Power BI requires the base fact table to be in DirectQuery mode. Since this project uses an Excel data source (Import mode), full aggregation mapping could not be implemented. However, aggregation logic and optimization design were successfully demonstrated.

---

## 🚀 Key Learning Outcomes

* Understanding of Power BI performance optimization techniques

* Hands-on experience with Power Query transformations and aggregation

* Knowledge of data modeling and star schema design

* Awareness of DirectQuery vs Import mode and their impact on aggregations

* Ability to design efficient datasets for faster reporting

---

## 💼 Business Impact

* Reduced data volume by aggregating transactional data

* Improved report responsiveness and query efficiency

* Enabled faster analysis at required granularity level

* Applied real-world BI optimization techniques

---

## 🛠️ Tools Used

* Microsoft Power BI
* Power Query
* DAX

---

## 📌 Conclusion

This project demonstrates how aggregation can significantly improve Power BI performance by reducing the size of queried data. It also highlights practical limitations and considerations when working with different data source modes.

---
👩‍💻 Author

Vidya Vishnuvihar Geetha
Aspiring Data Analyst
