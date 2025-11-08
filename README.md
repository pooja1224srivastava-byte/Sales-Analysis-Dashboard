# 📊 Sales Analysis Dashboard — Power BI

**Author:** Pooja Srivastava  
**Tool:** Power BI Desktop  
**Year:** 2025  

This project presents an interactive **Sales Analysis Dashboard** created in Power BI using a sample sales dataset.  
It provides insights into **sales trends, product performance, and regional growth opportunities**.

---

## 🖥️ Dashboard Pages

### **Page 1: Sales Overview**
- KPIs: Total Sales, Profit, Orders, Average Order Value, Profit Margin  
- Charts: Sales by Month, Sales by Region  
- **Insights:** South region leads sales; June has the highest revenue month.

### **Page 2: Product Performance**
- Sales & Profit by Product Category  
- Top 10 Products table with conditional formatting  
- **Insights:** Electronics drives the highest profit.

### **Page 3: Regional Insights**
- India-focused Sales by Region map  
- Regional bar chart comparing Sales and Profit  
- **Insights:** South and North regions dominate sales.

---

## 🧮 Key DAX Measures
```dax
Total Sales = SUM('Sales'[Sales])
Total Profit = SUM('Sales'[Profit])
Total Orders = DISTINCTCOUNT('Sales'[Order_ID])
Average Order Value = DIVIDE([Total Sales], [Total Orders])
Profit Margin % = DIVIDE([Total Profit], [Total Sales])
