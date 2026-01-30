# Power BI Data Model – README

## 📌 Project Overview
This project demonstrates a complete **Power BI Data Modeling and Reporting solution** using a star schema approach.  
It includes cleaned dimensions, fact tables, relationships, and final analytical visuals.

---

## 🗂️ Data Model Structure

### 🔹 Fact Tables
- **Sales_Fact**
  - SalesID
  - CustomerID
  - ProductID
  - RegionID
  - DateKey
  - Quantity
  - Revenue
  - Discount

- **Returns_Fact**
  - ReturnID
  - SalesID
  - ReturnDateKey
  - Reason

### 🔹 Dimension Tables
- **customers_dim**
  - CustomerID
  - FullName
  - Age
  - Gender
  - Segment

- **Product_Dim**
  - ProductID
  - ProductName
  - Category
  - Subcategory
  - Brand

- **Region_Dim**
  - RegionID
  - Country
  - State
  - City

- **Date_Dim**
  - DateKey
  - Date
  - Month
  - Quarter
  - Year
  - Fiscal Year

---

## 🔗 Relationships
- One-to-many relationships from all dimension tables to **Sales_Fact**
- **Returns_Fact** linked to **Sales_Fact** using `SalesID`
- Proper filter direction maintained for accurate analysis

---

## 📊 Reports & Insights

### ✔ Revenue Analysis
- Category-wise Revenue by Country
- Segment-wise Revenue Distribution

### ✔ Returns Analysis
- Returns by Reason
- Fiscal Year comparison (FY2022 vs FY2023)

---

## 🧹 Data Preparation Steps
- Removed blank rows
- Changed correct data types
- Removed duplicate records
- Ensured unique keys in dimension tables

---

## 🛠 Tools Used
- Power BI Desktop
- Power Query Editor
- DAX Measures
- Star Schema Modeling

---

## 📁 Files Included
- `PR. 2 Data Modeler.pbix`
- `PowerBI_Data_Model_Report.pdf`
- `README.md`

---

## ✅ Use Case
- Academic Project
- Power BI Practice
- Interview / Portfolio Showcase

---

### ✨ Author
Prepared by **Sneha Patel**  
