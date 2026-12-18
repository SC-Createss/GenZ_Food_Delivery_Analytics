# GenZ_Food_Delivery_Analytics
End-to-end Excel data analytics project on Gen-Z food delivery trends, featuring a cleaned dataset, dynamic KPIs, PivotCharts, and cross-filtering slicers.

# Gen-Z Food Delivery Analytics (Excel Dashboard)

![Genz_deashboard](Dashboard/genz_Dashboard.png)

An end-to-end Microsoft Excel data cleaning, PivotTable modeling, and interactive dashboard project analyzing **495 food delivery orders** across delivery apps, cities, food categories, payment methods, delivery times, and customer ratings.

---

## Key KPIs (Cleaned Dataset: `NEW CLEANED`)

| KPI Metric | Value | Calculation / Basis |
| :--- | :---: | :--- |
| **Total Orders** | **495** | Count of `Order_ID` across all records |
| **Delivered Revenue** | **₹2,97,323.80** | Sum of `Final_Amount_Paid_INR` for **468** delivered orders (`Cancelled` = 15 and `Refunded` = 12 set to ₹0) |
| **Avg Paid Amount (Delivered)** | **₹635.31** | Average `Final_Amount_Paid_INR` across the **468** delivered orders |
| **Average Customer Rating** | **3.96** | Mean `Customer_Rating` across rated orders |
| **Average Delivery Time** | **34.6 min** | Mean `Delivery_Time_Min` across orders |
| **Cancellation & Refund Rate** | **5.45%** (`5.5%`) | `(15 Cancelled + 12 Refunded) / 495 Total Orders` |

---

## Core Analytical Highlights

* **Platform Mix:** **Zomato** leads revenue at **₹1,32,282.16** (**222** orders) and **Swiggy** follows closely with **201** orders (**₹1,18,031.23**), while **EatSure** (**44** orders, **₹28,328.53**) and **Magicpin** (**27** orders, **₹18,681.88**, **4.15** avg rating) serve smaller segments.
* **City Revenue & Volume:** Revenue is well-distributed across **Bhopal** (**₹53,821.33**), **Jaipur** (**₹53,482.26**; highest order count at **92**), **Mumbai** (**₹51,038.61**; **87** orders), **Indore** (**₹48,790.68**; **84** orders), **Delhi** (**₹44,962.07**; **79** orders), and **Pune** (**₹44,620.24**; **74** orders).
* **Category Demand:** **Burgers** (**93** orders), **Pizza** (**82** orders; **₹69,967.51** paid subtotal), **Biryani** (**75** orders), and **North Indian** (**52** orders) anchor order demand.
* **Payment & Discount Patterns:** **UPI** (**108** orders, **₹71.18** avg discount) and **Cash on Delivery** (**105** orders, **₹81.78** avg discount) account for the largest shares of orders, followed by **Credit Card** (**99**), **Debit Card** (**92**), and **Wallet** (**90**).

---

## Workbook Structure & Modeling Approach

1. **`Raw_Data`:** Preserved untouched as the original source reference.
2. **`NEW CLEANED`:** Standardized text casing, normalized missing entries (`Unknown`), and enforced `₹0` paid value on cancelled and refunded orders without deleting records.
3. **`Pivot_Tables`:** Built from a **shared Pivot Cache** so all summary tables respond together, with `Unknown` rows filtered out of category/app/city charts where single-record values would skew visuals while keeping all 495 rows in the dataset.
4. **`Dashboard`:** Houses the top KPI summary cards, PivotCharts with descriptive titles and hidden field buttons, and **5 connected slicers** (`Delivery_App`, `City`, `Food_Category`, `Order_Type`, `Payment_Method`) linked via **Report Connections**.

---

## How to Use & Refresh

1. Open the Excel workbook (`GenZ_Food_Delivery_Analytics_Project_RECHECKED2.xlsx`) and go to the **`Dashboard`** tab.
2. Click any button across the **5 slicers** to cross-filter charts and KPIs dynamically (use the clear-filter icon on a slicer to reset).
3. If source rows in `NEW CLEANED` are updated, go to **Data → Refresh All** and re-verify slicer **Report Connections** and chart `Unknown` filters.
