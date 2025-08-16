# 📊 Sales Data Analysis using Power BI

## 📌 Project Overview
This project demonstrates **Sales Data Analysis** using **Power BI**.  
The dataset is taken from Kaggle and contains sales transaction details such as Order Date, Sales, Profit, Quantity, Category, Region, and more.  
The analysis focuses on building interactive dashboards to extract business insights.

---

## 🗂️ Dataset
- Source: [Kaggle Sales Dataset](https://www.kaggle.com/datasets) *(Superstore/Global Superstore type dataset)*  
- Contains fields like:
  - `Order Date`
  - `Sales`
  - `Profit`
  - `Quantity`
  - `Category`
  - `Region`
  - `Sub-Category`

---

## 🔧 Steps Performed
### **Step 1: Data Import**
- Imported dataset (`.csv`) into **Power BI Desktop**.
- Checked column datatypes and removed unnecessary fields.

### **Step 2: Data Cleaning**
- Ensured correct date formats (`Order Date` → Date type).
- Handled missing values.
- Created a separate **Date Table** for time-based analysis.

### **Step 3: DAX Calculations**
Created custom measures using **DAX**:
- `Total Sales = SUM(Sales[Sales])`
- `Total Profit = SUM(Sales[Profit])`
- `Profit Margin = DIVIDE([Total Profit], [Total Sales])`
- `Sales % of Total = DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(Sales)))`

### **Step 4: Dashboard Creation**
- Built **visuals**:
  - Sales trend by **Month-Year**
  - Category-wise & Region-wise Sales/Profit
  - Top-performing Sub-Categories
  - Profit Margin distribution
- Used **slicers** for filtering by Year, Category, and Region.

---

## 📈 Key Insights
- **December** recorded the **highest sales** (seasonal effect).  
- **Technology** category contributed the most revenue.  
- **West Region** performed better than other regions.  
- A few sub-categories (like **Tables**) had **high sales but negative profit margin**.  

---

## 🖼️ Dashboard Preview
![Dashboard](images/dashboard.png)
*(Add your screenshot here – e.g., from Power BI report)*  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/sales-data-analysis.git
