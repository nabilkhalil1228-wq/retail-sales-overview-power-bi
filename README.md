# 🛒 Retail Sales Overview – Power BI Dashboard

An interactive Power BI dashboard that tracks retail sales and profit (EGP) across years, product categories, customer regions and store types.

## 📷 Dashboard

<img width="1293" height="677" alt="dashboard" src="https://github.com/user-attachments/assets/2912cc72-d426-4dff-94a8-a96c4ffdf266" />

## 🎯 Objectives

- Monitor the main sales and profit KPIs.
- Compare monthly sales with the previous year.
- Find the strongest categories, regions and store types.

## 📌 Key KPIs (2025)

| KPI | Value |
|---|---|
| Total Sales | EGP 4.55bn |
| Total Profit | EGP 1.08bn |
| Profit % | 23.85% |
| Orders | 385K |
| Average Order Value | EGP 11.80K |
| Customers | 20K |
| Year-over-Year Sales Growth | 16% |

## 💡 Key Insights (2025)

- **Electronics** leads with EGP 2,327M, about 51% of sales. **Grocery** is the smallest at EGP 41M (under 1%).
- **Greater Cairo** is the top region with EGP 1,554M (about 34%), followed by **Delta** with EGP 1,040M.
- **November and December** are the peak months (EGP 538M and 562M), about 24% of annual sales.
- **Online** is the largest store type (30.75%), followed by Hypermarket (28.47%), Street (20.42%) and Mall (20.36%).
- Profit margin is stable across the top regions, at about 23.8% to 24%.

## 🧩 Dashboard Features

- **KPI cards** for sales, profit, margin, orders, average order value and customers.
- **Line chart** comparing Total Sales with Sales LY by month.
- **Bar chart** of sales by category.
- **Matrix** by customer region with drill-down, sales, profit, margin and YoY %.
- **Donut chart** of sales by store type.
- **Slicers** for Year (2023–2025), Category and Customer Region.
- **Reset button** to clear the selections.

## 🗂️ Data Model

A star schema with one fact table and four dimension tables.

<img width="1324" height="696" alt="model view" src="https://github.com/user-attachments/assets/615c7447-9e7d-4f2d-963c-a1cbf367fae9" />


| Table | Description | Main columns |
|---|---|---|
| FactTable | Sales transactions | OrderID, OrderDate, ShipDate, SalesAmount, Profit, Quantity, Discount, TotalCost, PaymentMethod, ShipMode |
| DimProduct | Product details | ProductID, ProductName, Category, Subcategory, Brand |
| DimCustomer | Customer details | CustomerID, CustomerName, CustomerRegion, CustomerGovernorate, CustomerCity, Gender, AgeGroup, Segment |
| DimStore | Store details | StoreID, StoreName, StoreType, StoreRegion, StoreGovernorate, StoreCity |
| DimDate | Calendar | Date, YEAR, Quarter, MonthName, MonthNumber, DayName |

**Relationships**

- Each dimension has a one-to-many relationship with FactTable.
- DimDate has two relationships with FactTable: one active (OrderDate) and one inactive (ShipDate).
- DAX measures are organized in a separate `_Measures` table.

## 🛠️ Tools

- Power BI Desktop
- DAX
- Data modeling (star schema)

## 🚀 How to Use

1. Download or clone this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the slicers to filter by year, category and region.

## 📁 Repository Structure

```
├── Retail_Sales_Overview.pbix
├── images/
│   ├── dashboard.jpg
│   └── model_view.jpg
└── README.md
```

## 👤 Author

**Nabil Mohamed Khalil**
