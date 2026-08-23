# Customer Segmentation & RFM Analysis

**Author:** Arsalan Khatri  
**Role:** Data Analyst / AI Engineer  

## Project Overview
This project focuses on analyzing customer purchasing behavior and segmenting them using **RFM (Recency, Frequency, Monetary)** modeling[cite: 2]. The primary objective is to identify highly profitable customers, pinpoint potential churn risks, and provide actionable, data-driven insights to improve overall business retention and sales strategies[cite: 2].

## Tools & Technologies Used
*   **Data Extraction & Aggregation:** SQL (Used to extract metrics, calculate Churn/Retention rates, and aggregate RFM parameters).
*   **Data Visualization:** Advanced Excel (Pivot Tables, Pivot Charts, and Dashboards).
*   **Analysis Technique:** RFM Modeling & Time-Series Trend Analysis[cite: 2].

## Key Objectives & Insights
*   **RFM Customer Segmentation:** Calculated specific scores (e.g., 5-5-5 for Best Customers) to categorize the consumer base into Actionable Segments like Loyal, Contributing, and Churned[cite: 2].
*   **Churn & Retention Analysis:** Tracked the monthly and yearly churn rate alongside customer retention trends to identify periods of significant customer drop-off[cite: 2].
*   **Revenue Optimization:** 
    *   Identified **USA** and **Germany** as the highest revenue-generating regions.
    *   Determined that **Beverages (27.7%)** and **Dairy Products (24.3%)** drive the majority of sales.
*   **Employee Performance:** Highlighted the top 5 sales representatives (Margaret, Janet, Nancy, Andrew, Robert) to aid in targeted incentive programs.

## 🗂️ Repository Structure

The repository is organized into the following directories to ensure a clean data pipeline workflow:

*   `📁 SQL Files/`
    *   Contains all the SQL scripts used for data extraction and metric calculations (e.g., `RFM.sql`, `churn_rate.sql`, `revenue_per_category.sql`).
*   `📁 excel visualizations/`
    *   Contains the processed datasets and Excel workbooks used for generating final visual reports (e.g., `RFM.csv`, `Churn rate.xlsx`, `Top_regions.csv`).
*   `📁 images/`
    *   Contains exported PNGs of the visualizations for quick viewing (e.g., `Monthlu customer trends.PNG`, `Top Employees.png`).
*   `📄 customer-segmentation-rfm.pdf`
    *   The complete presentation slide deck detailing the methodology, visual charts, and strategic business conclusions.

## 🚀 How to Navigate
1.  Check the `customer-segmentation-rfm.pdf` for a high-level visual summary of the findings.
2.  Explore the `images/` folder to quickly view the standalone charts and graphs.
3.  Review the `SQL Files/` directory to understand the backend data aggregation logic.
