# 🎨 Asian Paints Sales & Business Analytics Dashboard

> An interactive, executive-level Power BI dashboard designed to analyze Asian Paints' sales performance, revenue growth, product category demand, regional distribution, dealer network efficiency, and seasonal trends.

## 📑 Table of Contents

* [About The Project](#-about-the-project)
* [Dashboard Preview](#-dashboard-preview)
* [Data Model & Tables](#-data-model--tables)
* [Folder Structure](#-folder-structure)
* [Key Insights](#-key-insights)
* [Tools & Technologies](#-tools--technologies)
* [How to Use](#-how-to-use)
* [Contact](#-contact)

## 🧊 About The Project

The **Asian Paints Sales & Business Analytics Dashboard** is a high-impact Business Intelligence solution designed to give executives, sales leaders, and business analysts a **360-degree view** of commercial performance and market reach. Built with clean, elevated visuals and a structured Star Schema data model, this dashboard transforms raw sales, inventory, and dealer datasets into actionable business insights.

> **🎯 Primary Goal:** To monitor revenue growth, profit margins, product category performance, regional & state-wise sales distribution, dealer network efficiency, and festive/seasonal demand patterns across India.

### 🏗️ System Architecture & Data Flow

```text
┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
│   RAW DATASETS    │     │   POWER QUERY     │     │    DATA MODEL     │     │    POWER BI UI    │
│  ───────────────  │ ──► │  ───────────────  │ ──► │  ───────────────  │ ──► │  ───────────────  │
│ • 5 Dim Tables    │     │ • Data Cleaning   │     │ • Star Schema     │     │ • KPI Cards       │
│ • 5 Fact Tables   │     │ • Type Casting    │     │ • 1:* Relations   │     │ • Drill-Throughs  │
│ • CSV Files       │     │ • Null Handling   │     │ • DAX Measures    │     │ • Page Navigation │
└───────────────────┘     └───────────────────┘     └───────────────────┘     └───────────────────┘
```

## 🎨 Dashboard Preview

The report is organized into **6 interactive pages**, saved inside the `Output/` folder for quick preview:

### 📄 Page 1: Home Page (`Home_Page.png`)
![Asian Paints Home Page](Output/Home_Page.png)

* **Interactive Navigation Hub:** Clean landing page with quick navigation buttons to Executive Summary, Sales & Revenue Overview, Product & Category Analytics, Regional & Dealer Performance, and Inventory & Supply Chain pages.


### 📄 Page 2: Sales & Revenue Overview (`Overview.png`)
![Overview](Output/Overview.png)

* **Revenue & Volume Breakdown:** Monthly, quarterly, and yearly sales trends across Decorative and Industrial segments.
* **Seasonal Demand Tracking:** Highlights festive season spikes (Q3/Diwali) and promotional impact on sales volume.


### 📄 Page 3: Regional & Dealer Performance (`Regional_Dealer.png`)
![Regional Performance](Output/Regional_Performance.png)

* **Geographic Distribution:** Interactive map and breakdown comparing sales across zones (North, South, East, West) and states.
* **Dealer Network Analytics:** Ranks top-performing dealers and distributors by revenue contribution and order frequency.


### 📄 Page 4: Product & Category Analytics (`Product_Analytics.png`)
![Product Analytics](Output/Product_Analytics.png)

* **Category Performance:** Analyzes revenue and margin contribution across Interior Paints, Exterior Paints, Wood Finishes, Waterproofing, and Adhesives.
* **Top & Bottom SKUs:** Identifies fast-moving shades/products versus slow-moving inventory items.


### 📄 Page 5: Dealer Performance (`Dealer_Performance.png`)

* **Executive KPI Cards:** Total Revenue, Total Profit, Profit Margin %, Units Sold, and YoY Sales Growth %.
* **High-Level Business Trends:** Tracks overall revenue trajectory, target achievement, and zone-level summaries over time.
![Dealer Performance](Output/Dealer_Performance.png)


### 📄 Page 6: Trends & Forecasting (`Trends_Forecasting.png`)
![Trends and Forecasting](Output/Trends_Forecasting.png) 

* **Stock & Fulfillment Tracking:** Visualizes stock levels, reorder alerts, and regional warehouse distribution.
* **Delivery & Order Efficiency:** Tracks order fulfillment rates and lead times across regions.

## 📐 Data Model & Tables

To ensure fast query performance and clean DAX calculations, the dashboard utilizes a **Star Schema** architecture built from the `Dataset/` folder:

### 🔹 Fact Tables

| Table Name | Granularity | Description |
| :--- | :--- | :--- |
| **`FactSales.csv`** | Per Order Line | Captures sales transactions, quantities sold, revenue, discounts, and profit. |
| **`FactInventory.csv`** | Per SKU / Warehouse | Tracks stock on hand, reorder levels, and inventory movement metrics. |
| **`FactTargets.csv`** | Per Region / Month | Stores monthly and quarterly sales targets for target vs. actual variance analysis. |
| **`FactDealerOrders.csv`** | Per Dealer Order | Captures B2B dealer order volumes, fulfillment status, and delivery dates. |
| **`FactMarketing.csv`** | Per Campaign | Tracks promotional campaigns, marketing spend, and festive season initiatives. |

### 🔸 Dimension Tables

| Table Name | Description |
| :--- | :--- |
| **`DimDate.csv`** | Calendar dimension (`Date`, `Month`, `Quarter`, `Year`) for time-intelligence DAX. |
| **`DimProduct.csv`** | Product catalog (SKU, Category, Sub-Category, Finish Type, Unit Price). |
| **`DimCustomer.csv`** | Customer segment attributes (Retail, Institutional, Project, Homeowner). |
| **`DimDealer.csv`** | Dealer & distributor master profile (Dealer ID, Tier, Onboarding Date). |
| **`DimRegion.csv`** | Geographic attributes (Zone, State, City, Territory). |

### 🧮 Core DAX Measures & Formulas

* **Profit Margin (%)**

$$
\text{Profit Margin (\%)} = \left( \frac{\text{Total Profit}}{\text{Total Revenue}} \right) \times 100
$$

```dax
Profit Margin % = 
DIVIDE(
    SUM('FactSales'[Profit]),
    SUM('FactSales'[Revenue]),
    0
)
```

* **Total Revenue**

```dax
Total Revenue = SUM('FactSales'[Revenue])
```

* **Year-over-Year (YoY) Revenue Growth**

```dax
Revenue YoY % = 
VAR CurrentYear = [Total Revenue]
VAR PreviousYear = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('DimDate'[Date]))
RETURN
    DIVIDE(CurrentYear - PreviousYear, PreviousYear, 0)
```

## 📁 Folder Structure

```text
📦 Asian-Paints-Dashboard
 ┣ 📂 Dataset/
 ┃ ┣ 📜 DimCustomer.csv
 ┃ ┣ 📜 DimDate.csv
 ┃ ┣ 📜 DimDealer.csv
 ┃ ┣ 📜 DimProduct.csv
 ┃ ┣ 📜 DimRegion.csv
 ┃ ┣ 📜 FactDealerOrders.csv
 ┃ ┣ 📜 FactInventory.csv
 ┃ ┣ 📜 FactMarketing.csv
 ┃ ┣ 📜 FactSales.csv
 ┃ ┗ 📜 FactTargets.csv
 ┣ 📂 Output/
 ┃ ┣ 🖼️ Executive_Summary.png
 ┃ ┣ 🖼️ Home_Page.png
 ┃ ┣ 🖼️ Inventory_SupplyChain.png
 ┃ ┣ 🖼️ Product_Analytics.png
 ┃ ┣ 🖼️ Regional_Dealer.png
 ┃ ┗ 🖼️ Sales_Overview.png
 ┗ 📜 Asian_Paints_Dashboard.pbix
```

## 💡 Key Insights

1. **Seasonal Demand Spikes:** Sales consistently peak during festive quarters (Q3), making pre-season inventory planning essential to avoid stockouts.
2. **Product Mix Optimization:** Interior decorative paints and waterproofing solutions drive the highest revenue and profit margins across key markets.
3. **Regional Growth Hotspots:** Comparing zone-wise and state-wise performance highlights high-growth territories and underperforming regions needing targeteddealer incentives.
4. **Inventory & Fulfillment:** Linking stock levels with regional demand ensures faster order fulfillment and reduces holding costs for slow-moving SKUs.

## 🛠️ Tools & Technologies

* **BI & Visualization:** Microsoft Power BI Desktop
* **Data Transformation:** Power Query (M Language)
* **Analytics & Calculations:** DAX (Data Analysis Expressions)
* **Data Modeling:** Star Schema (1-to-Many Relationships)
* **Data Sources:** CSV Datasets (5 Fact Tables & 5 Dimension Tables)

## 🚀 How to Use

Follow these steps to run the dashboard locally on your machine:

1. **Clone the Repository:**

   ```bash
   git clone https://github.com/priyal-24/Asian-Paints-Dashboard.git
   ```

2. **Install Prerequisites:**

   * Download and install **Microsoft Power BI Desktop** (Latest Version).

3. **Open the Report File:**

   * Double-click `Asian_Paints_Dashboard.pbix`.

4. **Configure Data Source:**

   * Go to `Transform Data` $\rightarrow$ `Data Source Settings` $\rightarrow$ `Change Source` and point to your local `/Dataset` folder.

5. **Refresh Data:**

   * Click **Refresh** on the Home ribbon to load all latest visuals and KPIs.

## 📬 Contact

* **Author:** [PRIYAL PATEL]
* **GitHub:** [@priyal-24](https://github.com/priyal-24/Asian-Paints-Dashboard)

### ⭐ Found this project helpful? Give it a star on GitHub!

*Crafted with ❤️ for Data Analytics & Business Intelligence.*